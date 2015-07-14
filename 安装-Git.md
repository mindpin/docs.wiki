最早Git是在Linux上开发的，很长一段时间内，Git也只能在Linux和Unix系统上跑。不过，慢慢地有人把它移植到了Windows上。现在，Git可以在Linux、Unix、Mac和Windows这几大平台上正常运行了。

要使用Git，第一步当然是安装Git了。根据你当前使用的平台来阅读下面的文字：

### 在Linux上安装Git

首先，你可以试着输入`git`，看看系统有没有安装Git：

    $ git
    The program 'git' is currently not installed. You can install it by typing:
    sudo apt-get install git
    

像上面的命令，有很多Linux会友好地告诉你Git没有安装，还会告诉你如何安装Git。

如果你碰巧用Debian或Ubuntu Linux，通过一条`sudo apt-get install git`就可以直接完成Git的安装，非常简单。

<video width="638" height="478" controls>
<source src="http://brightcove.vo.llnwd.net/v1/uds/pd/72312210001/201505/2937/72312210001_4229443850001_git-apt-install.mp4">
<source src="http://liaoxuefeng-liaoxuefeng.stor.sinaapp.com/learngit/video/git-apt-install.mp4">
</video>

老一点的Debian或Ubuntu Linux，要把命令改为`sudo apt-get install git-core`，因为以前有个软件也叫GIT（GNU Interactive Tools），结果Git就只能叫`git-core`了。由于Git名气实在太大，后来就把GNU Interactive Tools改成`gnuit`，`git-core`正式改为`git`。

如果是其他Linux版本，可以直接通过源码安装。先从Git官网下载源码，然后解压，依次输入：`./config`，`make`，`sudo make install`这几个命令安装就好了。

### 在Mac OS X上安装Git

如果你正在使用Mac做开发，有两种安装Git的方法。

一是安装homebrew，然后通过homebrew安装Git，具体方法请参考homebrew的文档：[http://brew.sh/][0]。

第二种方法更简单，也是推荐的方法，就是直接从AppStore安装Xcode，Xcode集成了Git，不过默认没有安装，你需要运行Xcode，选择菜单"Xcode"-\>"Preferences"，在弹出窗口中找到"Downloads"，选择"Command Line Tools"，点"Install"就可以完成安装了。

![install-git-by-xcode](/files/attachments/001384907061183ba2a452af9de4a8a8640339239bc3e5e000/0)

Xcode是Apple官方IDE，功能非常强大，是开发Mac和iOS App的必选装备，而且是免费的！

### 在Windows上安装Git

实话实说，Windows是最烂的开发平台，如果不是开发Windows游戏或者在IE里调试页面，一般不推荐用Windows。不过，既然已经上了微软的贼船，也是有办法安装Git的。

Windows下要使用很多Linux/Unix的工具时，需要Cygwin这样的模拟环境，Git也一样。Cygwin的安装和配置都比较复杂，就不建议你折腾了。不过，有高人已经把模拟环境和Git都打包好了，名叫msysgit，只需要下载一个单独的exe安装程序，其他什么也不用装，绝对好用。

msysgit是Windows版的Git，从[http://msysgit.github.io/][1]下载，然后按默认选项安装即可。

安装完成后，在开始菜单里找到"Git"-\>"Git Bash"，蹦出一个类似命令行窗口的东西，就说明Git安装成功！

![install-git-on-windows](/files/attachments/001384907073134ef6feff559cf4ce3a2c5c588d2831c0a000/0)

安装完成后，还需要最后一步设置，在命令行输入：

    $ git config --global user.name "Your Name"
    $ git config --global user.email "email@example.com"
    

因为Git是分布式版本控制系统，所以，每个机器都必须自报家门：你的名字和Email地址。你也许会担心，如果有人故意冒充别人怎么办？这个不必担心，首先我们相信大家都是善良无知的群众，其次，真的有冒充的也是有办法可查的。

注意`git config`命令的`--global`参数，用了这个参数，表示你这台机器上所有的Git仓库都会使用这个配置，当然也可以对某个仓库指定不同的用户名和Email地址。

[0]: http://brew.sh/
[1]: http://msysgit.github.io/
[2]: /webpage/donate
[3]: /wiki/0013739516305929606dd18361248578c67b8067c8c017b000/001374027586935cf69c53637d8458c9aec27dd546a6cd6000
[4]: /wiki/0013739516305929606dd18361248578c67b8067c8c017b000/0013743256916071d599b3aed534aaab22a0db6c4e07fd0000
[5]: /user/001436502703256e3fbc8c545154f70a417b44a04e4b159000
[6]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/0014365027394614bd9601f34dc4791a70b7663f74d2a92000
[7]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/0014365027394614bd9601f34dc4791a70b7663f74d2a92000#reply
[8]: /user/001435922062294aa7699afb6d8443396852ab4c5a454f8000
[9]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/0014359220846696bfb35d284584f75b71b1bbd3e9a1845000
[10]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/0014359220846696bfb35d284584f75b71b1bbd3e9a1845000#reply
[11]: /user/001430311668184859064a43e524241b4ecb849789ee108000
[12]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/001430314672658b25f4cb499e54da7bc71d2b5a0e75251000
[13]: #0
[14]: /user/001383729881018b677b2776c24451e9b5f30a03ea5d73c000
[15]: /user/00143090287282503d586375b0f4c6fbcf48727850f418a000
[16]: /user/001434743079341e9d85b5bc5924d1fa97d168b9cb82fd6000
[17]: /user/001435198003308968f41d20e934cc6bd813b0f79d99859000
[18]: /user/0014092119094017baa7b9627d84b1f89204c617b2e8320000
[19]: /user/0014357273241975ced444d51aa4c409ef1975e612536ca000
[20]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/001430314672658b25f4cb499e54da7bc71d2b5a0e75251000#reply
[21]: /user/001420769474662ab9ccedfd79d4fcb8c57a3fd9a74e30e000
[22]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/0014340887806989c3d7d077d8d41b0867bc74746259094000
[23]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/0014340887806989c3d7d077d8d41b0867bc74746259094000#reply
[24]: /user/0014321111692287eb3068d7def412185ef9364a59425ea000
[25]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/001432111508831e2bda6ed2a554e3597f9c1a0b964f97e000
[26]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/001432111508831e2bda6ed2a554e3597f9c1a0b964f97e000#reply
[27]: /user/001431826109600ea2ba1792c1542c292877b3113e1ed12000
[28]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/00143182623046999fdab89b33c46b0b924e85adf270efb000
[29]: /user/00143183256567476620e168d394150a022273ad73942f0000
[30]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/00143182623046999fdab89b33c46b0b924e85adf270efb000#reply
[31]: /user/00142747610890733606f8fe46b489484502a0d1ee1728f000
[32]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/001427476219560f00b363b9f434315a06c6cffad7eb14c000
[33]: /user/00140016043974564e62264e3764c82986d7d5f304c311b000
[34]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/001427476219560f00b363b9f434315a06c6cffad7eb14c000#reply
[35]: /user/001428908348695d4d8df3fff7a48f99b62b0a957617a0f000
[36]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/001428908388612621f48a06f564b12b639e1e1089e83f3000
[37]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/001428908388612621f48a06f564b12b639e1e1089e83f3000#reply
[38]: /user/00142776859708414c87e75b67f4e1eb10698706fa844a2000
[39]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/00142776863936518451cd6e2764bf582b472cdc393870a000
[40]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/00142776863936518451cd6e2764bf582b472cdc393870a000#reply
[41]: /user/0014224053125479e800cf056524ef4ad0619554712da54000
[42]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/001422405482068173e49701d114dafa602627891c7f9a3000
[43]: /discuss/001409195939432748a2c9fae3846bc98b3c2a547fa321b000/001422405482068173e49701d114dafa602627891c7f9a3000#reply
[44]: https://itunes.apple.com/cn/app/git-jiao-cheng/id876420437