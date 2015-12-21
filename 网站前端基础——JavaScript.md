经历了上一回的前端优化，页面已经开始变得有模有样了。但是我觉得我们可以做得更好（唉，谁叫我是处女座。。）！这一回我们会进一步对网站进行美化，力臻完美。

首先我觉得看影评和写影评应该出现在两个不同的分页面上（是的，分成左右两列已经不能满足我）。要达到这个效果，我们要做以下四个步骤。下面等我来一步一步带大家完成这个功能。

## 把页面分成两部分

首先，我们从HTML下手，把app/views/posts/index.html.erb从[这样](https://github.com/Code-Girls/2015Winter/blob/v0.2/app/views/posts/index.html.erb)，改成[这样](https://github.com/Code-Girls/2015Winter/blob/v0.3/app/views/posts/index.html.erb)。注意到我把页面从一个大`container-fluid`改成了两个小container，利用Bootstrap栅格系统让两个部分各只有一行一列，分别放着写影评和看影评的HTML内容。并且把两个大container分别加上了新的class，`write-container`和`comments-container`。

另外我顺便把输入框组进行了进一步的优化，利用了[Bootstrap的`input-group-addon`样式](http://v3.bootcss.com/components/#input-groups-basic)把每个文字框和对应注释合在了一起。

这样我们就在逻辑上把这个页面分成了两个小页面。虽然现在如果你刷新，页面像是回到了当初一样，写的部分在上面，看的部分在下面。不用担心，这只是铺垫，下一步我们会把这两个页面做到真正意义上的分页。

## 加导航条navbar

既然现在有了分页，我们就需要给页面加上一个导航条。因为导航条是公共的，我们要把导航条加到我们的母模班里。编辑器里打开app/views/layouts/application.html.erb，加上一个[Bootstrap自带的基本导航条](http://v3.bootcss.com/components/#navbar)。

因为导航条有个位置是专门把网站的名字放进去的，所以我把posts/index.html.erb里面的`<h1>`部分去掉了，放进了导航条里面。也给每个分页做了个按钮，也对应的给每个按钮加了个class，`write-nav-button`和`comments-nav-button`（我在视频里面简单地解释了一下导航条的HTML每一个部分对应的是哪里，这里只给大家显示最后的final）：

```html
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
      <span class="navbar-brand">快乐写影评</span>
    </div>

    <!-- Collect the nav links, forms, and other content for toggling -->
    <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
      <ul class="nav navbar-nav">
        <li class="active comments-nav-button"><a>看影评</a></li>
        <li class="write-nav-button"><a>写影评</a></li>
      </ul>
    </div><!-- /.navbar-collapse -->
  </div><!-- /.container-fluid -->
</nav>
```

## 用JavaScript处理点击导航条链接的事件

现在咱们万事就绪了，可以开始介绍我们网页三剑客中的最后一位（前两位剑客是HTML和CSS），也是最powerful的一位——JavaScript。JavaScript是专门为网页设计的轻量级脚本语言，浏览器在读取脚本之后会直接在浏览器里运行相关脚本，实现网页里面各种各样动态的功能。这里我们利用了一个JavaScript的框架，叫做jQuery。jQuery的语法和CSS有些相关，所以大家学起来的时候不需要记住特别多JavaScript里面特定的语法，学起来会更加快捷。

jQuery这个框架其实Rails已经自带，所以我们不用像上次载入Bootstrap那样要去找个CDN地址然后载入。我们先去到app/assets/javascripts这个目录下，找到posts.js（如果你是用rails命令新建的话，可能会是.coffee格式，如果你遇到了这个情况，你们可以把那个文件重命名）。在这个文件下面，我们输入如下代码：

```javascript
$(".write-nav-button").click(function(event) {
  $(".write-container").show();
  $(".comments-container").hide();
  $(".write-nav-button").addClass("active");
  $(".comments-nav-button").removeClass("active");
});

$(".comments-nav-button").click(function(event) {
  $(".write-container").hide();
  $(".comments-container").show();
  $(".write-nav-button").removeClass("active");
  $(".comments-nav-button").addClass("active");
});

$(document).ready(function() {
  $(".comments-nav-button").click();
});
```

这里有两个小部分，接下来我会一个一个给大家详细解释。

## jQuery基础

上面的那段代码利用到jQuery对HTML处理的几个主要功能：
* 找出网页里面匹配的标签
* 给网页里面标签的动作定义一个行为
* 给标签加上新的属性（增删class名，或者修改标签属性等等）
* 模拟一个动作

首先是找出网页里面匹配的标签。以下这个jQuery语法

```javascript
$(".write-nav-button")
```

会找出网页里面所有带有`class="write-nav-button"`的HTML标记。

当找到了这些标记之后，我们可以对这些标记的某一个行为进行定义。以下我们想定义当这个`write-nav-button`被鼠标点击之后，需要发生什么事情：

```javascript
$(".write-nav-button").click(function(event) {
  // 这里里面的代码会在write-nav-button被点击后触发。
  // 其中上面的event是一个变量，包含了这个点击事件的信息，
  // 比如说用户用了鼠标哪个键点击，或者是鼠标在这个按钮的准确坐标位置等等。
});
```

当我们的这个“写影评”的按钮被鼠标点击的时候，我们需要：
* 显示`write-container`分页
* 隐藏`comments-container`分页
* 把`write-nav-button`进行高亮（这个高亮是通过CSS来实现的）
* 把`comments-nav-button`取消高亮

当我们知道了需要做什么了之后，写的代码就变得非常直观了：

```javascript
$(".write-nav-button").click(function(event) {
  $(".write-container").show();
  $(".comments-container").hide();
  $(".write-nav-button").addClass("active"); //这里active class是导航条链接的高亮效果
  $(".comments-nav-button").removeClass("active");
});
```

现在我们定义了导航条上的按钮的被点击的行为，现在我们要给这个网页加一个初始状态：

```javascript
// 这里document指代的是整个网页
// 当整个网页载入完成的时候，document会发出一个ready的事件
// 我们现在要给这个事件定义一个行为
$(document).ready(function() {
  // 当网页载入完成的时候，我们想先看影评
  // 所以我们让jQuery帮忙在网页准备好的时候轻点一下导航条的“看影评”按钮
  // 我在视频教程里面提过，这里做法有很多，这是其中一种。
  // 因为我们定义过按钮点击行为，所以这个是最快的办法，但不是最直观的
  $(".comments-nav-button").click();
});
```

好了，现在我们来看看我们的网站长得怎么样了。刷新之后我们只看到看影评的部分，文字框已被完全隐藏：

[[images/comments_pane.png]]

点击导航条的“写影评”按钮，我们亲切的文字框回来了！但是我们写的影评已经无影踪：

[[images/write_pane.png]]
