## HTTP服务
http服务是基于[gin](https://github.com/gin-gonic/gin)框架实现的，同时整合[endless](github.com/fvbock/endless)实现http服务的平滑重启和平滑关闭。

## 信号处理
HTTP服务会监听如下的信号: SIGHUP、SIGUSR1、SIGUSR2、SIGINT、SIGTERM和SIGTSTP。

- SIGHUP：fork一个子进程，监听父进程TCP端口、接管文件描述符号等，父进程会等待处理中的请求连接结束后退出。也就是平滑重启。

- SIGINT和SIGTERM：会先等待处理中的请求结束后关闭服务，即平滑关闭。

- SIGUSR2 will trigger hammerTime

- SIGUSR1和SIGTSTP：监听的信号，但是应用不做任何处理。
