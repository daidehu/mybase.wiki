crouton

开发者模式：

esc+F3，power
注意设置root密码

设置chronos密码

ctrl+alt+F3
login as root

安装：
sudo sh ～/Download/crouton -t 

启动：

sudo startxfce4
abc
daidehu/abc


更新：
sudo sh -e ~/Downloads/crouton -u -n precise
*chrootname: 所安装的ubuntu的版本代号，12.04是precise，14.04是trusty。

删除：
sudo delete-chroot chrootname 可以卸载掉这个系统。

备份：
sudo edit-chroot -b precise   我装的是12.04
trusty是14.04，根据安装的版本不同有所不同，备份文件放在Downloads文件夹，建议将这个*.tar.gz通过U盘复制到别的地方去或者上传到网盘中，因为博主经常对chromeOS进行powerwash，存放的所有文件会被清空。

恢复：
sudo sh ~/Downloads/crouton -f ~/Downloads/*.tar.gz

sudo edit-chroot -r -r -f ~/Downloads/*.tar.gz

*.tar.gz替换成你备份文件的名字