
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
