# 准备工作
~~~
从v2\server\docker\docker-compose\eproxy 获取部署文件
修改 docker-compose中的两个配置:
- EPROXY_QUERY_URL= #获取需要登录的工程师列表
- EPROXY_LOGIN_URL= #获取某个工程师的登录token等
- EPROXY_COMMUNICATION_SERVER=192.168.0.105:10990 #这个会被 EPROXY_LOGIN_URL返回的地址覆盖
- EPROXY_MYSQL=数据库ip/域名,3306,root,root,mysql,eproxy_failure
- EPROXY_RABBITMQ=本机ip:5672,/,root,ssc82893388,huiguanjia_dl
~~~

# 参数解析
~~~
EPROXY_COMMUNICATION_SERVER:通讯服务器内网ip，端口是10990，这是tcp端口，不是wss端口
EPROXY_MYSQL: 数据库ip，端口，用户名，密码，数据库名，表名
EPROXY_RABBITMQ:服务器地址，一般和eproxy装在一起，就是本机ip
~~~

# 部署
~~~
执行./init.sh
这个脚本将部署 rabbit, eproxy两个容器
~~~