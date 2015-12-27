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

六.
