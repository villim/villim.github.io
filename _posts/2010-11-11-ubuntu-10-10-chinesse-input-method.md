---
layout: post
title: Ubuntu 10.10 小企鹅输入法
categories:
- LINUX
tags:
- Fcitx
- Ubuntu
status: publish
type: post
published: true
meta: {}
author:
  login: villim
  email: villim@126.com
  display_name: Villim
  first_name: Villim
  last_name: Wong
---

<p>IBus 输入法，在Ubuntu 10.10似乎特别容易死掉。再Chrome浏览器里常常挂掉。图标也莫名其妙变成一个红叉，没有仔细看为什么，总之相当不美观。看了看大家都在推荐 Fcitx 输入法，试了一下果然不错，挺好用的。</p>
<p><img src="assets/fcitx-dark.png" alt="" /></p>
<p>安装可以直接下载安装包： <a title="Fcitx 4.0 RC1" href="http://code.google.com/p/fcitx/downloads/list" target="_blank">Fcitx 4.0 RC1 </a></p>
<p>也可以使用下面这个非官方的源：</p>
<p>1. 添加源地址：</p>

<pre class="brush:shell">sudo gedit /etc/apt/sources.list
add this line：deb http://ppa.launchpad.net/wengxt/fcitx-nightly/ubuntu lucid main
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 6FF368B7</pre>

<p>或者</p>

<pre class="brush:shell">sudo apt-add-repository ppa:wengxt/fcitx-nightly
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 6FF368B7</pre>

<p>2. 更新：</p>

<pre class="brush:shell">sudo apt-get update</pre>

<p>3. 安装：<span style="font-family: Consolas, Monaco, 'Courier New', Courier, monospace; line-height: 18px; white-space: pre;"> </span></p>

<pre class="brush:shell">sudo apt-get remove ibus scim fcitx
sudo apt-get install fcitx fcitx-conf</pre>

<pre>5. 然后到 language-support 里配置就好</pre>

<p>另外在，Ubuntu 中文论坛有很好的 <a href="http://wiki.ubuntu.org.cn/Fcitx" target="_blank">配置教程</a></p>
<p>P.S. 使用了一段时间以后，有很操蛋的<strong>快捷键冲突问题</strong>：</p>
<p>默认配置的 开启输入法 (Hot key of Triggering Input Method) 的快捷键是: CTRL+SPACE</p>
<p>可是和Eclipse快捷键冲突，于是还是决定更换Fctix的快捷键。试了很多种改法都不能成功，不过最后还是找到了一个，推荐使用: CTRL + RSHIFT</p>
