---
layout: post
title: Linux 中的包和压缩
categories:
- LINUX
tags:
- Compress
- Linux
status: publish
type: post
published: true
meta:
  _wp_old_slug: ''
author:
  login: villim
  email: villim@126.com
  display_name: Villim
  first_name: Villim
  last_name: Wong
---

<div id="_mcePaste">与 Windows 大家已经习以为常的 RAR 压缩相比，Linux里面的包和压缩格式看起来是一团乱码，还是整理一下相关概念。</div>
<div><span style="color: #008000;"><strong>RPM (Redhat Package Manager)</strong></span></div>
<div id="_mcePaste">最初是Red Hat Linux提供的一种二进制包封装格式,后缀为.rpm,基本是Red Hat 系列的Linux发行版本的标准使用.</div>
<div id="_mcePaste">解包：rpm2cpio FileName.rpm | cpio -div</div>
<div id="_mcePaste"><span style="color: #008000;"><strong>DEB</strong></span></div>
<div id="_mcePaste">是Debain Linux提供的一种二进制包封装格式，后缀名是.deb.</div>
<div id="_mcePaste">解包：ar p FileName.deb data.tar.gz | tar zxf -</div>
<div><span style="color: #008000;"><strong>TAR （Tape Archive)</strong></span></div>
<div id="_mcePaste">后缀名.tar。常用于将多个文件或者目录归档为tar文件。最初目的是创建和读取归档文件并磁盘备份。</div>
<div id="_mcePaste">tar在创建归档文件的时候，会增加额外的开销，归档的后的文件更大一些：</div>
<div id="_mcePaste">解包： tar xvf  FileName.tar</div>
<div id="_mcePaste">打包：tar cvf   FileName.tar DirName</div>
<div><span style="color: #008000;"><strong>ZIP</strong></span></div>
<div id="_mcePaste">后缀名.zip。ZIP是有专利的，是主流的压缩工具，同时也是归档工具，目前Windows和Linux都内置了对ZIP的支持。它的问题是压缩效率不够高。</div>
<div id="_mcePaste">解压：unzip FileName.zip</div>
<div id="_mcePaste">压缩：zip FileName.zip DirName</div>
<div><span style="color: #008000;"><strong>RAR (Roshal ARchive)</strong></span></div>
<div id="_mcePaste">后缀.rar，最初是用于DOS，后来移植到其他平台，不仅是压缩工具，也是归档工具。RAR编码器是有专利的，但是编译好的解压程序依然存在与若干平台。</div>
<div id="_mcePaste">解压：rar a FileName.rar</div>
<div id="_mcePaste">压缩：rar e FileName.rar</div>
<div><span style="color: #008000;"><strong>7-ZIP</strong></span></div>
<div id="_mcePaste">后缀.7z。开源的压缩格式。因为使用RAR特定许可协议，所以提供了对RAR压缩格式的支持。它的压缩率比较高，使用Unicode来存档，可以避免系统间的乱码问题。</div>
<div id="_mcePaste">Ubuntu安装 ： sudo apt-get install p7zip-ful</div>
<div id="_mcePaste">解压：7z e archive.7z</div>
<div id="_mcePaste">压缩：7z a -t7z archive.7z dir1</div>
<div><span style="color: #008000;"><strong>COMPRESS</strong></span></div>
<div id="_mcePaste">后缀名.Z。早期的压缩格式，压缩率较低。</div>
<div id="_mcePaste">解压：uncompress FileName.Z</div>
<div id="_mcePaste">压缩：compress FileName</div>
<div><span style="color: #008000;"><strong>GZIP (GUN Zip)</strong></span></div>
<div id="_mcePaste">后缀名.gz。它是一个GNU自由软件的文件压缩程序，只是一个数据压缩工具，而不是归档工具。</div>
<div id="_mcePaste"><em>.gz</em></div>
<div id="_mcePaste">解压1：gunzip FileName.gz</div>
<div id="_mcePaste">解压2：gzip -d FileName.gz</div>
<div id="_mcePaste">压缩：gzip FileName</div>
<div><em>.tar.gz 和 .tgz</em></div>
<div id="_mcePaste">解压：tar zxvf FileName.tar.gz</div>
<div id="_mcePaste">压缩：tar zcvf FileName.tar.gz DirName</div>
<div id="_mcePaste"><span style="color: #008000;"><strong>BZIP2</strong></span></div>
<div id="_mcePaste">后缀名.bz2。bzip2比传统的gzip或者ZIP的压缩效率更高，但是它的压缩速度较慢。bzip2只是一个数据压缩工具，而不是归档工具。程序本身不包含用于多个文件、加密或者文档切分的工具，相反按照UNIX的传统需要使用如tar或者GnuPG这样的外部工具。</div>
<div id="_mcePaste"><em>.bz2</em></div>
<div id="_mcePaste">解压1：bzip2 -d FileName.bz2</div>
<div id="_mcePaste">解压2：bunzip2 FileName.bz2</div>
<div id="_mcePaste">压缩： bzip2 -z FileName</div>
<div id="_mcePaste"><em>.tar.bz2</em></div>
<div id="_mcePaste">解压：tar jxvf FileName.tar.bz2</div>
<div id="_mcePaste">压缩：tar jcvf FileName.tar.bz2 DirName</div>
