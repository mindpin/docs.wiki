Q: 如何从 jQuery 对象上取得对应的 dom ？  
A: 使用以下两种写法都可以：

  ```js
  jQuery(selector)[0]
  jQuery(selector).get(0)
  ```