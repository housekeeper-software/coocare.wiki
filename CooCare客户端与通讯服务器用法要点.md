# 概要  
  分布式架构和多端在线的能力使得客户端开发时需要有些注意事项。  
# 在线和离线  
  多端登录的时候，每个端登录和离线都会发通知给需要知道的终端。所以，按照多端登录的原理，客户端需要维持一个客户的多个端的在线状态。  
  比如桌面端离线，但是UWP还在线，此刻不算离线，因为服务器依然可以通过UWP端转发消息到对端。  
  再者，如果对端支持推送，即使没有连接，也是可以使得对端收到消息。  
# 用户查询工程师状态  
  新版本服务器，可能返回state=0（表示离线）的结果，但此刻一定是移动端且有pushid。请检查客户端旧版本是否判断state。  
  对于新版本客户端，如果支持推送应该理解为在线。  
# 高级查询  
  服务器新增queryex命令，可以查询一个或者多个终端的所有端登录信息和在线信息。新版本的工程师端可以使用此命令。用户端和既有版本依然使用以前的命令。    
  查询方法：  
~~~
cmd: queryex  
control：["xxx","xxx"]，json数组，不用区分用户类型，在redis中都是唯一的。  
返回：[{},{}...],json数据，每个元素都是一个用户信息字典，如下：   

` 
  root->SetString("uid", user.uid);
  root->SetInteger("type", user.user_type);
  root->SetString("channel_id", user.channel_id);
  root->SetInteger("state", user.state);
  root->SetInteger("platform", user.platform);
  root->SetString("sid", user.sid);
  root->SetString("push_id", user.push_id);
`
uid可能会重复出现，表示一个账号的不同端的登录信息。这些信息在redis中是持久化存储，在用户登录的时候会更新，其他时间不会改变。  
state：用户实时在线状态。  
sid:最近登录的UserCenter  
push_id：如果存在的话，表示这个账号支持推送。此刻无需关心在线状态，直接可以给用户发消息。  
platform:就是最近一次用户登录的平台。  
~~~
# 消息转发成功与否的概念  
服务器有两种转发的工作模式，严格模式，和非严格模式。对UserCenter和ServiceCenter这两个概念还有所不同。  
简单的话，严格模式，就是转发之前检测的比较严格，不考虑可以推送的情况。因为在支持推送的场景下，永远在线，永远都可以转发。  
非严格模式，只要RPC正常就算转发成功。具体到了对端服务器是否成功，没有进一步的反馈。  
如果需要准确的信息，可以在应用层扩展协议来实现，比如已收到回复ack，已读回复ack等等。  
默认情况下，UserCenter配置成严格模式，ServiceCenter配置成非严格模式。  