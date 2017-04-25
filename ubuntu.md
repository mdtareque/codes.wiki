
### installs

    sudo apt-get update
    sudo apt-get install git
    sudo apt-get install openjdk-8-jdk
    sudo apt-get install openjdk-8-jre
    sudo apt-get install icedtea-7-plugin
    sudo apt-get install fortune
    sudo apt-get install enscript
    sudo apt-get install curl
    sudo apt-get install xclip
    
### Linux info  

    vmstat -s                          # show various memory and sy  stem stats  
    free -m  
    sudo lshw -class memory            # details about cache, ram  
    sudo lshw -businfo                 # shows all classes  
    uname -a  
    ulimit -a  
    cat /proc/sys/kernel/pid_max  
    cat /proc/sys/fs/file-max  
    lspci | grep -i Network            # wifi-driver  
    sudo dmidecode -t 16               # max-ram  
    sudo update-alternatives --config java


### Gparted

- start with root user
- unmount hard-disk
- create partition table - MBR or MSDOS default one, GPT (GUID Partition table) not compatible with windows in few scenarios
- create ext4 or ntfs partitions of required sizes
- hit 'apply' operation

As partitions are created using root user, one needs to be root to copy paster contents in this newly created drives. solution once and for all is to transfer ownership to normal user

    # assert drives are mounted
    $ sudo chown -R mtkuser:mtkuser /media/mnt/*
    $ umount /dev/sdbx




mount /dev/sda3 /mnt/
chown -R AlexN:AlexN /mnt/
umount /dev/sda3


## Linux setup from scratch


- Change grub timeout to 1 in /etc/default/grub
- enable auto-login
- Add firefox, terminal to auto-start (search 'startup' in dash)
- change clock settings to display day, AM/PM
- auto-mount drives
- create a bin directory and add the link to reusable code and links. Add bin to path in bashrc
- install vim vlc git
- sublime editor download tar from website
- sudo apt-get install python-numpy python-scipy python-matplotlib ipython ipython-notebook
- sudo apt-get install firmware-b43-installer bcmwl-kernel-source # fix wireless (http://linuxwireless.org/en/users/Drivers/b43/#Ubuntu.2FDebian)
- sudo apt-get install python-pip
- pip install nltk

youtube-dl (https://rg3.github.io/youtube-dl/download.html)

    sudo wget https://yt-dl.org/downloads/2016.03.14/youtube-dl -O /usr/local/bin/youtube-dl
    sudo chmod a+rx /usr/local/bin/youtube-dl
    # for ffmpeg on 14.04 follow
    https://www.faqforge.com/linux/how-to-install-ffmpeg-on-ubuntu-14-04/
    and https://askubuntu.com/questions/452595/cannot-add-ppa-behind-proxy-ubuntu-14-04

examples:
 
     youtube-dl --datebefore 20170420 -v --skip-download --get-filename  -o "MJ2/%(autonumber)s %(timestamp)s %(filesize)s %(filesize_approx)s %(upload_date)s %(title)s.%(ext)s" -f 'bestvideo[ext=mp4]+bestaudio[ext=m4a]/mp4' ytuser:Mesbauddinmollah > mj.filesize
    youtube-dl --max-downloads 100 --limit-rate 5M 


ssh connectionr efused port 22
http://askubuntu.com/questions/254530/ssh-refusing-connection

Other installs

- eclipse
- openjdk-7-jdk openjdk-7-jre
- tomcat7
- scrot # screenshot


- take screenshot at regular intervals, bash script, set delay=10 and export it  

    echo 'pwd= '`pwd`'delay= '$delay  
    while [[ 1 == 1 ]] ;  
    do  
        scrot '%H%M%S.png' -d$delay  
    done  



