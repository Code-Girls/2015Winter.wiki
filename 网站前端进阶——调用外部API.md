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

现在基本搜索按钮已经连接起来了，但是还没有实际的电影内容，怎么办呢？现在我们就要利用一下其他网站的信息来充实我们的影评网！本来我想整合一下[豆瓣的开发者API](http://developers.douban.com/wiki/?title=api_v2)来整合的，但是最近他们关闭了个人账号申请。所以我选了用国外亚马逊旗下的IMDB信息来做这个电影信息的整合。搜索了一圈发现IMDB也没有开放接口。。但是有好心人制作了一个[专门读取IMDB信息的API——OMDB API](http://www.omdbapi.com/)，所以这个教程会介绍如何整合一个API来达到我们想要的效果。

嗯，说了API这个词儿N遍了，到底是个什么鬼？！API全称[Application Program Interface](https://en.wikipedia.org/wiki/Application_programming_interface)，翻译过来就叫[应用程序接口](https://zh.wikipedia.org/wiki/%E5%BA%94%E7%94%A8%E7%A8%8B%E5%BA%8F%E6%8E%A5%E5%8F%A3)。简单地说，就是外部网站给其他开发者提供了一系列的方法让他们写的程序可以相互衔接起来，以便开发者调用此外部网站提供的数据。API分为免费和收费两种，免费的API限制较多，一般不是限制给出的信息（可能免费的API只给你一小部分信息），就是限制速度（因为API的服务器维护也需要费用，既然能够免费给用户使用，理智的API提供者都会给予一个获取信息的频率的限制，以防他们的服务器超负荷而瘫痪）。

现在我们来看下这个OMDB API是怎么用的。看了一下他的主页发现比较简单。只要按照他们给出的格式规范，访问他们提供的网站接口，就可以提取数据。我们先用浏览器来访问他们的搜索API。先搜索下Harry Potter：http://www.omdbapi.com/?s=Harry+Potter

网页返回了一些信息，如果你们的浏览器是安装了插件的话，或者把里面的信息拷到一个叫做[JSON在线查看器](http://www.bejson.com/jsonviewernew/)里面并点击“格式化”。可以看到像如下的结构：

```json
{
  "Search": [
    {
      "Title": "Harry Potter and the Deathly Hallows: Part 2",
      "Year": "2011",
      "imdbID": "tt1201607",
      "Type": "movie",
      "Poster": "http://ia.media-imdb.com/images/M/MV5BMTY2MTk3MDQ1N15BMl5BanBnXkFtZTcwMzI4NzA2NQ@@._V1_SX300.jpg"
    },
    {
      "Title": "Harry Potter and the Sorcerer's Stone",
      "Year": "2001",
      "imdbID": "tt0241527",
      "Type": "movie",
      "Poster": "http://ia.media-imdb.com/images/M/MV5BMTYwNTM5NDkzNV5BMl5BanBnXkFtZTYwODQ4MzY5._V1_SX300.jpg"
    },
    {
      "Title": "Harry Potter and the Goblet of Fire",
      "Year": "2005",
      "imdbID": "tt0330373",
      "Type": "movie",
      "Poster": "http://ia.media-imdb.com/images/M/MV5BMTI1NDMyMjExOF5BMl5BanBnXkFtZTcwOTc4MjQzMQ@@._V1_SX300.jpg"
    },
    {
      "Title": "Harry Potter and the Chamber of Secrets",
      "Year": "2002",
      "imdbID": "tt0295297",
      "Type": "movie",
      "Poster": "http://ia.media-imdb.com/images/M/MV5BMTcxODgwMDkxNV5BMl5BanBnXkFtZTYwMDk2MDg3._V1_SX300.jpg"
    },
    {
      "Title": "Harry Potter and the Prisoner of Azkaban",
      "Year": "2004",
      "imdbID": "tt0304141",
      "Type": "movie",
      "Poster": "http://ia.media-imdb.com/images/M/MV5BMTY4NTIwODg0N15BMl5BanBnXkFtZTcwOTc0MjEzMw@@._V1_SX300.jpg"
    }
  ]
}
```

这种文件格式叫做JSON（可以读作"Jays-On"或者"Jason"，你们自己挑个~），全称叫做JavaScript Object Notation。顾名思义，是专门给JavaScript量身定做的数据格式。

## 用JavaScript实时搜索电影信息

现在有了所有了工具，是时候开始继续写代码了嘿！我们回到app/assets/javascripts/posts.js，我们可以先自定义一个函数：

```javascript
function lookUpMovie(movieName, callbackFunction) {
  // jQuery另外一个功能——访问某网址
  // （一般是API网址或者是网站内部的网址）
  // 并且对返回的信息进行处理
  // AJAX又是一个酷炫词，可以搜索一下，就暂时不解释概念了
  $.ajax({
    // 访问OMDB API的地址
    url: "http://www.omdbapi.com/",
    // 下面这行定义了我们访问这个API的方法
    // 这里涉及的基础概念比较多，但是一般API会标明需要用什么方法，一般来说不是GET就是POST
    type: "GET",
    // 这行标明了API会返回JSON信息
    dataType: "json",
    // 这里对应的是上面我们用浏览器访问时网址最后"?s=Harry+Potter"的位置，
    // 这里是让jQuery帮我们生成这个特定的格式，这样可以防止人工出错
    data: {
      s: movieName
    },
    // 这里定义的是当jQuery访问网址成功返回数据的时候，需要把数据返回给另外一个函数进行处理
    // 函数里面需要包含三个输入参数，等会在下面的环节我会给你们看到对应的代码
    success: callbackFunction
  });
}
```
这个函数基本上是通过JavaScript来访问OMDB API的网址，然后把网址成功返回的JSON信息用另外一个函数callbackFunction来处理。

## 把信息处理并且显示到网页上

现在我们回到处理搜索按钮的那段代码，添加如下代码：

```javascript
$(".search-button").click(function(event) {
  // 先把上次搜索的结果清空
  $(".search-results-container").html("");
  // 把搜索文本框的信息存到movieName里
  var movieName = $(".search-text-input").val();
  $(".search-results-prompt").text("你要搜的电影是：" + movieName);

  // 现在我们调用刚才写好的lookUpMovie函数，并且把电影名传进去
  // 与此同时，我们也定义一下刚才上面的这个callbackFunction到底应该需要怎样做
  lookUpMovie(movieName, function(data, status, xhr) {
    // 这个函数接受三个参数，这三个参数会在访问网址成功之后由$.ajax()函数提供，其中
    // data——访问网址返回的数据，
    // status——返回的状态（可能会出错，所以这个status会告诉我们有没有出错）
    // xhr——这个是浏览器访问返回的原始信息，jQuery好心帮我们处理了一下，
    //      把我们需要的放到了data里面。

    // 回到我们刚才看的JSON格式，这个data的确有一项是Search，而且是一个array（列表）
    var searchResults = data.Search;

    // 我们用一个for循环把所有搜索结果过一遍
    for (var i = 0; i < searchResults.length; i++) {
      // 把第i个搜索结果保存到一个叫做result的变量
      var result = searchResults[i];
      // 这个函数现在我还没定义，稍后我会重点解释，但是现在想象是根据搜索结果生成HTML的函数
      var searchResultElement = createSearchResult(result);

      // 用jQuery把生成的HTML放到search-results-container里面
      $(".search-results-container").append(searchResultElement);
    }
  });
});
```

现在补充一下这个createSearchResult()函数：

```javascript
// 这个函数会根据搜索结果result的JSON信息，生成HTML代码。
/*
假设其中一个result长这样：

{
  "Title": "Harry Potter and the Deathly Hallows: Part 2",
  "Year": "2011",
  "imdbID": "tt1201607",
  "Type": "movie",
  "Poster": "http://ia.media-imdb.com/images/M/MV5BMTY2MTk3MDQ1N15BMl5BanBnXkFtZTcwMzI4NzA2NQ@@._V1_SX300.jpg"
},

*/
function createSearchResult(result) {
  // 首先用jQuery创建一个新的<div>HTML标签，我们稍后会根据搜索结果往里面填充更多HTML。
  // 凡是用jQuery创建的HTML标签，推荐变量命名用$打头，但是不是必需的（方便我们理解而已）。
  var $newResult = $("<div></div>");
  // 给这个<div>加上几个class，因为我想把搜索结果分两列，所以用col-md-6
  // 这个row的原因是我想在每个搜索结果里面再分两列
  // search-result是这个<div>的名字，方便添加css
  $newResult.addClass("row col-md-6 search-result");

  // 创建两个container，并加上col-xs-6作为class
  // col-xs-6和col-md-6的区别是，md(MeDium)是当row够宽的时候会分两列，但是屏幕不够宽的时候会自动变成一列
  // xs(eXtra-Small)是无论row多宽都得强行分两列
  var $leftContainer = $("<div></div>");
  $leftContainer.addClass("col-xs-6");

  var $rightContainer = $("<div></div>");
  $rightContainer.addClass("col-xs-6");

  // img是图像的HTML标签
  var $moviePoster = $("<img />");
  // 给个class方便调整大小和排版
  $moviePoster.addClass("search-result-poster");
  // 里面src属性放上网址就可以显示图片啦
  $moviePoster.attr("src", result.Poster);

  // 来个标签放电影标题
  var $movieTitle = $("<p></p>");
  $movieTitle.addClass("search-result-title");
  // 把电影标题以纯文本的方式放到标签里面
  $movieTitle.text(result.Title);

  // 这里把电影年份加括号，也放到一个标签里面
  // span是小标签的意思，方便和别的东西摆到同一行
  var $movieYear = $("<span></span>");
  $movieYear.addClass("search-result-year");
  $movieYear.text("(" + result.Year + ")");

  // 加上一个imdb的链接，网址格式是http://www.imdb.com/title/<imdb_id>
  // <a>标签是超链接的意思，可以链接到另外一个网址去
  // 把网址放到href属性里面就可以了
  // 标签里面放字就是链接的描述
  var $imdbLink = $("<a></a>");
  $imdbLink.addClass("search-result-link");
  $imdbLink.attr("href", "http://www.imdb.com/title/" + result.imdbID);
  $imdbLink.text("去IMDB");

  // 这里的语法是$A.append($B);
  // 表示把$B标签放进$A标签里
  $movieTitle.append($movieYear);
  $leftContainer.append($moviePoster);
  $rightContainer.append($movieTitle);
  $rightContainer.append($imdbLink);
  $newResult.append($leftContainer);
  $newResult.append($rightContainer);

  // 函数这里返回$newResult变量，可以让外部调用的函数保存这个返回的变量
  return $newResult;
}
```

现在各种标签都已经就位了，顺便加点css进行排版（大部分的排版工作都交给了Bootstrap，这里排版的功夫相对没那么多）。打开app/assets/stylsheets/posts.scss：

```css
.search-result-poster {
  height: 200px; /* 控制海报高度在200像素，宽度会自动根据高度按比例调整 */
}
```

（注：这里我在视频里面调试了比较久。。请大家见谅，要做好排版的确比较花功夫，加上我的CSS功夫有待提高。。）

现在刷新网页运行的时候会变成这样：

[[images/search_with_api.png]]

## 把搜索页和写影评页连起来

现在搜索页倒是有了，但是有没有办法给指定的电影写影评呢？答案是有的！多来几行代码就可以了！

首先在我们的`createSearchResult()`函数里，加入下面带注释的代码：

```javascript
function createSearchResult(result) {
  var $newResult = $("<div></div>");
  $newResult.addClass("row col-md-6 search-result");

  var $leftContainer = $("<div></div>");
  $leftContainer.addClass("col-xs-6");

  var $rightContainer = $("<div></div>");
  $rightContainer.addClass("col-xs-6");

  var $moviePoster = $("<img />");
  $moviePoster.addClass("search-result-poster");
  if (result.Poster !== "N/A") {
    $moviePoster.attr("src", result.Poster);
  }

  var $movieTitle = $("<p></p>");
  $movieTitle.addClass("search-result-title");
  $movieTitle.text(result.Title);

  var $movieYear = $("<span></span>");
  $movieYear.addClass("search-result-year");
  $movieYear.text("(" + result.Year + ")");

  var $imdbLink = $("<a></a>");
  $imdbLink.addClass("search-result-link");
  $imdbLink.attr("href", "http://www.imdb.com/title/" + result.imdbID);
  $imdbLink.text("去IMDB");

  // 加上另一个超链接，但是这个不给任何href，因为这个链接不跳转到别的页面
  var $writeLink = $("<a></a>");
  $writeLink.addClass("search-result-link write-link");
  $writeLink.text("写影评");
  // 但是我们会把这个imdbID保存到这个标签里面
  // jQuery会想办法帮我们记住（通过设置标签属性来记住）
  $writeLink.data("imdbID", result.imdbID);

  $movieTitle.append($movieYear);
  $leftContainer.append($moviePoster);
  $rightContainer.append($movieTitle);
  $rightContainer.append($imdbLink);
  //把这个超链接放到搜索结果的HTML里
  $rightContainer.append($writeLink);
  $newResult.append($leftContainer);
  $newResult.append($rightContainer);

  return $newResult;
}
```

这个新增加的“写影评”超链接点击并不会做任何东西。我们需要用jQuery来定义点击时候的动作。这里我们想把这个imdb的ID放到“写影评”页面里面的电影名文字框，所以先回到app/views/posts/index.html.erb，给那个电影名的文字框加上一个class叫做`imdb-input`。然后回到app/assets/javascripts/posts.js，加入如下代码：

```javascript
// 我们这里把这个按钮点击动作的定义包到了一个函数里面
// 因为我们需要在这些链接生成了之后才定义点击动作
// 包在函数里面可以让JavaScript暂时hold住，等到需要运行的时候再调用
function setUpWriteLinks() {
  $(".write-link").click(function() {
    // 把电影编号输入到写影评的页面上
    // 这里的this变量是点击的时候是具体点击了哪个“写影评”的链接
    // 因为每个链接里面都存了一个不同的imdbID
    // 要顺便把this变量用jQuery包着才能用.data()函数
    $(".imdb-input").val($(this).data("imdbID"));
    // 转移到写影评的地方
    $(".write-nav-button").click();
  });
}
```

然后我们要回到处理点击搜索的那段代码里面调用`setUpWriteLinks()`函数：

```javascript
$(".search-button").click(function(event) {
  // 先把上次搜索的结果清空
  $(".search-results-container").html("");
  var movieName = $(".search-text-input").val();
  $(".search-results-prompt").text("你要搜的电影是：" + movieName);
  lookUpMovie(movieName, function(data, status, xhr) {
    var searchResults = data.Search;

    for (var i = 0; i < searchResults.length; i++) {
      var result = searchResults[i];
      var searchResultElement = createSearchResult(result);
      $(".search-results-container").append(searchResultElement);
    }

    // 等所有搜索结果都生成之后就立刻setUpWriteLinks()
    // 原因是上面每次搜索之前都会把结果清空
    setUpWriteLinks();
  });
});
```

现在我们重新搜索，并且点击其中一个“写影评”的链接，发现页面会从搜索页转到写影评页，而且电影的imdbID也会显示在电影名的文字框里了：

[[images/search_imdb_input.png]]

但是！你觉得作为一个处女座，我就会就此罢休吗？当然不是。。我觉得我写影评的时候需要看到电影的海报，演员名，还有剧情概要，才能写得出来。。好吧，为了满足我们的最后一个小要求，我们再继续码代码啊码代码。。

我们现在回到app/views/posts/index.html.erb，对这个电影名的文字框进行修改，主要是把`f.text_field`，改成`f.hidden_field`，并且把相关的。这样的话，这里的数据就不会显示到页面上。

首先我们先看看有没有什么现成的API能够获取单个电影的详细信息。回到OMDB API，看到可以用如下的网址：

http://www.omdbapi.com/?i=tt0470752&plot=full

返回格式如下：

```json
{
  "Title": "Ex Machina",
  "Year": "2015",
  "Rated": "R",
  "Released": "24 Apr 2015",
  "Runtime": "108 min",
  "Genre": "Drama, Mystery, Sci-Fi",
  "Director": "Alex Garland",
  "Writer": "Alex Garland",
  "Actors": "Domhnall Gleeson, Corey Johnson, Oscar Isaac, Alicia Vikander",
  "Plot": "Caleb, a 26 year old coder at the world's largest internet company, wins a competition to spend a week at a private mountain retreat belonging to Nathan, the reclusive CEO of the company. But when Caleb arrives at the remote location he finds that he will have to participate in a strange and fascinating experiment in which he must interact with the world's first true artificial intelligence, housed in the body of a beautiful robot girl.",
  "Language": "English",
  "Country": "UK",
  "Awards": "2 wins & 7 nominations.",
  "Poster": "http://ia.media-imdb.com/images/M/MV5BMTUxNzc0OTIxMV5BMl5BanBnXkFtZTgwNDI3NzU2NDE@._V1_SX300.jpg",
  "Metascore": "78",
  "imdbRating": "7.7",
  "imdbVotes": "194,256",
  "imdbID": "tt0470752",
  "Type": "movie",
  "Response": "True"
}
```

```ruby
# 从这样：

<%= form_for(@new_post, :html => {:class => 'write-form'}) do |f| %>
  <div class="input-group">
    <span class="input-group-addon">电影名</span>
    <%= f.text_field :filmid, class: "form-control imdb-input" %>
  </div>
  <br />
# 这里下面的不变


# 改成这样：

<%= form_for(@new_post, :html => {:class => 'write-form'}) do |f| %>
  <%= f.hidden_field :filmid, class: "imdb-input" %>
  <div class="movie-info">
  </div>
  <br />
# 这里下面的不变
```

然后我们在app/assets/javascripts/posts.js里面定义一下每当`imdb-input`改变赋值的时候需要做的事情：

```javascript
// 每当imdb-input的值改变的时候，执行如下函数
$(".imdb-input").change(function() {
  // 首先把imdb-input的值取出来放到一个变量里面
  var imdbID = $(".imdb-input").val();

  // 访问OMDB API，根据上面网址的格式把imdbID放进data里面
  $.ajax({
    url: "http://www.omdbapi.com/",
    type: "GET",
    dataType: "json",
    data: {
      i: imdbID,
      plot: "full"
    },
    // 当访问成功的时候，直接在这里对数据进行处理
    success: function(data, status, xhr) {
      // 先把movie-info清空
      $(".movie-info").html("");
      // 这里因为懒（哈哈这还是处女座？！），所以我直接借用了createSearchResult()函数
      // 这里行得通的原因是这个data里面有createSearchResult()函数所需的数据，海报等等
      // 理论上应该另外建一个函数，然后把剧情和演员的信息放进去，由于我录制视频的时候耗时太长，就暂时连起来而已
      // 到时你们拿到的起步网站应该会比这个做得好看些
      var movieInfoElement = createSearchResult(data);
      // 把这个电影信息的HTML放到movie-info里面
      $(".movie-info").append(movieInfoElement);
    }
  });
});
```

因为我们从`f.text_field`改成了`f.hidden_field`，这里就算是JavaScript改赋值也不会触发change，所以我们要加点小东西在刚才写的setUpWriteLinks()函数里手动触发一下这个change的事件，那样的话上面刚写下的代码就会被运行了。

```javascript
function setUpWriteLinks() {
  $(".write-link").click(function() {
    // 在这里加上.trigger("change")来手动触发
    // 其实应该分两行，这个是jQuery带的连写功能(method chaining)
    $(".imdb-input").val($(this).data("imdbID")).trigger("change");
    $(".write-nav-button").click();
  });
}
```

好了！现在点击写影评，电影信息就会显示在写影评的页面上了：

[[images/search_final.png]]
