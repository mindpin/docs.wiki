官网地址 https://floobits.com aa



这个东西有如下特点：  
1. 可以多个人远程协同编辑代码  
2. 协同编辑代码时，每个成员可以分别使用自己习惯的代码编辑器，不用全部成员统一代码编辑器  
3. 如果自己身边机器没有任何代码编辑器，也没有关系，它提供了一个 web 代码编辑器  
4. 可以共享自己的命令行  
5. 可以共享自己的屏幕  
6. 可以语音视频

# 创建协同工程
在进行协同编辑工作前，需要先创建一个协同工程，创建的方式有很多种：  
1. 用已经安装配置好floobits插件的代码编辑器来创建  
2. 从github引入  
3. web页面创建，然后填写网络版本库地址，支持 git svn hg  

# 进行协同编辑

### 通过代码编辑器插件去使用 floobits

floobits 目前已知提供了  Sublime Text, Neovim, Intellij IDEA, Atom 这些代码编辑器的插件支持  
只需要给这些代码编辑器装个插件就可以使用了  
安装插件说明在 https://floobits.com/help/plugins

### 直接浏览器使用floobits

# 同步协同的代码到测试服务器
有的时候某些功能需要在公网上才能测试运行效果，这个时候就需要把代码放到公网的测试服务器上测试运行效果，以前的做法是改一点代码就用 git push 并在测试服务器 git pull，这样太繁琐了。  
借助 floobits 提供的 floomatic 这个工具，就可以实时的把正在编辑的代码同步到测试服务器并测试运行效果
使用说明见 https://floobits.com/help/floomatic

# 共享屏幕
需要使用 chrome 并安装插件来实现  https://floobits.com/help/webrtc

# 共享命令行
使用方法 https://floobits.com/help/flootty

-------------


**还有其他很多方式**，详见 https://floobits.com/help



