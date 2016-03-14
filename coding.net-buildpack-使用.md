coding.net 对 rails 构建的默认行为  
http://docs.coding.io/languages/ruby/

可以用以下方式，自定义构建  
http://docs.coding.io/references/buildpack/

------------------------

buildpack 脚本应该放在单独的一个 git 版本库里，然后在部署的时候，把这个 git 版本库地址填写在 buildpack 输入框里  
比如 buildpack 版本库是 git://xxx/yyy.git ，这个版本库的文件结构如下
```

yyy
 |-- bin
      |--detect
      |--compile
      |--release
```

有一点需要注意，需要把这三个文件的属性指定为可执行的

参考 http://ju.outofmemory.cn/entry/61588