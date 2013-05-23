  
------  
  
# 当前4.0版本压力测试  
## windows  
2013-04-14  
本机IOCP测试  CPU I3-3550, MEM 8G  
单台机器开启测试服务端和所有测试客户端.  
60K并发测试.    
每个link以每秒1次 每次1K的频率向IOCP服务器发送数据 IOCP然后把数据原样返回 客户端做数据完整性校验.  
### 测试结果: 60K并发 吞吐量120M  服务端每秒120,000次的消息包处理与收发 CPU总占用小于1%.  
  
  
2013-04-14 14:38:09 LOG_INFO TotalLinked:60000,  TotalClosed:0   
	,  TotalRecvd:25058.6289 M,  TotalSent:25058.6289 M, Recv Speed:58.5104 M,  Send Speed:58.5104 M,   
	,  TotalRecvCount:51320072,  TotalSentCount:25660036,  RecvCount Speed:119829.2000 ,  SendCount   Speed:59914.6000 ( ..\main.cpp ) : 104   
2013-04-14 14:38:14 LOG_INFO TotalLinked:60000,  TotalClosed:0   
	,  TotalRecvd:25350.1133 M,  TotalSent:25350.1133 M, Recv Speed:58.2969 M,  Send Speed:58.2969 M,   
	,  TotalRecvCount:51917032,  TotalSentCount:25958516,  RecvCount Speed:119392.0000 ,  SendCount   Speed:59696.0000 ( ..\main.cpp ) : 104    


## linux  
2013-04-14  
同windows测试硬件环境 通过VMWare模拟linux操作系统  
单台机器开启测试服务端和所有测试客户端.  
40K并发测试.    
每个link以每秒1次 每次1K字节的频率向EPOLL服务器发送数据 EPOLL然后把数据原样返回 客户端做数据完整性校验.  
### 测试结果: 40K并发 吞吐量80M  服务端每秒80,000次的消息包处理与收发,  CPU总占用小于30%.   
  
2013-04-14 14:03:20 LOG_INFO TotalLinked:40000,  TotalClosed:0   
        ,  TotalRecvd:6701.3877 M,  TotalSent:6701.3877 M, Recv Speed:39.0660 M,  Send Speed:39.0662 M,   
        ,  TotalRecvCount:13724442,  TotalSentCount:6862221,  RecvCount Speed:80007.2000 ,  SendCount   Speed:40003.8000 ( /mnt/hgfs/E/github/zsummer/test/zsummer_server/main.cpp ) : 104   
2013-04-14 14:03:25 LOG_INFO TotalLinked:40000,  TotalClosed:0   
        ,  TotalRecvd:6896.7422 M,  TotalSent:6896.7422 M, Recv Speed:39.0709 M,  Send Speed:39.0709 M,  
        ,  TotalRecvCount:14124528,  TotalSentCount:7062264,  RecvCount Speed:80017.2000 ,  SendCount   Speed:40008.6000 ( /mnt/hgfs/E/github/zsummer/test/zsummer_server/main.cpp ) : 104   



#3.0版本压力测试数据  
/*  
 12.6.9  
 CPU: E8400  
 MEM: 4G  

 测试方法  服务端开两个线程处理 把接收到的包原样返回 客户端做数据校验  
         两个测试客户端 每个客户端8K连接, 每个连接每秒200字节的数据 . 

 16K并发 客户端压力为5%,  服务端为5%  
 30K并发 客户端60%, 服务端60%  
  
 测试方法改为 每10秒一个200字节的数据   
 32K并发 服务端占CPU 8%, 客户端9%  
*/


/*
virtualbox 虚拟机 8K并发 每个连接每秒一个200字节的数据, 稳定.  
40%CPU 其中us0.5%, %6hi %24si %4sy  虚拟机网卡性能太次.   
  
virtualbox 虚拟机  28K并发 每个连接每10秒一个200字节的数据   
24%CPU 其中 us0.3%  17.2$si  宿主主机10%的CPU占用,  客户端6%的占用  
  
vmware 虚拟机 8K并发 每个连接每秒一个200字节的数据.  8.0%CPU 其中us0.3%, %0.2hi %3.4si %0.7sy  
vmware 虚拟机 16K并发 每个连接每秒一个200字节的数据.  17.0%CPU 其中us0.5%, %0.2hi %7.1si %1.5sy  
vmware 虚拟机 23K并发 每个连接每秒一个200字节的数据.  27.0%CPU 其中us0.8%, %0.3hi %11.1si %2.1sy 

