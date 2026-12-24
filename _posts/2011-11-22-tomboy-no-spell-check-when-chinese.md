---
layout: post
title: Tomboy No Spell check when Chinese
categories:
- Dot Net
- LINUX
tags:
- Monodeveloper
- Tomboy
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

<p>Tomboy is one of my favorite tool. I start to use it when using Ubuntu 8.10.</p>
<p>And when integrated with Ubuntu web Notes service, it became much more powerful. And right now,  I already using it every where : Ubuntu , Windows , Android Phone ...</p>
<p>But the Spell Check function is quite annoying for me, cause when I typing Chinese, it always has ugly underline in red. Quite stupid !!~ Just like following picture:</p>
<p><img class="alignnone" title="tomboy with spell check for Chinese" src="assets/6387705845_2d881c6bf9.jpg" alt="" width="455" height="238" /></p>
<p>Of course, I don't want to totally disable Spell Check function, it is still quite useful when typing English.</p>
<p>Then I decide to create a plugin to disable Spell Check when input Chinese. After researching the source code of Tomboy, The first thing shock me is , it's written by C sharp ! ~  I was thinking it should use Python or some thing else, whatever but not Dot Net. ^_^ A popular tool in Linux is written by Dot Net ... ... what can I say ~</p>
<p>However, later I found there's already some one provide similar function, so I didn't have to create all code by myself. But it's still quite interesting to finish it, cause you can learn how to develop Dot Net projects on Ubuntu and also a chance for me to start using <strong><a title="GitHub" href="https://github.com/" target="_blank">GitHub</a></strong>.</p>
<p>Just like my guessing, it really cost me a few days to make it working on Ubuntu ~ I have to say, it's quite hard to setup developing environment. However, the result at least make me very happy. Let's see the demo :</p>
<p><img class="alignnone" title="tomboy with out spell check for Chinese" src="assets/6387705925_a2b0bf0040.jpg" alt="" width="454" height="233" /></p>
<p>&nbsp;</p>
<p>The source code is store at <a title="EAL-No-Spell-Check Project" href="https://github.com/villim/EAL-No-Spell-Check" target="_blank">GitHub EAL-No-Spell-Check project</a></p>
<h4><span style="color: #993300;"><strong>How to Install</strong></span></h4>

<pre>I working with Tomboy 1.8.0 in Ubuntu 11.10 successfully.</pre>

<pre>Download <strong>EALNoSpellCheck.dll </strong>at <a title="115 download" href="http://115.com/file/cl3h3a22#" target="_blank">Here</a>.</pre>

<pre>move DLL to :</pre>

<pre><em><strong>/usr/lib/tomboy/addins/</strong></em></pre>

<pre>configure tomboy :</pre>

<pre><em><strong>Preferrences -&gt; Add-ins -&gt; Tools -&gt; Enable 'EAL No Spell Check'</strong></em></pre>

<pre></pre>

<p>&nbsp;</p>
<h4><span style="color: #993300;"><strong>How to Build</strong></span></h4>
<p>If you are not able to download DLL , you can generate by yourself. Please download source code first and run following bash script :</p>

<pre class="brush:shell">gmcs -debug -out:EALNoSpellCheck.dll -target:library -pkg:gtk-sharp-2.0 -pkg:tomboy-addins -r:Mono.Posix EALNoSpellCheck.cs -resource:EALNoSpellCheck.addin.xml</pre>

<h4></h4>
<h4></h4>
<h4></h4>
<h4><span style="color: #993300;"><strong>How to Development</strong></span></h4>
<p>About how to create Tomboy add-in , please refer to official website<span class="Apple-style-span" style="font-family: Consolas, Monaco, monospace; font-size: 12px; line-height: 18px; white-space: pre;"> "<strong><a title="Developing a note add-in" href="http://live.gnome.org/Tomboy/HowToCreateAddins#The_metadata_file" target="_blank">Developing a note add-in</a></strong>"</span></p>

<pre>About configure Dot Net developing environment on Ubuntu 11.10,Please refer to "<strong><a title="Tomboy Addin – Developing with MonoDevelop" href="http://mohangk.org/blog/2009/10/tomboy-addin-monodevelop/" target="_blank">Tomboy Addin – Developing with MonoDevelop</a></strong>"</pre>

<pre>And you have to download Tomboy source at <a title="tomboy source code" href="http://git.gnome.org/browse/tomboy" target="_blank">Here</a>.following <a title="build tomboy source code" href="https://live.gnome.org/Tomboy/Developers" target="_blank">these steps</a> to build source code.</pre>

<pre>For me, after build all things, I have to add <strong>gtk-sharp.dll</strong> to my EALNoSpellCheck project manually.</pre>

<pre><strong>gtk-sharp.dll </strong>is under <em><strong>/usr/lib/mono/gac/gtk-sharp/</strong></em></pre>
