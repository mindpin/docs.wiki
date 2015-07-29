# 介绍
http://blog.nosqlfan.com/html/1824.html  
http://1ke.co/course/351  

# 安装
http://www.rethinkdb.com/docs/install/  
咱们团队大部分成员使用的 debian 虚拟机，所以看 debian 下如何安装就可以了

# 启动
http://www.rethinkdb.com/docs/start-a-server  


或者作为系统服务
http://www.rethinkdb.com/docs/start-on-startup/

# 结合 rails 使用
http://www.rethinkdb.com/docs/rails/

-------------------------------------------------
# 电子书销售DEMO

用户登录系统后可以购买电子书，通过完成支付（模拟的支付流程）后，就可以下载购买的电子书

DEMO使用 rails + RethinkDB 实现

需要完成的逻辑包括：  
1. 用户登录认证  
2. 电子书列表  
3. 用户订单（订单分为，待支付，支付成功两种状态）  
4. 电子书下载（权限控制，支付成功的才可以下载）  