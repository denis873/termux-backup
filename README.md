pkg update && pkg upgrade -y
pkg install git tar openssl-tool
git clone git@github.com:denis873/termux-backup.git
cd termux-backup
tar -xzvf termux-full-backup.tar.gz -C ~/
pkg install $(cat ~/termux-packages.txt)

cd ~/termux-backup
tar -xzvf aircrack-ng-backup.tar.gz -C ~/
cd ~/aircrack-ng
make
make install
