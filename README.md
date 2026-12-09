
# termux-backup

Полный бэкап Termux и aircrack-ng

## Восстановление Termux

```bash
pkg update && pkg upgrade -y
pkg install git tar openssl-tool -y
git clone https://github.com/denis873/termux-backup.git
cd termux-backup
tar -xzvf termux-full-backup.tar.gz -C ~/
pkg install $(cat ~/termux-packages.txt) -y
cd ~/termux-backup
tar -xzvf aircrack-ng-backup.tar.gz -C ~/
cd ~/aircrack-ng
make
make install
