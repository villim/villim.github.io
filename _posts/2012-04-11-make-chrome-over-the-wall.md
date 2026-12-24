---
layout: post
title: 让Chrome飞跃疯人院
categories:
- OTHER
tags:
- SSH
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

<p>话说本来觉得 Chrome 翻墙什么的没必要，因为确实没有啥必须要用 Chrome 来做的，Firefox 有更多喜欢的插件，已经足够好用了，而且 AutoProxy 的配置特别容易。但最近觉得有几个 Chrome 的专属 Plugin 特别好用，比如 PostRank、Fawave ...  让人不能不花点时间来看看飞跃疯人院的问题。</p>
<p>其实 Chrome 的配置仍然是相当简单的，只是有一些诡异的问题。</p>
<h4><span style="color: #993300;"><strong>1. 建立SSH连接</strong></span></h4>
<p>首先要先获得一个SSH帐号，这个大家需要自己想办法了。搞清楚如何建立<a title="SSH Proxy" href="http://www.from0to1.net/ssh-proxy/" target="_blank">SSH</a>链接, 在 Windows 里面可以使用 MyEnTunnel。Linux 里面可以使用 <a title="使用 AutoSSH" href="http://www.from0to1.net/%e4%bd%bf%e7%94%a8-autossh/" target="_blank">AutoSSH</a>，我更喜欢直接在命令行里面做：</p>

<pre class="brush:shell">ssh -qTfnN -D 7070 account@domain</pre>

<h4><span style="color: #993300;"><strong>2. 安装 Chrome 插件</strong></span></h4>
<p><strong>Proxy Switchy!</strong> 就是干这个活的。可不知道为什么，不论怎么配，我机器上都工作不起来。于是又找到了 <strong>SwitchySharp</strong> ，据说是 Proxy Switchy！的修改版，更好的支持DNS解析的问题。不论如何，它完美的工作了起来，这就足够了。</p>
<p>Sharp 和 Switch 的配置是相同的，很简单，不需要解释，看两张图就够了。</p>
<p><img class="alignnone" src="assets/7067992937_b9cfd290c5.jpg" alt="" width="500" height="332" /></p>
<p><img class="alignnone" src="assets/6921912160_860f9b8975.jpg" alt="" width="500" height="254" /></p>
<p>Rule List  URL是：<strong>http://autoproxy-gfwlist.googlecode.com/svn/trunk/gfwlist.txt</strong></p>
<p>最后点击“地球”图标，选择“Auto Switch Mode”即可。</p>
