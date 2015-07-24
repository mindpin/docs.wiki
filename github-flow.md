github flow - 多人协作的代码合并管理策略
--------
本策略参考池田尚史，藤仓和明，井上史彰所著《高效团队开发工具与方法》一书中的建议。以下简称《高》。


之前我们在 eshare 中尝试了 git-flow 工作策略，然而实践中发现，git-flow 操作较为繁琐。  
它更适合发布间隔较长的项目，而不适合快速迭代和演化的项目。对人的要求也较高。  
这一点上我们的认知和《高》一书的作者是一致的。  

git-flow 的一些参考：  
- http://nvie.com/posts/a-successful-git-branching-model/   
- http://blog.jobbole.com/76867/  

------------

github-flow 是 github 团队建议的一种策略

- 介绍网页网址是：  
  https://guides.github.com/introduction/flow/index.html  

- **中文翻译：**  
  **http://ben7th.github.io/github-flow-guide-cn/**

- 另一篇介绍文章：  
  http://scottchacon.com/2011/08/31/github-flow.html  

--------------

**关于单版本库策略还是多版本库策略**

github 团队自己用的应该是单版本库策略，也就是所有人都不轻易去动 master 分支，要做任何修改就开新分支，然后在同一版本库的不同分支之间发 pull request 到 master 分支。

而《高》一书里日本人的建议是设置一个中央版本库，其他人要修改时 fork 这个版本库然后修改，在不同的版本库之间发 pull request 到中央版本库的 master 分支。

经过讨论后我们倾向于采用多版本库策略，这样比较容易控制权限。使得中央版本库的 master 分支不会轻易被改动。

-------------

**操作步骤概述**

- 必须使用 github
- 有一个中央版本库，每个参与开发的成员在各自的账号下 fork 自己的版本库。在自己的版本库里做开发。
- 所有发布和部署操作都在中央版本库的 master 分支进行。
- 各个开发人员在自己的版本库里怎么操作不做限制。
- 开发过程中或开发结束后，向中央版本库发 pull request.
- 代码评审后合并这些修改到中央版本库的 master 分支。
- 在中央版本库的 master 分支进行持续集成。
- 要发布时，在中央版本库另创建发布分支，进行预部署，人工测试等工作。
- 在这个过程中，其他开发人员依然可以向中央 master 发 pull request.
- 发布结束后，把发布分支合并回 master. 打 TAG. 然后删除发布分支。

-----------

**操作举例**