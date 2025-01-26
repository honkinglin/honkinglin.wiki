|绝对路径|用途|举例|
|--|--|--|
|/|根目录|是整个文件系统的入口，其他所有目录都挂载在它下面|
|/bin|常用的二进制命令所在目录，例如ls、cp、mkdir...|执行`ls /bin`可查看该目录下命令，如用`cp /etc/passwd ~`将`/etc/passwd`文件复制到用户家目录|
|/boot|Linux内核与系统引导程序目录|如`/boot/vmlinuz - 5.15.0 - 103 - generic`是内核文件，系统启动时加载|
|/dev|设备文件的目录，比如声卡、磁盘、光驱...|`/dev/sda`代表第一块硬盘，`dd if=/dev/zero of=/dev/sda`可对其进行简单擦除操作（危险操作需谨慎）|
|/etc|yum、rpm方式安装应用程序的默认配置文件路径|`/etc/my.cnf`是MySQL数据库的配置文件，可配置数据库参数|
|/home|用于存放用户的数据，用户的“家”目录|用户`testuser`的家目录是`/home/testuser`，可存放`/home/testuser/Downloads/file.txt`等文件|
|/var|系统与软件服务运行日志目录|`/var/log/httpd/access.log`记录Apache Web服务器的访问日志|
|/lib|启动系统与运行命令所需的共享库文件与内核模块目录|`libm.so`是数学库文件，程序进行数学运算时可能调用|
|/proc|系统运行时，进程信息与内核信息存放在此目录|`/proc/1`对应PID为1的进程信息，`cat /proc/meminfo`可查看内存信息|
|/root|Linux超级用户目录，类似于windows的administrator|超级用户`root`的`.bash_profile`文件存于`/root/.bash_profile`，用于设置环境变量|
|/sbin|系统管理命令存放目录，是超级用户root可执行命令的存放地|`fdisk`命令在此目录，用于磁盘分区，如`fdisk /dev/sda`|
|/usr|存放用户应用程序的目录，包含两个重要子目录|Firefox浏览器安装后相关文件可能在`/usr/lib/firefox`|
|/usr/local|编译方式安装程序的默认目录|编译安装的`git`可能在`/usr/local/git`，包含可执行文件、库文件等|
|/usr/src|程序源码目录|`/usr/src/linux - source - 5.15`可能存放Linux 5.15版本的内核源码| 