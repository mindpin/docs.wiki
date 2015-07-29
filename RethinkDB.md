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
# 书销售DEMO

# 模型设计

用户  
```ruby
class User
  include Mongoid::Document
  include Mongoid::Timestamps
  
  field :email, type: String
end
```

用户账户
```ruby
class UserCard
  include NoBrainer::Document
  include NoBrainer::Document::Timestamps
  
  # 用户账户余额
  field :money_count,    :type => Integer
  
  field :user_id, :type => String
end
```

书籍
```ruby
class Book
  include NoBrainer::Document
  include NoBrainer::Document::Timestamps

  field :name,        :type => String
  
  # 库存数量
  field :stock_count, :type => Integer
  
  # 价格
  field :price, :type => Integer
end
```

订单
```ruby
class Order
  include NoBrainer::Document
  include NoBrainer::Document::Timestamps

  # 订单金额
  field :price_sum,    :type => Integer
  
  field :user_id, :type => String
  # 支付成功|支付失败
  field :state,   :type => String
  
  has_many :order_item
end

class OrderItem
  include NoBrainer::Document
  include NoBrainer::Document::Timestamps

  belongs_to :order
  belongs_to :book
  # 购买数量
  field :count, :type => Integer
end
```

# 需要实现的模型方法

```ruby
user = User.first
book1 = Book.all[0]
book2 = Book.all[1]
book3 = Book.all[2]

# 减少 count 数量的库存
book1.sell(count)

# 查询用户账户余额
user.money_count

# 用户支付 money_count 金额
user.pay(money_count)

# 用户创建订单并尝试支付
user.create_order(book_ids)

```

