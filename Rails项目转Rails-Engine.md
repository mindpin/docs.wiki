## Rails Engine简介
Rails Engine其实说白了就是一个Gem。Rails可以通过引用这个Gem，将其实现的功能，轻松的加入到Rails现有工程内。

## 如何将Rails项目转为Rails Engine？
### 1. 创建一个Gem
```ruby
bundle gem Gem名称
```
Gem名称尽可能为一个简短、未被使用过的单词，且最好能形象表达功能。


### 2. 给Gem加入Rails Engine功能
gemspec文件添加依赖
```ruby
# file gem名称.gemspec
# Gem::Specification.new do |spec| 内添加
  spec.add_development_dependency 'actionpack', '~> 4.2.0'
  spec.add_development_dependency 'activesupport', '~> 4.2.0'
  
  spec.add_development_dependency 'jquery-rails', '>= 3.1.0'
  spec.add_development_dependency 'uglifier'

```

创建rails Engine文件
```ruby
# file lib/gem名称/rails.rb
module GemNamespacing
  class Engine < ::Rails::Engine
    isolate_namespace MindpinBuckets
  end
end
 
```

引用rails Engine
```ruby
# file lib/gem名称.rb
# 在最后添加

require 'gem名称/rails'
```

### 3. 将功能转入Gem
现在可以按Rails项目的结构，将各东西转入到Gem内（app/*, config/*），但是要注意的是，**所有东西都必须加上命名空间**，主要为目录、类、路由等。

例如(https://github.com/mindpin/mindpin_buckets)
```ruby
# file app/controllers/mindpin_buckets/buckets_controller.rb
class MindpinBuckets::BucketsController < ::ApplicationController
  skip_before_filter :verify_authenticity_token
  before_filter :authenticate_user!

  def index
    begin 
      buckets = collection
      if params[:resource_ids].blank?
        render json: {
          action: "get_buckets",
          result: buckets.map{ |bucket|
            {
              id: bucket.id.to_s,
              name: bucket.name,
              desc: bucket.desc
            }
          }
        }
      else
        resource_ids =  params[:resource_ids]
        result = {
          action: "get_resources_buckets",
          result: resource_ids.map do |resource_id|
            {
              id: resource_id, 
              buckets:
              buckets.map do |bucket|
                {
                  id: bucket.id.to_s,
                  name: bucket.name,
                  desc: bucket.desc,
                  added: get_resource(resource_id) ? bucket.include_resource?(get_resource(resource_id)) : false
                }
              end
            }
          end
        }

        render json: result
      end
    rescue
      render json: {error: "unknowns"}, status: 500
    end
  end

  def create
    begin 
      name = params[:name]
      desc = params[:desc]
      @bucket = bucket_start.create name: name, desc: desc
      render json: {
        action: "create_bucket",
        result: {
          id: @bucket.id.to_s,
          name: @bucket.name,
          desc: @bucket.desc
        }
      }
    rescue
      render json: {error: "unknowns"}, status: 500
    end
  end

  protected
  def get_bucket_type
    params[:bucket_type]
  end

  def bucket_start
    current_user.send(get_bucket_type.downcase.pluralize)
  end

  def collection
    bucket_start.all
  end

  def get_resource(resource_id)
    return nil if params[:resource_type].blank?
    params[:resource_type].humanize.constantize.find resource_id
  end
end

```
此controller添加了gem命名空间，所以路径也有所变化（从app/controllers/buckets_controller.rb变为app/controllers/mindpin_buckets/buckets_controller.rb）  

像**models/**,**views/**,**mailer/**等统统需要加上命名空间对应的路径。

```ruby
# file config/routes.rb
MindpinBuckets::Engine.routes.draw do
  get '/buckets' => 'buckets#index', as: :buckets
  post '/buckets' => 'buckets#create'
  get '/bucketings' => 'bucketings#index', as: :bucketings
  post '/bucketings' => 'bucketings#create'
  delete '/bucketings' => 'bucketings#destroy'
end
```
路由的路径没变，但是也加上了命名空间。

### 4. 集成进Rails项目当中
转为Gem的过程，都避免不了实际测试（特别是涉及前途交互的组件），我们需要自己新建一个Rails Demo项目做测试。  
新建项目的知识就不重复了，可以直接新建（新手推荐）。也可以使用DD定制的[rails-composer](https://github.com/destinyd/rails-composer)，快速创建Mindpin常用环境的Rails项目。

作为gem，第一步，肯定是要将其写入Gemfile。（具体项目，参考：https://github.com/mindpin/mindpin_buckets_demo ）
```ruby
# file Gemfile
gem 'mindpin_buckets', github: 'destinyd/mindpin_buckets'
```

下面是路由引用设置，也就是加入一行代码，还可以根据需对路径什么的做设置。  
```ruby
# file config/routes.rb
# Rails.application.routes.draw do
  mount MindpinBuckets::Engine => '/', :as => 'aaa'
# end
```

引用Rails Engine里的Assets,以下为js处理方法。  
```js
//= require mindpin_buckets
```

css也类似，就不举例了。

### 5. 持续开发调试方法
协作开发的情况下，可能会引用多个不同人写的gem，则需要将各个gem，作为git submodule,放入vendor/  
居然可参考(https://github.com/mindpin/knowledge-camp/tree/develop/vendor)
```ruby
# file Gemfile
# 图片加载的一个小工具
gem 'simple-images',
    :github => "mindpin/simple-images",
    :ref => 'fc06f2b'
    # :path => '/web/songliang/simple-images'

# 获取视频文件
gem 'video-fetcher',
    :github => 'mindpin/video-fetcher',
    :ref => '33ba889e9f01bf8b83241feccdd953f26fdb1567'
    # :path => '/web/songliang/video-fetcher'
```
测试时，注释掉 github, 使用path形式，即可方便查看gem修改后的结果。




## 常见问题
### 1 
```ruby
# gem file config/routes.rb
Rails.application.routes.draw do
  mount TaskApi::Engine => '/', :as => 'aaa'
end
```
这东西是项目引用时候添加的，而不是在gem里面添加。

### 2
```ruby
# gem file app/models/user.rb
class TaskApi::User
  include Mongoid::Document
  include ActiveModel::SecurePassword
  field :name, type: String
  field :mail, type: String
  validates_presence_of :mail,:name
   field:password_digest, type:String
   has_secure_password
   validates_confirmation_of :password
   has_many :tasks
   # attr_accessor  :password, :password_confirmation 
end
```
这一段存在两个问题：
1. 使用了命名空间，但是路径却不正确，应该为**app/models/task_api/user.rb**
2. gem里面一般不会放用户相关内容，如果一定有需要，一般也是在使用的到的地方**belongs_to :user**这样，然后有主工程去处理，或者通过rake task或者rails generate之类的去操作生成。