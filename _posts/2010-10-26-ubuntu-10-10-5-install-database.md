---
layout: post
title: Ubuntu 10.10 开发环境配置 （五）Install Database
categories:
- LINUX
tags:
- Database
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

<h3>1. Oracle</h3>
<h4>Oracle 已经为Ubuntu专门建了PPA</h4>
<p># Oracle Repository<br />
deb http://oss.oracle.com/debian unstable main non-free</p>

<pre class="brush:shell">wget http://oss.oracle.com/el4/RPM-GPG-KEY-oracle -O- | sudo apt-key add -</pre>

<pre class="brush:shell">sudo apt-get update

sudo apt-get install oracle-xe-client</pre>

<p>在<strong> /etc/enviroment</strong> 中添加 ：</p>
<p>PATH="$PATH:$ORACLE_HOME:$ORACLE_HOME/bin"<br />
ORACLE_HOME="/usr/lib/oracle/xe/app/oracle/product/10.2.0/client"<br />
LD_LIBRARY_PATH="$ORACLE_HOME/lib:$LD_LIBRARY_PATH".<br />
TNS_ADMIN="/usr/lib/oracle"</p>
<p>根据上面的配置，所以如果需要配置自定义 <strong>tnsname.ora</strong> 文件，放到 <strong>/usr/lib/oracle</strong> 目录</p>
<p><strong>Oracle SQL Developer</strong> 只需要<a href="http://www.oracle.com/technetwork/developer-tools/sql-developer/downloads/index.html" target="_blank">下载</a> 解压就可以使用了。 参考 <a href="http://mediakey.dk/~cc/ubuntu-howto-install-oracle/" target="_blank">这里</a></p>
<h3>2. MySQL</h3>

<pre class="brush:shell">sudo apt-get install mysql-server</pre>

<p>参考 <a href="http://www.zolved.com/synapse/view_content/27986/How_to_install_MySQL_On_Ubuntu" target="_blank">这里</a></p>
<h3>3. HSQL</h3>
<p>只需要下载 hsqldb-X.X.X-XX.jar 即可，手动启动HSQL需要运行命名：</p>
<p><strong>java -cp hsqldb-X.X.X-XX.jar org.hsqldb.server.Server -database.0 file:db/testdatabase1      -dbname.0 testdatabase1</strong></p>
<p>推荐 GUI 工具 DbVisualizer 来操作数据库，下载<a href="http://www.dbvis.com/products/dbvis/download/" target="_blank">安装包</a> 即可安装。</p>
