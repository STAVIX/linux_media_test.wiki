Welcome to the linux_media_test wiki!

You have to remove the old version drivers,before you install new linux drivers.
sudo rm -rf  /lib/modules/$(uname -r)/kernel/drivers/media/*

git clone --depth=1 https://github.com/STAVIX/linux_media_test.git
git clone https://github.com/STAVIX/media_build_test.git

cd media_build_test
make dir DIR=../linux_media_test
make allyesconfig
make -j8 
sudo make install

reboot

Note: this driver is only for usage of test.