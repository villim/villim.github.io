---
layout: post
title: Java Constructor
categories:
- JAVA
tags:
- Java
status: publish
type: post
published: true
meta:
  _wp_old_slug: ''
  _edit_last: '1'
author:
  login: villim
  email: villim@126.com
  display_name: Villim
  first_name: Villim
  last_name: Wong
---

<h4><span style="color: #993300;"><strong>The Definition of Java Constructor</strong></span></h4>
<p><strong>Constructor Definition</strong> (not authority)<strong>:</strong> A method that creates an object. In the Java,  constructors are instance methods with the same name as their class. It can only have accessibility modifiers,no return value.</p>
<ul>
<li>Every class shld have it's own constructor,can't be inherited from its base class.</li>
<li>A class can have more than one constructor,but at least one. If not explicit define，compiler will auto priovide a constructor without arguments.Take care,once define a explicit construtor,compiler will not provide any default constructor.</li>
<li>Constructor can't have a return value,if given a return value,this 'constructor' will become a common method which just have the same name with class. However,we could write the keyword 'return' like this : <strong>public A(){return;}</strong> ,it is allowable.</li>
<li>When subclass call it's own constructor,compliler will auto add statement '<strong>super()</strong>', so if baseclass do not have a non-argument constructor, will hint a compile time error.</li>
<li>In the statement of constructor, we could use 'this()/super()' to call other constructors in itsself or its baseclass,be careful recursive invocation error. One more rule, 'this();' or 'super()' must be the first statement in the constructor. Obviously,this(); and super(); can't be called at the same time.</li>
</ul>
<h4><strong><span style="color: #993300;">constructor initialization</span></strong></h4>
<p>&nbsp;</p>
<ol>
<li><strong><span style="color: #808000;">static variables</span> (priority:baseclass,subclass)</strong></li>
<li><strong><span style="color: #808000;">static initializer blocks</span> (priority:baseclass,subclass, in the order of statement)</strong></li>
<li><strong><span style="color: #808000;">instance variables,instance initializer blocks</span> (baseclass)</strong></li>
<li><strong><span style="color: #808000;">constructor</span> (baseclass)</strong></li>
<li><strong><span style="color: #808000;">instance variables,instance initializer blocks</span> (subclass)</strong></li>
<li><strong><span style="color: #808000;">constructor</span> (subclass)</strong></li>
</ol>
