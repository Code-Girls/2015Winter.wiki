之前我们已经把这个写影评的网站做得很完整了，我们可以给每个电影写自己的评价并且评分。但是有没有觉得很单调——每个电影的名字都要自己输入，而且网站也不显示电影的信息。作为处女座的我决定给这个网站再加一个功能——可以搜索当前热门电影并且可以看到电影的信息。

## 增加搜索电影页面

首先我们仿照上一个教程的方法，给页面再加一个小分页，其中要包含一个文字框和搜索按钮。

首先我们打开app/views/layouts/application.html.erb，在“写影评”下面再加一个按钮，并且加上`search-nav-button` class。

```html
<ul class="nav navbar-nav">
  <li class="active comments-nav-button"><a>看影评</a></li>
  <li class="write-nav-button"><a>写影评</a></li>
  <li class="search-nav-button"><a>搜电影</a></li>
</ul>
```

然后回到app/views/posts/index.html.erb，在最下面加上一个新的分页`search-container`。这里用到了[Bootstrap里面带按钮的文字框样例](http://v3.bootcss.com/components/#input-groups-buttons)。

值得注意的是我们下面还加了两个`row` class，一个是用来加入搜索提示语的(`search-results-prompt`)，一个是用来显示搜索电影结果信息的(`search-results-container`)。

```html
<div class="container-fluid search-container">
  <div class="row">
    <div class="col-md-12">
      <div class="input-group">
        <input type="text" class="form-control search-text-input" placeholder="搜什么电影呢...">
        <span class="input-group-btn">
          <button class="btn btn-default search-button" type="button">搜电影</button>
        </span>
      </div><!-- /input-group -->
    </div>
  </div>
  <div class="row">
    <div class="col-md-12">
      <p class="search-results-prompt"></p>
    </div>
  </div>
  <div class="row search-results-container">
  </div>
</div>
```

分页和按钮建立好了以后，我们可以像上次一样给我们app/assets/javascripts/posts.js加上控制分页的代码：

```javascript
// 这里我没有给出“看影评”和“写影评”按钮需要加的东西，但是不要忘了哦！
// 写影评和看影评按钮都需要把这个新的搜索分页隐藏
// 还有把搜电影这个按钮的高亮("active" class)去掉

$(".search-nav-button").click(function(event) {
  $(".write-container").hide();
  $(".comments-container").hide();
  $(".search-container").show();
  $(".write-nav-button").removeClass("active");
  $(".comments-nav-button").removeClass("active");
  $(".search-nav-button").addClass("active");
});
```

做好了之后长这样：

[[images/search_pane.png]]

## 给搜索框和按钮加上JavaScript事件处理

现在页面已经设置好了，我们可以设定当“搜电影”(`search-button`)这个按钮被点击的时候需要发生什么事情：

```javascript
$(".search-button").click(function(event) {
  // 把搜索文本框(search-text-input)的文本存到变量movieName里
  var movieName = $(".search-text-input").val();
  // 把搜索框里的文本显示到搜索提示语(search-results-prompt)里
  $(".search-results-prompt").text("你要搜的电影是：" + movieName);
});
```

现在输入电影名之后点搜索，发现提示语已经被加入了。（顺便被鄙视了我写的酷炫网站名。。）

[[images/search_prompt.png]]

## 从外部调用电影信息API

现在基本搜索按钮已经连接起来了，但是还没有实际的电影内容，怎么办呢？现在我们就要利用一下其他网站的信息来充实我们的影评网！本来我想整合一下[豆瓣的开发者API](http://developers.douban.com/wiki/?title=api_v2)来整合的，但是最近他们关闭了个人账号申请。所以我选了用国外我们亚马逊旗下的IMDB信息来做这个电影信息的整合。搜索了一圈发现咱们公司也没有开放接口。。但是有好心人制作了一个[专门读取IMDB信息的API](http://www.omdbapi.com/)，所以这个教程会介绍如何整合一个API来达到我们想要的效果。

嗯，说了API这个词儿N遍了，到底是个什么鬼？！API全称[Application Program Interface](https://en.wikipedia.org/wiki/Application_programming_interface)，翻译过来就叫[应用程序接口](https://zh.wikipedia.org/wiki/%E5%BA%94%E7%94%A8%E7%A8%8B%E5%BA%8F%E6%8E%A5%E5%8F%A3)。简单地说，就是外部网站给其他开发者提供了一系列的方法让他们写的程序可以相互衔接起来，以便调用网站里面的数据。API分为免费和收费两种，免费的API限制较多，一般不是限制给出的信息（可能免费的API只给你一小部分信息），就是限制速度（因为API的服务器维护也需要费用，既然能够免费给用户使用，理智的API提供者都会给予一个获取信息的频率的限制，以防他们的服务器超负荷而瘫痪）。

## 用JavaScript实时搜索电影信息

## 把信息处理并且显示到网页上

## 把搜索页和写影评页连起来
