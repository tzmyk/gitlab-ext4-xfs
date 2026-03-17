# GitLab ext4 → XFS 完全移行検証

EC2 上で GitLab のデータディスクを ext4 から XFS へ移行する手順の検証記録です。

## 検証環境

| 項目 | 内容 |
|---|---|
| OS | RHEL 9 系（Amazon Linux 2023 ベース） |
| GitLab | gitlab-ce 18.9.2 |
| 移行元 | nvme1n1 10GB（ext4） |
| 移行先 | nvme2n1 10GB（XFS） |
| マウントポイント | `/var/opt/gitlab`（共通） |
| SELinux | Enforcing |

## 移行方針

### マウントスワップ戦略

`/var/opt/gitlab/` を ext4 でマウントした状態で GitLab をインストールし、
移行後は同じマウントポイントに XFS ディスクをマウントし直す方式を採用。

**メリット: `gitlab.rb` のパス設定を一切変更不要**（PostgreSQL・Redis・git-data・uploads・artifacts すべてデフォルト位置のまま）

### rsync を選択した理由

`gitlab-backup create/restore` は Redis jobs・SSH host keys・設定ファイルを含まず、
異なるサーバー・バージョン間移行向けの手段。

**同一サーバー・同一バージョン・ディスク移行の場合は rsync が適切。**
ただし以下の条件を厳守する：

- 移行前に GitLab を完全停止（書き込みゼロの状態）
- 適切なフラグで全データを一括転送

---

## 手順

### Phase 1: ext4 環境セットアップ（移行元を作る）

#### 1-1. nvme1n1 を ext4 でフォーマット・マウント

```bash
sudo mkfs.ext4 /dev/nvme1n1
sudo mkdir -p /var/opt/gitlab
sudo mount /dev/nvme1n1 /var/opt/gitlab

# fstab に追記（UUID で管理）
EXT4_UUID=$(sudo blkid -s UUID -o value /dev/nvme1n1)
echo "UUID=$EXT4_UUID /var/opt/gitlab ext4 defaults 0 2" | sudo tee -a /etc/fstab
```

#### 1-2. GitLab CE インストール

```bash
# リポジトリ追加
curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | sudo bash

# インストール（EXTERNAL_URL にパブリック IP）
sudo EXTERNAL_URL="http://<YOUR_IP>" dnf install -y gitlab-ce

# reconfigure は install 時に自動実行される
sudo gitlab-ctl status
```

> **注意:** インストール中の `gitlab-ctl reconfigure` は DB スキーマロード（数万行の SQL）を実行する。
> メモリが少ないインスタンス（t3.micro 等）では `idle-in-transaction timeout` でマイグレーションが失敗する場合がある。
> **最低 4GB RAM（t3.medium 以上）を推奨。**

#### 1-3. テストデータ投入

- ブラウザで `http://<YOUR_IP>` にアクセス
- 初期パスワードを確認: `sudo cat /etc/gitlab/initial_root_password`
- `root` でログインし、テスト用プロジェクトを 1〜2 個作成（移行後の整合性検証用）

#### 1-4. 移行前のデータ構成を記録

```bash
df -hT /var/opt/gitlab
sudo du -sh /var/opt/gitlab/*
sudo find /var/opt/gitlab -type f | wc -l
```

今回の計測値：

| 項目 | 値 |
|---|---|
| 使用量 | 498 MB / 9.8 GB |
| ファイル数 | 12,856 件 |
| 主要データ | postgresql 367MB、gitaly 129MB |

---

### Phase 2: 移行先 XFS ディスク準備

```bash
sudo mkfs.xfs /dev/nvme2n1
sudo mkdir -p /mnt/gitlab-xfs
sudo mount /dev/nvme2n1 /mnt/gitlab-xfs
```

---

### Phase 3: GitLab 完全移行（マウントスワップ）

#### 3-1. GitLab を完全停止

```bash
sudo gitlab-ctl stop
sudo gitlab-ctl status   # 全サービスが "down" であること確認
```

#### 3-2. rsync で全データを XFS へコピー

```bash
sudo rsync -aHv --checksum /var/opt/gitlab/ /mnt/gitlab-xfs/
```

フラグの意味：

| フラグ | 効果 |
|---|---|
| `-a` | アーカイブモード（権限・タイムスタンプ・オーナー・グループ・シンボリックリンク保持） |
| `-H` | ハードリンク保持（Git リポジトリに多数存在。省くと容量が数倍に膨らむ） |
| `--checksum` | サイズ+タイムスタンプでなくコンテンツで整合性確認 |
| `-v` | 進捗表示 |

#### 3-3. 転送整合性を確認

```bash
sudo du -sh /var/opt/gitlab/ /mnt/gitlab-xfs/
sudo find /var/opt/gitlab -type f | wc -l
sudo find /mnt/gitlab-xfs  -type f | wc -l
```

> ファイル数が一致すること、サイズ差はメタデータ分（数 MB 程度）であることを確認する。

今回の結果：ファイル数 12,843 件（双方一致）

#### 3-4. マウントスワップ

```bash
# ext4 をアンマウント
sudo umount /var/opt/gitlab

# XFS を /var/opt/gitlab/ にマウント
sudo umount /mnt/gitlab-xfs
sudo mount /dev/nvme2n1 /var/opt/gitlab

# fstab 更新（ext4 の行を XFS で置き換え）
XFS_UUID=$(sudo blkid -s UUID -o value /dev/nvme2n1)
sudo sed -i "/$EXT4_UUID/d" /etc/fstab
echo "UUID=$XFS_UUID /var/opt/gitlab xfs defaults 0 2" | sudo tee -a /etc/fstab
```

#### 3-5. SELinux コンテキスト修正（RHEL 9 では必須）

```bash
sudo restorecon -Rv /var/opt/gitlab/
```

> XFS にコピーされたファイルのコンテキストが `unlabeled_t` になっている。
> これを省くとサービス起動に失敗する。

#### 3-6. GitLab 起動

```bash
sudo gitlab-ctl start
sudo gitlab-ctl status
```

---

### Phase 4: 移行後の検証

```bash
# FS 種別確認
df -hT /var/opt/gitlab
# → Type が xfs であること

# DB 確認
sudo gitlab-psql -d gitlabhq_production -c "SELECT COUNT(*) FROM projects;"
# → 移行前と同じ件数

# Redis 確認
sudo gitlab-redis-cli PING
# → PONG

# バックアップ取得
sudo gitlab-backup create
```

今回の検証結果：

| 確認項目 | 結果 |
|---|---|
| 全サービス起動（13 サービス） | ✅ |
| FS 種別 | ✅ xfs |
| projects テーブル行数 | ✅ 1 件（test1 プロジェクト） |
| Redis PING | ✅ PONG |
| バックアップ取得 | ✅ 正常完了 |
| WebUI・リポジトリ表示 | ✅ 移行前と同一 |

---

## 注意ポイント・ハマりポイント

| ポイント | 詳細 |
|---|---|
| **インスタンスサイズ** | GitLab reconfigure 中のDBマイグレーションは重い。メモリ不足（t3.small 以下）では `idle-in-transaction timeout` で失敗する。**t3.medium（4GB）以上を推奨** |
| **SELinux** | RHEL 9 では SELinux が Enforcing。rsync 後は必ず `restorecon -Rv /var/opt/gitlab/` を実行すること。省くとサービス起動失敗 |
| **ハードリンク** | Git リポジトリはオブジェクト共有にハードリンクを使用。`-H` なしの rsync では容量が数倍に膨らむ |
| **GitLab の完全停止** | rsync 実行前に `gitlab-ctl stop` で全サービスを down にすること。書き込みが走った状態でコピーすると DB が壊れる |
| **fstab は UUID 管理** | デバイス名（nvme1n1 等）ではなく UUID で管理。EBS の再アタッチ時にデバイス名が変わっても安全 |
| **`--delete` は使わない** | 最初の rsync では付けない。整合性確認後に差分再同期が必要な場合のみ使用 |
| **postgresql・Redis の設定変更不要** | マウントスワップ方式なら `/var/opt/gitlab/postgresql/`・`/var/opt/gitlab/redis/` ごと移動される。`gitlab.rb` 変更不要 |

---

## 関連ファイル

- [`procedure.md`](./procedure.md) — コマンド集（コピペ用）
