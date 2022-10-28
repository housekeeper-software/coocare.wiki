# 准备工作
~~~
从v2\server\docker\docker-compose\eproxy 获取部署文件
修改 docker-compose中的两个配置:
- EPROXY_QUERY_URL= #获取需要登录的工程师列表
- EPROXY_LOGIN_URL= #获取某个工程师的登录token等
~~~

# 部署
~~~
执行./init.sh
这个脚本将部署 rabbit, eproxy两个容器
~~~