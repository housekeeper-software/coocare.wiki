# 简介
现在全部改成docker-compose部署方式，比较简单。  
以前是将所有的程序放在一个镜像里，这个管理和维护比较复杂。现在将三个程序分为三个镜像：  
registry.cn-shanghai.aliyuncs.com/smartlife-docker/messageroute:latest: usercenter之间的消息转发  
registry.cn-shanghai.aliyuncs.com/smartlife-docker/servicecenter:latest：工程师服务器  
registry.cn-shanghai.aliyuncs.com/smartlife-docker/usercenter:latest：用户登录服务器  
一般，我们会启动2-3个usercenter容器，servicecenter只有一个，messageroute只有一个  
# 配置
目前提供的配置文件是不需要修改的，因为改成由docker-compose.yml来配置，这样比较方便。所以，配置文件基本不再需要修改。  
目前的配置文件已经删除了redis，mysql，url等配置，只保留一些不怎么可能改动的部分。  
# 简单的方式
****先修改 docker-compose.yml ************  
通过执行init.sh可以一次完成部署。前提是一台新服务器（dedian 10.9)，什么都不用装。将几个文件复制到某个目录即可。  

# docker-compose.yml
这里演示了创建三个usercenter，负载均衡相应的要改下  
/etc/haproxy/haproxy.cfg  
systemctl restart haproxy  
~~~
version: '3.1'
services:
  messageroute:
    image: registry.cn-shanghai.aliyuncs.com/smartlife-docker/messageroute:latest
    restart: always
    container_name: "messageroute"
    privileged: true
    ports:
      - "11888:11888" #messageroute listen tcp port
    volumes:
      - /usr/local/coocare/messageroute/etc:/app/etc
      - /usr/local/coocare/messageroute/log:/app/log
      - /etc/localtime:/etc/localtime
    environment:
      - "TZ=Asia/Shanghai"
    networks:
      default:
        ipv4_address: 172.18.0.12

  servicecenter:
    image: registry.cn-shanghai.aliyuncs.com/smartlife-docker/servicecenter:latest
    restart: always
    container_name: "servicecenter"
    privileged: true
    ports:
      - "12888:12888" #tcp listen port
      - "12889:12889" #websocket listen port
      - "11889:11889" #servicecenter listen port,comminucation with all usercenter
    volumes:
      - /usr/local/coocare/servicecenter/etc:/app/etc
      - /usr/local/coocare/servicecenter/log:/app/log
      - /etc/localtime:/etc/localtime
    environment:
      - "TZ=Asia/Shanghai"
      - COOCARE_SERVER_ID=bjsc1
      - COOCARE_REDIS=192.168.0.107,6379,10000,ssc82893388
      - COOCARE_MYSQL=192.168.0.107,3306,root,root,mysql,cc5_engineer_online,600
      - COOCARE_PUSHURL=https://www.baidu.com/msg
      - COOCARE_STATEURL=https://www.baidu.com/msg
      - COOCARE_CONNECT_THREAD=10
      - COOCARE_TASK_THREAD=10
      - COOCARE_WEBSOCKET_THREAD=2
      - COOCARE_HEARTBEAT=720000
      - COOCARE_ENABLEPROXY=true
      - COOCARE_FORCEPUSH=true
      - COOCARE_RECORD=false
      - COOCARE_RABBITMQ=
    networks:
      default:
        ipv4_address: 172.18.0.13

  usercenter-bjuca:
    image: registry.cn-shanghai.aliyuncs.com/smartlife-docker/usercenter:latest
    restart: always
    container_name: "usercenter-bjuca"
    privileged: true
    ports:
      - "13888:13188" #tcp listen port 
      - "13889:13189" #websocket listen port
    volumes:
      - /usr/local/coocare/usercenter/etc:/app/etc
      - /usr/local/coocare/usercenter/a/log:/app/log
      - /etc/localtime:/etc/localtime
    environment:
      - "TZ=Asia/Shanghai"
      - COOCARE_SERVER_ID=bjuca
      - COOCARE_REDIS=192.168.0.107,6379,10000,ssc82893388
      - COOCARE_PUSHURL=https://www.baidu.com/msg
      - COOCARE_CONNECT_THREAD=10
      - COOCARE_TASK_THREAD=10
      - COOCARE_WEBSOCKET_THREAD=2
      - COOCARE_HEARTBEAT=720000
      - COOCARE_ENABLEPROXY=true
      - COOCARE_FORCEPUSH=true
      - COOCARE_RECORD=false
      - COOCARE_RABBITMQ=
    networks:
      default:
        ipv4_address: 172.18.0.14

  usercenter-bjucb:
    image: registry.cn-shanghai.aliyuncs.com/smartlife-docker/usercenter:latest
    restart: always
    container_name: "usercenter-bjucb"
    privileged: true
    ports:
      - "14888:13188" #tcp listen port 
      - "14889:13189" #websocket listen port
    volumes:
      - /usr/local/coocare/usercenter/etc:/app/etc
      - /usr/local/coocare/usercenter/b/log:/app/log
      - /etc/localtime:/etc/localtime
    environment:
      - "TZ=Asia/Shanghai"
      - COOCARE_SERVER_ID=bjucb
      - COOCARE_REDIS=192.168.0.107,6379,10000,ssc82893388
      - COOCARE_PUSHURL=https://www.baidu.com/msg
      - COOCARE_CONNECT_THREAD=10
      - COOCARE_TASK_THREAD=10
      - COOCARE_WEBSOCKET_THREAD=2
      - COOCARE_HEARTBEAT=720000
      - COOCARE_ENABLEPROXY=true
      - COOCARE_FORCEPUSH=true
      - COOCARE_RECORD=false
      - COOCARE_RABBITMQ=
    networks:
      default:
        ipv4_address: 172.18.0.15

  usercenter-bjucc: 
   image: registry.cn-shanghai.aliyuncs.com/smartlife-docker/usercenter:latest
   restart: always
   container_name: "usercenter-bjucc"
   privileged: true
   ports:
    - "15888:13188" #tcp listen port 
    - "15889:13189" #websocket listen port
   volumes:
    - /usr/local/coocare/usercenter/etc:/app/etc
    - /usr/local/coocare/usercenter/c/log:/app/log
    - /etc/localtime:/etc/localtime
   environment:
    - "TZ=Asia/Shanghai"
    - COOCARE_SERVER_ID=bjucc
    - COOCARE_REDIS=192.168.0.107,6379,10000,ssc82893388
    - COOCARE_PUSHURL=https://www.baidu.com/msg
    - COOCARE_CONNECT_THREAD=10
    - COOCARE_TASK_THREAD=10
    - COOCARE_WEBSOCKET_THREAD=2
    - COOCARE_HEARTBEAT=720000
    - COOCARE_ENABLEPROXY=true
    - COOCARE_FORCEPUSH=true
    - COOCARE_RECORD=false
    - COOCARE_RABBITMQ=
   networks:
    default:
      ipv4_address: 172.18.0.16

networks:
  default:
    external:
      name: coocare


~~~

# usercenter扩展
~~~
如果部署在单独的服务器上，只要从上面复制一个过去就可以了，不同的服务器可以使用相同的端口。  

在docker-compose.yml增加usercenter,需要修改的地方： 
 usercenter-bjucc: 这个要改  
 - /usr/local/coocare/usercenter/c/log:/app/log，将其中的c换成别的，确保日志不会输出到其他容器的文件里  
    - "15888:13188" #tcp listen port 前面的换个端口，后面的不要改，所有容器使用同样的内部端口  
    - "15889:13189" #websocket listen port 前面的换一个端口。。。。  

- COOCARE_SERVER_ID=bjucc： serverid要改，确保唯一性，redis的里key    
      ipv4_address: 172.18.0.16，换一个ip，这个是虚拟网桥上的ip，换其他的ip  

修改haproxy.cfg  
listen usercenter-websocket-10889  
    增加 server websrv2 127.0.0.1:15889 check
listen usercenter-tcp-10888  
    增加 server s2 127.0.0.1:15888 weight 1 maxconn 200000 check  send-proxy
#重启 haproxy  
systemctl restart haproxy
~~~
