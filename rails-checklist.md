Ruby on Rails指令清单

•	rails new <project name>

o	这一对符号表示整一块应该替换为你所需要的名字，比如此处的<project name>可以整体替换为filmblog，所以一个实际的例子就是

•	rails new filmblog

•	rails generate model <model name> <fieldname>:<datatype> …

•	rails generate controller <controller name>

•	rake db:migrate(:redo)

o	括号表示这一块内容可以不写，这里的:redo只有在第一次运行

    rake db:migrate

不成功的时候才需要加上
 
   rake db:migrate:redo

•	rails s –p 8080



Ruby on Rails 建站步骤清单
1.	rails new <project name>(Terminal)

（这里bundle install可能不成功，如果没有error，可以忽略步骤3、4）

2.	cd <project name>(Terminal)

3.	修改Gemfile (Terminal/Atom)

4.	bundle install (Terminal)

5.	打开Atom

6.	点击File -> Add Project Folder，选择filmblog文件夹 (Atom)

7.	rails generate model <model name> (Terminal)

8.	修改model (Atom)

9.	步骤7和8可以合并成(Terminal)

    rails generate model <model name> <fieldname>:<datatype> … 

10.	rake db:migrate (Terminal)

11.	rails generate controller <controller name>

12.	修改controller (Atom)

13.	修改config/routes.rb (Atom)

14.	修改views (Atom)

15.	rails s –p 8080 (Terminal)

16.	访问localhost:8080 (浏览器)

17.	如果出现问题，回到Atom debug
