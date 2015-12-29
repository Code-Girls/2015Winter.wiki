一。请检查网站标题。

如何修改？

在app/views/application.html.erb文件里面，找到`<title>一些东西</title>`这行，把“一些东西”修改成你想要的标题。

二。增加bootstrap功能。

如何增加？

打开[这个页面](http://getbootstrap.com/css/)

找到你想要的效果，复制`class="一些东西"`到app/views/下面的html文件里面的标签里面。什么是标签？比如<p></p>就是标签

举例说明：

我有一段文字

    <p>你好呀</p>

我希望让它靠浏览器右边显示，我在[这个页面](http://getbootstrap.com/css/)找到这段东西


![](https://github.com/sophieball/myfilmblog/blob/master/bootstrap.png)

看到有一行写着`<p class="text-right">Right aligned text.</p>`，我就照着抄，把我的代码改成

     <p class="text-right">你好呀</p>

再比如，我想把按钮颜色换一下

找到这一段

![](https://github.com/sophieball/myfilmblog/blob/master/bootstrap2.png)

我想要蓝色的按钮，也就是第四个，所以我去看第四行的代码

      <button type="button" class="btn btn-info">Info</button>

所以我的按钮也需要有class="btn btn-info"，但是我们的按钮是用`<%= %>`写的，如何加呢？

比如提交表格的按钮代码如下：

     <%= f.submit "提交文章", class: "form-control" %>

秋秋学长说过，class的名字可以有很多个，用空格隔开，所以我们只需要把`class="btn btn-info"`中的`btn btn-info`复制过来就好了

     <%= f.submit "提交文章", class: "form-control btn btn-warning" %>


再比如，你的图片形状想改变，找到这一段

![](https://github.com/sophieball/myfilmblog/blob/master/bootstrap9.png)

看到有这么一行代码

      <img src="..." alt="..." class="img-circle">

所以我只需要`class="img-circle"`


比如我想要我的表格每一列在我的鼠标移过去的时候变色，找到这一段

![](https://github.com/sophieball/myfilmblog/blob/master/bootstrap7.png)

所以我只需要`class="table table-hover"`就好了，那么就在`<table>`里面把class写进去就好了


比如我想把输入信息的表格摆成一行，找到这一段

![](https://github.com/sophieball/myfilmblog/blob/master/bootstrap6.png)

那么我就只需要把

      <%= form_for(@new_paper, :html => {:class => 'write-form'}) do |f| %>

的`:class => 'write-form'`变成`:class => 'write-form form-inline'`

如果我想在下拉菜单或者输入框里面放一些默认显示的文字，找到这一段

![](https://github.com/sophieball/myfilmblog/blob/master/bootstrap5.png)


所以我们只需要在app/views/的html文件里面找到

     <%= f.text_field :title, class: "form-control">

改成


      <%= f.text_field :title, class: "form-control", placeholder:"默认显示文字" %>


加入你添加了导航栏，但是希望自己的导航栏和别人的**不一样**，比如你的导航栏永远在页面顶端，无论你如何往下翻页面，那么找到这么一行：

![](https://github.com/sophieball/myfilmblog/blob/master/bootstrap4.png)

所以我们去到app/views/application.html.erb，找到


      <nav class="navbar navbar-default">


按照网页上的，修改成：

      <nav class="navbar navbar-default navbar-fixed-top">

同时网页还说，需要在app/assets/stylesheets/application.css里面做修改，写如下内容：


       body { padding-top: 70px; }


再比如，我想要这样的效果，显示我有多少东西

![](https://github.com/sophieball/myfilmblog/blob/master/bootstrap3.png)

只要写一行这样的代码就好了

      <span class="badge">4</span>

中间的那个4可以用rails的代码代替，比如我希望获取我数据库有多少个post，首先在posts_controller.rb文件的相关动作加上

       @total = Post.count

然后在相关动作的view（比如index的动作对应的就是index.html.erb）加上

      <span class="badge"><%= @total %></span>
