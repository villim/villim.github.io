---
layout: post
title: Ubuntu 10.10 开发环境配置 （六）SVN, Maven and Tomcat
categories:
- LINUX
tags:
- Maven
- SVN
- Tomcat
- Ubuntu
status: publish
type: post
published: true
meta:
  _edit_last: '1'
author:
  login: villim
  email: villim@126.com
  display_name: Villim
  first_name: Villim
  last_name: Wong
---

<h4>1. SVN and Apache</h4>
<p>svn 1.6</p>

<pre class="brush:shell">sudo apt-get install apache2 subversion libapache2-svn</pre>

<p>svn 1.7:</p>

<pre class="brush:shell">sudo apt-add-repository ppa:dominik-stadler/subversion-1.7
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get install subversion
sudo apt-get upgrade</pre>

<p>RabbitVCS 的安装：</p>
<p>TortoiseSVN 类似的 Linux GUI工具 ：<a href="http://www.rabbitvcs.org/" target="_blank">RabbitVCS </a></p>
<p>安装也很简单，只需要添加源：<strong>sudo add-apt-repository ppa:rabbitvcs/ppa</strong> ，然后就能到软件中心里面找到了</p>
<p>但是在Ubuntu10.10里面可能遇到的问题是，安装完后在资源管理器中看不到RabbitVCS的图标，解决的方法是：</p>
<p>(1)  <strong>sudo <span style="font-family: 'Bitstream Vera Sans', Verdana, 'DejaVu Sans', sans-serif;">gtk-update-icon-cache -f /usr/share/icons/hicolor</span></strong></p>
<p>(2)  <strong>sudo gconftool-2 --type Boolean --set /desktop/gnome/interface/menus_have_icons True</strong> 或者 <strong>ALT+F2 输入 gconf-editor 打开配置编辑器, 找到 /desktop/gnome/interface 勾上 menus_have_icons</strong></p>
<h4>2. Maven</h4>

<pre class="brush:shell">sudo apt-get install maven2</pre>

<p>&nbsp;</p>
<h4>3. Tomcat</h4>

<pre class="brush:shell">sudo apt-get install tomcat6</pre>

<p>unbuntu安装后的tomcat，分得比较散乱：</p>
<p><strong>/etc/tomcat6</strong> -&gt; 配置文件</p>
<p><strong>/usr/share/tomcat6</strong> -&gt; 启动文件，Jar包</p>
<p><strong>/var/lib/tomcat6</strong> -&gt; 部署项目的地址</p>
<p>启动命名 : <strong>sudo /etc/init.d/tomcat6 start</strong></p>
