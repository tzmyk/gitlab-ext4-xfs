# コマンド集（コピペ用）

実際の移行作業でそのまま使えるコマンドをまとめたファイルです。
詳細・背景は [README.md](./README.md) を参照してください。

## 事前確認

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT
df -hT
getenforce
```

## Phase 1: ext4 セットアップ

```bash
# フォーマット・マウント
sudo mkfs.ext4 /dev/nvme1n1
sudo mkdir -p /var/opt/gitlab
sudo mount /dev/nvme1n1 /var/opt/gitlab

# fstab 登録
EXT4_UUID=$(sudo blkid -s UUID -o value /dev/nvme1n1)
echo "UUID=$EXT4_UUID /var/opt/gitlab ext4 defaults 0 2" | sudo tee -a /etc/fstab

# GitLab CE インストール
curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | sudo bash
sudo EXTERNAL_URL="http://<YOUR_IP>" dnf install -y gitlab-ce

# 初期パスワード確認
sudo cat /etc/gitlab/initial_root_password

# データ構成記録
df -hT /var/opt/gitlab
sudo du -sh /var/opt/gitlab/*
sudo find /var/opt/gitlab -type f | wc -l
```

## Phase 2: XFS ディスク準備

```bash
sudo mkfs.xfs /dev/nvme2n1
sudo mkdir -p /mnt/gitlab-xfs
sudo mount /dev/nvme2n1 /mnt/gitlab-xfs
```

## Phase 3: 移行

```bash
# GitLab 停止
sudo gitlab-ctl stop
sudo gitlab-ctl status

# rsync（全データコピー）
sudo rsync -aHv --checksum /var/opt/gitlab/ /mnt/gitlab-xfs/

# 整合性確認
sudo du -sh /var/opt/gitlab/ /mnt/gitlab-xfs/
sudo find /var/opt/gitlab -type f | wc -l
sudo find /mnt/gitlab-xfs  -type f | wc -l

# マウントスワップ
sudo umount /var/opt/gitlab
sudo umount /mnt/gitlab-xfs
sudo mount /dev/nvme2n1 /var/opt/gitlab

# fstab 更新
XFS_UUID=$(sudo blkid -s UUID -o value /dev/nvme2n1)
sudo sed -i "/$EXT4_UUID/d" /etc/fstab
echo "UUID=$XFS_UUID /var/opt/gitlab xfs defaults 0 2" | sudo tee -a /etc/fstab

# SELinux コンテキスト修正
sudo restorecon -Rv /var/opt/gitlab/

# GitLab 起動
sudo gitlab-ctl start
sudo gitlab-ctl status
```

## Phase 4: 検証

```bash
df -hT /var/opt/gitlab
sudo gitlab-psql -d gitlabhq_production -c "SELECT COUNT(*) FROM projects;"
sudo gitlab-redis-cli PING
sudo gitlab-backup create
sudo gitlab-ctl tail
```

## Phase 5: クリーンアップ

```bash
# テンポラリマウントポイント削除
sudo rmdir /mnt/gitlab-xfs
# ext4 ディスク（nvme1n1）は AWS コンソールからデタッチ可
```
