# 简介  
  新版CooCare服务器使用分布式架构。根据业务特点，将工程师通讯服务器(ServiceCenter)与用户通讯服务器(UserCenter) 分开实现。  
  ServiceCenter只有一个实例，而UserCenter可以有多个实例，根据业务容量需求而定。多个UserCenter前置需要Nginx实现负载均衡。 
  因为ServiceCenter只有一个实例，所以，达到容量上限之后，需要对业务进行分区。比如为某大型企业提供远程服务，可以在构建之初将  
  服务器群组规划到一个独立的区域中，其中包含ServiceCenter,UserCenter,redis,mysql,MessageRouter等。总之，是个与其他区域无关  
  的独立运作环境。  
# 架构图  
  ![架构图](https://github.com/housekeeper-software/coocare/blob/main/coocare.jpg) 
  
# UserCenter  
## 概要  
  每个UserCenter需要对外提供两个端口，一个端口用于客户端的TCP方式连接，另外一个端口用于客户端的WebSocket方式连接。其中， 
  WebSocket方式连接可以用于UWP版本，或者网页版本，也可以用于移动客户端版本。当然，Desktop版本也可以使用。WebSocket连接方式比起TCP连接对  
  服务器压力略大，但也可支撑数十万的连接数。TCP连接方式更加轻量级，效率略高些。  
  每个UserCenter需要配置两条RPC连接，一条连接到ServiceCenter，用于与工程师通讯，另外一条连接到MessageRouter，用于在不同的UserCenter之间  
  转发消息。比如踢人消息和多端登录消息，而消息的接收者位于其他的UserCenter上，这时候需要MessageRouter帮忙中转这条消息到指定的UserCenter。  
## 配置说明  
  多个UserCenter实例可以部署到不同的主机上，这样，可以使用相同的端口。也支持部署到同一台主机上，这时候需要从不同的目录下启动，并且侦听的端口需要  
  有区别。此刻，Nginx的配置则需要注意到细节的差别。配置文件名称为：servicecenter.json，与可执行文件在同级目录下。不同目录下的实例需要在当前目录下  
  配置servicecenter.json。 即使现在用户数不多，也可以配置多个实例，这样可以有效利用系统资源。  
  **这里有个关键点：每个UserCenter甚至是ServiceCenter需要一个唯一的serviceId，即使位于同一个主机上。redis需要这些信息作为key。 更多细节，稍后单独讲述**。   
  关于Shell，一般，我们可以通过可执行文件增加命令行的方式实现对运行中的实例的简单控制或者查询实时用户数连接数之类的。新版的Shell功能进行了优化，只要分开  
  在不同的目录，同一个名称的可执行文件shell功能可以正常使用。 这里的关键是在可执行文件当前目录执行shell功能。 配置文件格式如下：    
~~~

{
  **"server_id":"bjuc"**, //在当前服务器集群中，必须保持唯一性  
  "console_log_level": 0, //log等级，生产环境设置为2 
  "heartbeat_timeout_ms": 300000, //连接超时时间，建议是300秒，表示超过300秒没有交互，认为连接中断。  
  "timing_wheel_granularity": 10, //用于处理心跳和超时。  
  "user_buckets": 128,  //根据UID将用户存储到不同的桶里，提高读写锁的效率，128是上限。  
  "max_conn_thread_count": 5, //TCP连接线程数，根据CPU核心数而定。  
  "max_task_thread_count": 5, //任务处理线程数，根据CPU核心数而定。  
  "memory_monitor_release_threshold": 60, //当服务器内存使用率超过这个数，开始回收内存。  
  "memory_monitor_io_interval_ms": 300000,//检测内存使用率的周期。  
  "boss_listen_port": 13888, //TCP侦听端口，只允许一个。  
  "redis_ip": "127.0.0.1", //redis数据库地址  
  "redis_port": 6379, //redis数据库连接端口  
  "ws_port": 13889, //webservice登录端口  
  "ws_options": 0, //websocket的一些选项，可以参考libwebsockets官方网站  
  "ws_protocol_name": "ws", //websocket scheme，客户端连接时，ws://ip:port。  
  "max_websocket_thread_count":5, //websocket连接线程数  
  "websocket_ka_string":"300,6,60", //websocket连接超时的一些设定  
  "push_server_url": "http://xxx/push", //如果需要推送，这里给出推送的web service请求接口地址。  
  "force_push": true, //是否强制推送，由于TCP连接是否存活，有一定的超时时间，如果强制推送，就是同样的消息也走推送到达。默认：YES  
  "enable_user_push":true, //是否允许用户端推送。能够支持推送的一般包括UWP，android，IOS等平台。desktop不支持。  
  "private_key_string": "", //如果启用TLS通讯，则需要配置证书的密码。  
  "service_center_server":"127.0.0.1:12890",//ServiceCenter的RPC服务器地址  
  "message_router_server":"127.0.0.1:10888",//MessageRouter的RPC服务器地址  
  "strictly_transfer_message":true //严格转发模式，转发之前需要从redis中查询用户在线状态。如果为false，则只要RPC可用，则转发。  
}
~~~
