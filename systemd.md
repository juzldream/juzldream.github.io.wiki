#### 1、systend新特性

- 系统引导时实现服务并行启动

- 按需激活进程

- 系统状态快照

- 基于依赖关系定义服务控制逻辑

#### 2、核心概念：unit

unit由其相关配置文件进行标识、识别和配置；文件中主要包含了系统服务、监听的socket、保持的快照以及其它与init相关的信息；这些配置文件主要保持在：

```undefined
/usr/lib/systemd/system
/run/systemd/system
/etc/systemd/system
```

#### 3、unit的常见类型

- Service unit：文件扩展名为.service，用于定义系统服务

- Target unit：文件扩展名为.target，用于模拟实现“运行级别”

- Device unit：文件扩展名为.device，用于定义内核识别的设备

- Mount unit：文件扩展名为.mount，定义文件系统挂载点

- Socket unit：文件扩展名为.socket，用于标识进程间通信用到的soucket文件

- Snapshot unit：文件扩展名为.snapshot，管理系统快照

- Swap unit：文件扩展名为.swap，用于表示swap设备

- Automount unit：文件扩展名为.auotmount，文件系统自动挂载点设备

- Path unit：文件扩展名为.path，用于定义文件系统中的一文件或目录

#### 4、关键特性

- 基于socket的激活机制：socket与程序分离

- 基于bus的激活机制

- 基于device的激活机制

- 基于path的激活机制

- 系统快照，保持各unit的当前状态信息与持久储存设备中

- 向后兼容 service init 脚本，/etc/init.d/；不是由systemd启动的服务，systemctl无法与之通信

#### 5、管理系统服务

service httpd [status|start|restart|stop|condrstart]

systemctl [status|start|restart|stop|try-restart] httpd.service

```Shell
#重载或重启服务
systemctl reload-or-restart httpd.service
#重载或条件式重启服务
systemclt reload-or-try-restart httpd.service
#查看某服务当前激活与否的状态
systemctl is-active httpd.service
#查看所有已激活的服务
systemctl list-units -t service == chkconfig --list
#查看所有服务
systemctl list-units -t service -a
#开机自启
systemctl enable httpd.service  chkconfig httpd on
#禁止开机自启
systemctl disable httpd.service chkconfig httpd off
#查看服务是否开机自启
systemctl is-enabled httpd.service chkconfig --list
#禁止服务开机启动
systemctl mask httpd.service
#取消
systemctl unmask httpd.service
#查看服务的依赖关系
systemctl list-dependencies httpd.service
```

#### 6、管理target units

CentOS 6 运行级别

```Bash
cat /etc/inittab
#0 系统停机状态，系统默认运行级别不能设为0，否则不能正常启动。其实就是关机。
#1 单用户工作状态，root权限，用于系统维护，禁止远程登陆.在忘记root密码时一般用这个运行级别，进去修改root密码。
#2 多用户状态(没有NFS)，没有网络连接。
#3 完全的多用户状态(有NFS)，登陆后进入控制台命令行模式。 linux很常见的运行级别
#4 系统未使用，保留。
#5 X11控制台，登陆后进入图形GUI模式。就是图形模式。
#6 系统正常关闭并重启，默认运行级别不能设为6，否则不能正常启动。
```

查看命令

```Bash
#级别查看
runlevel
who -r
systemctl list-units -t target
#级别切换
init 0
systemcal isolate name.target
systemcal isolate name.target -a
#查看默认运行级别
systemctl get-default
#修改默认运行级别
systemctl set-default name.target
#切换至急救模式
systemctl rescue
#切换至emergency模式
systemcal emergency
```

CentOS 7

```Plain
#0 runlevel0.target poweroff.target
#1 runlevel1.target rescue.target 救援模式
#2 runlevel2.target multi-user.target
#3 runlevel3.target multi-user.target
#4 runlevel4.target multi-user.target
#5 runlevel5.target graphical.target
#6 runlevel6.target reboot.target
```

#### 7、其它常用命令

```Bash
#关机
systemctl halt 
systemctl poweroff
#重启
systemctl reboot
#挂起
systemctl suspend
#快照并挂起
systemctl hybrid-sleep
```

#### 8、Service unit file组成

- [unit]：定义与unit类型无关的通用选项，提供unit描述信息、unit行为及依赖关系等
  - Description：描述信息，意义性描述
  - After：定义unit的启动次序，表示当前unit应该晚于哪些unit启动
  - Requies：依赖到的其他units，强依赖，被依赖的units无法激活，当前unit无法激活
  - Wants：依赖到的其他units，弱依赖
  - Confilcts：定义units间的冲突关系

- [service]：与特定类型相关的专用选项，此处为service类型
  - Type：用于定义影响ExecStart及相关参数的功能的unit进程启动类型
    - simple
    - forking
    - oneshot
    - dbus
    - notify
    - idle
  - Environmentfile：环境配置文件
  - ExecStart：指明用于启动unit要运行命令或脚本
  - ExecStartPre
  - ExecStartPort
  - ExecReload
  - ExecStop
  - KillSignal
  - PrivateTmp

- [install]：定义由“systemclt enable”以及“systemctl disable”命令在实现服务启用或禁用时用到的一些选项
  - WantedBy
  - Alias
  - RequireBy：被哪些units所依赖