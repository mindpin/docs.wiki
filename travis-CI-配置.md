### 注册
打开 https://travis-ci.org/  

如下图，点击通过Github登录  
![注册](http://i.teamkn.com/i/aCWhr2ps.png)  

Github授权，需要确认  
![授权](http://i.teamkn.com/i/ltmbJT8J.png)  

需要输入密码  
![Github密码验证](http://i.teamkn.com/i/a1jmWtci.png)  

### 添加Github项目
![添加Github项目](http://i.teamkn.com/i/HJXcUxb8.png)  

选择项目
![选择项目](http://i.teamkn.com/i/sRxrWNjQ.png)  

给项目添加**.travis.yml**  
各种语言样板，可以参考（http://docs.travis-ci.com/user/language-specific/）  

push之后，可以看到任务已经开始  

下图为任务完成时候的图片，可以看到任务失败  
![任务](http://i.teamkn.com/i/iHGGyVJU.png)  

点开查看原因是，从github安装gem,超过10分钟，被干掉了  
![任务被干掉](http://i.teamkn.com/i/P4jNsOpb.png)

