# 简介  
  新版CooCare服务器使用分布式架构。根据业务特点，将工程师通讯服务器(ServiceCenter)与用户通讯服务器(UserCenter) 分开实现。  
  ServiceCenter只有一个实例，而UserCenter可以有多个实例，根据业务容量需求而定。多个UserCenter前置需要Nginx实现负载均衡。 
  因为ServiceCenter只有一个实例，所以，达到容量上限之后，需要对业务进行分区。比如为某大型企业提供远程服务，可以在构建之初将  
  服务器群组规划到一个独立的区域中，其中包含ServiceCenter,UserCenter,redis,mysql,MessageRouter等。总之，是个与其他区域无关  
  的独立运作环境。  
# 架构图  
  ![架构图](https://github.com/housekeeper-software/coocare/blob/main/coocare.jpg) 
## 
