[Youku视频链接](http://v.youku.com/v_show/id_XMTQyNDE3ODA4MA==.html?from=y1.7-1.2)

感谢球子给我们做了一个Ruby on Rails的介绍。接下来的部分，我们会讲解一下网站的前端，也就是用户所能看到的部分。这一个部分涉及的语言语法相对比较多，但是我会给大家一些链接，希望大家在week 0空余时间可以稍微阅读，当然更重要的是希望大家在写网站的时候充分利用这些资源，做到可以当场学习当场融会贯通。

我觉得能够快速阅读技术教程并且能够快速从中学习是程序猿们必备的本领。现在回想在Amazon两年半，从第一天开始我就要系统学习JavaScript, HTML和CSS，与此同时我要高质量完成老板给我布置的任务。之前没有系统学过，零零散散学了一些。头两个星期都是在问同事和泡google度过的。六个月之后，新的project下来要我写iOS。。也是用了大概三天时间把语法学会，然后上路的（大家不要因为看到我是半路出家，然后对Amazon的网站和APP软件质量失去信心哈哈）。甚至到现在每天上班，我的浏览器里面有一大半都是网上搜索当前遇到的编程问题。学会灵活利用网上资源就等于成功了一半。

关于网站前端部分的视频教程，都是我当场查找网上资料当场套用到我们的影评网站里面的。这个文档是配合当时我的操作进行一个稍深入的解释。所以看视频最好还是配合一下这份文档一起看一起读，这样可能会更make sense。。如果有什么不明白的话，可以记下来等到第一天的时候问导师。

Anyway, 让我们开始网站前端的基础吧！

（分割线）
***

## 先看下球子写的View

我们首先来看看[球子给我们写的初始View(在app/views/posts/index.html.erb)](https://github.com/Code-Girls/2015Winter/blob/v0.1/app/views/posts/index.html.erb)。这个是posts controller对应的view，当我们进入到这个rails网站的时候，rails就会运行posts controller，并且把这个view呈现给用户。这个view是以HTML为基础并且加上部分Ruby on Rails的注释来组成的模板文件。我们下面来看看哪些部分是HTML哪些部分是Rails。

首先看文件的头几行：

```html
<div class="header">
  <div class="container">
    <h1>Film Blog</h1>
  </div>
</div>
```

这一个部分是纯粹的HTML。我写了一篇[博客文章，用更直观的例子来介绍HTML](http://www.divby0.io/development/2015/12/21/frontend-basics.html)，大家可以先去读一读（本来想放在这的，谁知那些直观的预览插件在这个wiki里面显示不了），然后再回来继续我们下面的内容。

至于剩下的部分，则是夹杂了Rails的标记和HTML标记：

```ruby
<div class="main">
  <div class="container">

  <%= form_for(@new_post) do |f| %>
    <div class="field">
      <%= f.label :movie_id %><br>
      <%= f.text_area :filmid %>
    </div>
    <div class="field">
      <%= f.label :new_post_title %><br>
      <%= f.text_area :title %>
    </div>
    <div class="field">
      <%= f.label :new_post_comment %><br>
      <%= f.text_area :comment %>
    </div>
    <div class="field">
      <%= f.label :new_post_rating %><br>
      <%= f.text_area :rating %>
    </div>
    <div class="actions">
      <%= f.submit "Create" %>
    </div>
  <% end %>

<ul class="comments">
  <% @all_post.each do |p| %>
  <ul><h2><%= p.title %></h2></ul>
  <ul><%= p.comment %></ul>
  <ul><%= p.rating %></ul>
  <% end %>
</ul>

  </div>
</div>
```

其中这里被`<%`和`%>`包裹着的，你的确没有看错，是Ruby的语法。这些夹杂在HTML里面的Ruby在写我们这些动态网站中起到了重要的作用。像这一段：

```ruby
  <% @all_post.each do |p| %>
  <ul><h2><%= p.title %></h2></ul>
  <ul><%= p.comment %></ul>
  <ul><%= p.rating %></ul>
  <% end %>
```

这一段代码的第一句`@all_post.each do |p|`是Ruby的循环语句的开始。记得我们之间在controller里面定义了@all_post是我们数据库里面所有影评的记录。这段代码就会把所有影评都过一遍，并且把影评的信息逐条输出，并且把HTML标记根据上面的标记逐行输出。加入我们的数据库当前有两条记录，那么上面的代码便会生成如下的HTML：

```html
  <ul><h2>film blog 2 title</h2></ul>
  <ul>film blog 2 comment</ul>
  <ul>7.5</ul>
  <ul><h2>film blog 1 title</h2></ul>
  <ul>film blog 1 comment</ul>
  <ul>8.5</ul>
```

这些View里面夹杂的Ruby语句在我们写网站的时候起到了举足轻重的作用。没有这些语句，我们的网站也不会根据数据库的数据动态显示内容，和其他普通的网页没有什么区别了。

## 加上Bootstrap

接下来我们可以把这个网站做的漂亮一些。在此之前，我们需要加上一个很好用的由Twitter程序猿开发的前端界面框架，叫做Bootstrap。加这个框架的方法有很多，以下介绍一个最简单的。我们首先[打开app/views/layouts/application.html.erb](https://github.com/Code-Girls/2015Winter/blob/v0.1/app/views/layouts/application.html.erb)，这个是我们整个网站的母模板，母模板定义了网站的头和尾，比如说标题，导航栏，脚注等等，这样的话网站定义的所有controller都共享同一个网站头尾。

我们在`<head>`标记里面的底部加上如下的两行HTML代码：

```html
<link href="//cdn.bootcss.com/bootstrap/3.3.6/css/bootstrap.min.css" rel="stylesheet">
<script src="//cdn.bootcss.com/bootstrap/3.3.6/js/bootstrap.min.js"></script>
```

这两行代码是从外部CDN网站载入Bootstraps的文件。CDN全称Content Delivery Network，是一种为其他网站（可以是同一个机构，或者是不同机构）递送图片或者网页脚本的服务器网络。这里我们用了国内的一个递送各种前端开源代码的CDN来载入Bootstrap。用CDN的好处是设置简单而且减轻自己网站服务器的负担。坏处就是当CDN由于某种原因无法连接的时候，你的网站会受到影响。

## 利用Bootstrap进行排版，润色网站

加上了Bootstrap后，接下来我们会给当前的posts view进行更深一步的润色和美化。首先趁着我们还在application.html.erb的时候把网站显示的标题改一下。找到这一行：

```html
<title>Filmblog</title>
```

大家可以发挥想象力修改自己喜欢的网站标题~

修改完之后，我们打开app/views/posts/index.html.erb，把文件从[这样](https://github.com/Code-Girls/2015Winter/blob/v0.1/app/views/posts/index.html.erb)修改成[这样](https://github.com/Code-Girls/2015Winter/blob/v0.2/app/views/posts/index.html.erb)。下面我来慢慢解释我们到底做了什么。

首先我们看到原来网站是由两个大div组成的，然后现在都归到了一个大div里面去了。而且有部分的class名字被修改了。我们先看这第一个大div和他的class到底是什么东东。

```html
<div class="container-fluid">
    <!-- 各种HTML... -->
</div>
```

container-fluid是Bootstrap的[栅格系统(Grid System)](http://v3.bootcss.com/css/#grid)的起始容器(container)。在这个容器里面，我们需要对每一行`row`进行定义，也就是把每一行用`<div class="row"></div>`包着。在每行`row`里面我们一共有12列`col`可以分配，根据我们每行需要的列数，和每列的宽度，我们可以用不同的标签进行定义。在我们的例子里面，我把网页标题单独分到一行，并且用`<div class="col-md-12"></div>`包着，让标题占用正行。剩下的我把写影评的部分放到一列，把显示影评的部分放到了另外一列。因为我需要两列相等宽度的，所以两列我都用`<div class="col-md-6"></div>`来包裹。下面我给出一个图，大家可以看一下这个`col-md-x` class的用法和表示的宽度。（注：这12列的设计的确是很高明，因为12能够被1，2，3，4，6整除，根据选的数字，12列可以给你很多很多不一样的排版）

![Bootstrap Grid System](http://bootstrapbay.com/blog/wp-content/uploads/2014/09/bootstrap-grid-system.jpg)

现在我们来看写中间写影评的这个部分，比较一下修改前后的变化。

```ruby
# 修改前：

<%= form_for(@new_post) do |f| %>
  <div class="field">
    <%= f.label :movie_id %><br>
    <%= f.text_area :filmid %>
  </div>
  <div class="field">
    <%= f.label :new_post_title %><br>
    <%= f.text_area :title %>
  </div>
  <div class="field">
    <%= f.label :new_post_comment %><br>
    <%= f.text_area :comment %>
  </div>
  <div class="field">
    <%= f.label :new_post_rating %><br>
    <%= f.text_area :rating %>
  </div>
  <div class="actions">
    <%= f.submit "Create" %>
  </div>
<% end %>

# 修改后：

<%= form_for(@new_post) do |f| %>
  <div class="input-group">
    <%= f.label "电影名" %><br>
    <%= f.text_field :filmid, class: "form-control" %>
  </div>
  <div class="input-group">
    <%= f.label "影评标题" %><br>
    <%= f.text_field :title, class: "form-control" %>
  </div>
  <div class="input-group">
    <%= f.label "电影评分" %><br>
    <%= f.number_field :rating, class: "form-control", step: "0.5" %>
  </div>
  <div class="input-group">
    <%= f.label "影评正文" %><br>
    <%= f.text_area :comment, class: "form-control" %>
  </div>
  <div class="input-group submit-button">
    <%= f.submit "提交影评", class: "form-control" %>
  </div>
<% end %>
```

首先第一个是把那些`<div>`里面的class从`field`改成了`input-group`。这个`input-group`标志是[Bootstrap自带的](http://v3.bootcss.com/components/#input-groups)为这些文字框排版用的标志。

之后我把`f.label`里面的英文标签换成了中文，这里涉及了一些Ruby相关的语法，我在这边就暂时不详细介绍了，我们的导师会统一给大家解释。比较有趣的修改是我把部分`f.text_area`改成了`f.text_field`，把评分的输入框改成了`f.number_field`，还有加了`class: "form-control"`。这虽然也是Rails的语法，大家在这里只需要知道这几句是最后会被Rails转换成对应的HTML，我在这里的HTML加了个`form-control` class，一个Bootstrap帮助排版文字框的标志。

至于看影评的部分，我们也来看一下：

```ruby
# 修改前：

<ul class="comments">
  <% @all_post.each do |p| %>
  <ul><h2><%= p.title %></h2></ul>
  <ul><%= p.comment %></ul>
  <ul><%= p.rating %></ul>
  <% end %>
</ul>

# 修改后：

<ul class="comments">
  <% @all_post.each do |p| %>
    <li class="comment">
      <h2><%= p.title %></h2>
      <p><%= p.comment %></p>
      <p><%= p.rating %></p>
    </li>
  <% end %>
</ul>
```

这里修改的地方不多，只把一部分HTML的标记改成了更加贴切的标记。这里我用到了[Semantic HTML](http://crazyalu-blog.logdown.com/posts/206545-about-semantic-html)的知识。基本上出现这个概念的原因是，所有文字都可以用`<div>`来包裹然后进行修饰排版，但是各位程序猿读代码的时候会比较吃力，因为他们仅凭代码是不知道这些标签具体修饰的是页面里具体什么部分。这部分的知识我会在我博客里的[HTML基础](http://www.divby0.io/development/2015/12/21/html-basics.html)会稍作详细说明。

经过这些修改之后，我们的网站真的被整齐地分成了两列，然后文字框也相对美化了：

[[images/after_bootstrap.png]]

## 手动用CSS微调

大家注意到楼上的截图了吗？感觉这个按钮怎么离大文字框这么近？！而且右边影评的标题出了一个小点到底是什么回事？

这个时候，我们就可以用CSS来对这些小的细节进行微调。

要使用CSS也非常简单，我们首先在目录里找到对应这个posts view的stylesheet，应该[藏在app/assets/stylesheets/posts.scss](https://github.com/Code-Girls/2015Winter/blob/v0.2/app/assets/stylesheets/posts.scss)

我们在这个文件里面添加了一下代码：

```css
.submit-button {
  margin-top: 10px;
}

.comments {
  list-style-type: none;
}
```

这里我们先回去刚才修改的HTML那里看一下。注意在那个提交影评那个地方：

```ruby
<div class="input-group submit-button">
  <%= f.submit "提交影评", class: "form-control" %>
</div>
```

我们给这个包着的`<div>`加了个新的自定义class叫做`submit-button`，然后在CSS里面对应地，也有：

```css
/* 各位不要忘了这里前面第一个小点哦！没有这个小点这个CSS不会产生任何作用唷 */
.submit-button {
  margin-top: 10px;
}
```

这里我们通过CSS给`submit-button`这个`<div>`加上了10个像素的上边距（margin）。浏览器在收到这个HTML和CSS之后会对这个页面进行分析，把这个10个像素的上边距分配给了所有带有`class="submit-button"`的HTML元素。这一段我也打算会在我的博客里面加上一些注释，并且配上自学材料，有时间的同学可以先看，到时候我们的导师会进一步给你们进行解释。

相同的道理，我们把`.comments`进行了修饰，通过把`list-style-type`设成`none`来把那个可恶的小点去掉。

现在我们再刷新一下网站，发现刚才看到的小毛病都消失啦！嘿嘿！

[[images/after_css.png]]