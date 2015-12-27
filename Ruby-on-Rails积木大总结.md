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

**注意：这里posts_path是回到app/views/posts/index.html.erb写的页面
       注意end和def需要纵向对齐，if、else和end需要纵向对齐 (这种错误一般会导致 expected keyword end之类的错误字样）**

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

四. 