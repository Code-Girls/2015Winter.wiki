一.  每建一个Model，就需要有一个Controller，就需要在config/routes.rb里面写一行

    resources :<Model name>

**注意：不要忘了冒号**

最后还需要在app/views/下面建立页面

---------------------------------

二. 显示某个Model的所有数据，这里以Post为例：在app/controllers/posts_controller.rb文件里面


    def index
       @all_posts = Post.order(created_at: :desc).all
    end

**注意：@all_posts是复数，Post第一个字母大写并且是单数**

在app/views/posts/index.html.erb文件里面

     <ul class="comments">
        <% @all_posts.each do |p| %>
          <li class="comment">
            <h2><%= p.title %></h2>
            <p><%= p.comment %></p>
            <p><%= p.rating %></p>
          </li>
        <% end %>
      </ul>

**注意一再检查：这里罗列的title, comment, 和rating，都能够在db/migrate/的posts相应的文件里找到，如果没有定义某一个项目就会出错**

-----------------------------------

三. 为某个Model新建一条数据，这里以Post为例：在app/controllers/posts_controller.rb文件里面

	def index
		@new_post = Post.new
		
	end

	def create
		@new_post = Post.new(post_params)
		if @new_post.save
			redirect_to(posts_path)
		else
			render(posts_path)
		end
	end

	private
	def post_params
		params.require(:post).permit(:filmid, :title, :comment, :rating)
	end

**注意：这里posts_path是回到app/views/posts/index.html.erb写的页面**

**end和def需要纵向对齐，if、else和end需要纵向对齐 (这种错误一般会导致 expected keyword end之类的错误字样）**

在app/views/posts/index.html.erb

    <%= form_for(@new_post, :html => {:class => 'write-form'}) do |f| %>
        <div class="input-group">
          <span class="input-group-addon">影评标题</span>
          <%= f.text_field :title, class: "form-control" %>
        </div>
        <br />
        <div class="input-group">
          <span class="input-group-addon">电影评分</span>
          <%= f.number_field :rating, class: "form-control", step: "0.5" %>
        </div>
        <br />
        <div class="input-group write-content">
          <%= f.label "影评正文" %><br>
          <%= f.text_area :comment, class: "form-control" %>
        </div>
        <br />
        <div class="input-group">
      	   <%= f.submit "提交影评", class: "form-control" %>
        </div>
      <% end %>

**请一再检查，你的Post model具有title、comment、rating**

-----------------------------------

四. 显示具体某一个数据，首先在app/controllers/posts_controller.rb文件里面：

  def show
    @post = Post.find(params[:id])
  end

**这里@paper是单数，通过:id在Paper里面寻找具体的一个paper，第二行的@post.users是复数**

app/views/posts/index.html.erb文件里面：

     <ul class="comments">
        <% @all_posts.each do |p| %>
          <li class="comment">
            <h2><%= p.title %></h2>
            <p><%= p.comment %></p>
            <p><%= p.rating %></p>
            <p class="link"><%= link_to "详情", post_path(p) %></p> <!-- 注意看这里！！！！！！！！ -->
          </li>
        <% end %>
      </ul>

**新加入的一行会链接去一个新的页面用于显示某一个具体的post，一开始的<p class="link">和最后的</p>都是HTML语言的标签，中间<%= %>包围的是ruby on rails，post_path(p)的p是上面几行p.comment, p.title的那个p，用来指代某一个具体的post**

在app/views/posts文件夹里面新建一个文件，叫show.html.erb，用来显示某一个具体的post

    <ul class="posts-show">
      <h2><%= @post.title %></h2>
      <p><%= @post.comment %></p>
    </ul>

-------------------------------------------------

五. Many-to-many的Models

    rails generate model papers

    rails generate model authors

    rails generate model parts

这里parts是用来连接papers和authors的一个中间model

然后去app/models文件夹，paper.rb

    class Paper < ActiveRecord::Base
        has_many :parts
        has_many :authors, through: :parts
    end

**注意这里的名词都是复数，第二行是说一个paper会有很多parts，第三行是说一个paper通过有很多parts来拥有很多users**

author.rb

    class Author < ActiveRecord::Base
        has_many :parts
        has_many :papers, through: :parts
    end

**注意这里的名词都是复数，第二行是说一个author会有很多parts，第三行是说一个author通过有很多parts来拥有很多papers**

part.rb

    class Part < ActiveRecord::Base
        belongs_to :paper
        belongs_to :author
    end

###**注意这里的名词都是单数，单数，单数，单数，单数！**

到这里为止我们做的都是关于**Model**的部分，接下来是**Controller**

在Terminal输入

    rails generate controller authors
    rails generate controller papers

在app/controllers/authors_controller.rb文件里面：

    class AuthorsController < ApplicationController
      def index
        @new_author = Author.new
        @all_authors = Author.order(created_at: :desc).all
      end

      def create
        @new_author = Author.new(author_params)
        if @new_author.save
          redirect_to(authors_path)
        else
          render(authors_path)
        end
      end

      private
      def author_params
        params.require(:author).permit(:name)
      end
    end

**这其实和原本的没有什么不同**

###不同的地方体现在新建一篇paper的时候，因为需要记录这一篇paper都有哪些作者

在app/controllers/papers_controller.rb

    class PapersController < ApplicationController
      def index
        @new_paper = Paper.new
        @all_papers = Paper.order(created_at: :desc).all
      end

      def create
        @new_paper = Paper.new(paper_params)
        if @new_paper.save
          redirect_to(root_path)
        else
          render(root_path)
        end
      end

      def show
        @paper = Paper.find(params[:id])
        @parts = @paper.authors
      end

      private
        def paper_params
        params.require(:paper).permit(:title, :article, { :author_ids => [] })
      end
    end

**注意private 那一段里面的变化，我们加入了{ :author_ids => [] }，这样我们就可以收集author的id**

这里做完了controller部分，注意我们不需要为parts做controller，**因为parts是中间model，只是作为桥梁作用**

接下来是views

在app/views/papers.html.erb文件里面：

      <%= form_for(@new_paper, :html => {:class => 'write-form'}) do |f| %>
        <br />
        <div class="input-group">
          <span class="input-group-addon">文章标题</span>
          <%= f.text_field :title, class: "form-control" %>
        </div>
        <br />

        <%= f.collection_check_boxes :author_ids, Author.all, :id, :name %>

        <br />
        <br />
        <div class="input-group">
          <span class="input-group-addon">文章正文</span>
          <%= f.text_area :article, class: "form-control" %>
        </div>
        <br />

        <div class="input-group ">
      	  <%= f.submit "提交文章", class: "form-control" %>
        </div>
      <%end%>

**<%= f.collection_check_boxes :author_ids, Author.all, :id, :name %> 这句话的意思是取Author里面的all数据的:id和:name，为每一个name建立一个checkbox，可以多选，在用户选择之后，被选择的authors的id会被记录在author_ids。聪明的rails知道我们希望新建一篇paper，并且新建一个parts连接这篇paper和相关的authors**

-------------------------------------

六. 如何在db/seeds.rb里面预先输入数据

打开db/seeds.rb文件，有三种办法可以新建一个数据

1）

    a1 = Author.create(name: '球子')

    a2 = Author.create(name: '球球子')

    a3 = Author.create(name: '球球球子')

    p4 = Paper.create(title: 'Hello', 'article: 'World!')


**注意：Author是大写首字母，单数，用的是（），name是migrate里面写的一个项，后面跟一个冒号，然后用单引号把具体的值括起来**

###注意是圆括号（）

2）
    papers =
      [
        {id:1, title: 'abc', article: 'Hello World!', webpage: 'http://www.baidu.com'},
        {id:2, title: 'abc2', article: 'Hello World, again!', webpage: 'http://www.abc2.com'}
      ]

**这样可以一次性生成很多数据**

###容易错的地方：

###最外面是一层[]

###每一条数据由一对{}包围

###除了最后一条数据之外，所有的数据都要加一个逗号在}之后

###每一条数据里面的每一项之间需要用逗号分隔


3）这种方法只适用于parts这种桥梁model

    p1.authors << [a1, a2, a3]

**这句话的意思就是p1这篇文章有三位作者，分别是名字为球子，球球子，球球球子的三位authors**


###更新migrate文件或者seed文件之后执行

    rake db:drop db:migrate db:seed

意思就是先抹掉所有已有数据，然后把数据库按照我们的设计进行设定，然后把我们写的数据导入数据库

---------------------------------------------

七。如何搜索某一条具有特定值的数据

在posts_controller.rb文件里面

    Post.where(checked: true)

--------------------------------------------

八。如果更新了**db/migrate文件夹**下面的文件，需要运行

    rake db:migrate:redo

如果更新了**seed**文件，需要运行

     rake db:drop db:migrate db:redo


----------------------------------------------

九。如何更新数据

假设我们更新paper的title，在papers_controller.rb文件里面：

    def edit
      @paper = Paper.find(params[:id])
    end
  
    def update
      @paper = Paper.find(params[:id])
      @paper.update_attributes(paper_params)
      redirect_to(papers_path)
    end

在views/papers/index.html.erb文件里面

        <% @all_papers.each do |p| %>
          <li class="paper">
            <h2><%= p.title %></h2>
            <% p.authors.each do |p| %>
              <p><%= p.name %></p>
            <% end %>
            <p><%= p.article %></p>
            <p class="link"><%= link_to "详情", paper_path(p) %></p>
            <p class="link"><%= link_to "update", edit_paper_path(p) %></p> <!--注意这一句~~~~！！ -->
          </li>
        <% end %>

在app/views/papers文件夹里面新建一个文件名字叫edit.html.erb

    <%= form_for @paper, :url => {:action => 'update'} do |p| %>
     <%= p.text_field :title %>
     <%= p.submit 'Update' %>
    <% end %>

十。如何删除一条数据

在app/controllers/papers_controller.rb文件里面

    def delete
      @paper = Paper.find(params[:id]).destroy
      redirect_to(papers_path)
    end

在config/routes.rb文件里面

    get 'papers/delete/:id' => 'papers#delete'
 
在app/views/index.html.erb文件里面

    <p class="link"><%= link_to "delete", {:action => 'delete', :id => p.id}%></p>

---------------------------------------------

一百。如果最后有时间，可以加导航栏

在app/views/layouts/application.html.erb文件里面：

首先找到`<body>`这行字，然后在这行字的下一面一行插入如下代码

    <nav class="navbar navbar-default">
    <div class="container-fluid">
      <!-- Brand and toggle get grouped for better mobile display -->
      <div class="navbar-header">
        <!-- hamburger menu button -->
        <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#bs-example-navbar-collapse-1" aria-expanded="false">
          <span class="sr-only">Toggle navigation</span>
          <span class="icon-bar"></span>
          <span class="icon-bar"></span>
          <span class="icon-bar"></span>
        </button>
        <!-- END hamburger menu button -->
        <span class="navbar-brand">我的影评</span>
      </div>

      <!-- Collect the nav links, forms, and other content for toggling -->
      <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
        <ul class="nav navbar-nav">
          <li class="active comments-nav-button"><a>看影评</a></li>
          <li class="write-nav-button"><a>写影评</a></li>
          <li class="search-nav-button"><a>搜电影</a></li>
        </ul>
      </div><!-- /.navbar-collapse -->
    </div><!-- /.container-fluid -->
    </nav>

然后在app/assets/javascripts/posts.js（这里posts的文件名是controller的名字）文件里面写：

    $(".write-nav-button").click(function(event) {
      $(".write-container").show();
      $(".comments-container").hide();
      $(".search-container").hide();
      $(".write-nav-button").addClass("active");
      $(".comments-nav-button").removeClass("active");
      $(".search-nav-button").removeClass("active");
    });

    $(".comments-nav-button").click(function(event) {
      $(".write-container").hide();
      $(".comments-container").show();
      $(".search-container").hide();
      $(".write-nav-button").removeClass("active");
      $(".comments-nav-button").addClass("active");
      $(".search-nav-button").removeClass("active");
    });

    $(".search-nav-button").click(function(event) {
      $(".write-container").hide();
      $(".comments-container").hide();
      $(".search-container").show();
      $(".write-nav-button").removeClass("active");
      $(".comments-nav-button").removeClass("active");
      $(".search-nav-button").addClass("active");
    });

    // 里面的函数会在页面载入结束之后运行，这样包着的话就不用考虑顺序
    $(document).ready(function() {
      // 打开页面之后直接点一下这个按钮，把初始状态补上
      $(".comments-nav-button").click();
    });