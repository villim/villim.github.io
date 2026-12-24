---
layout: post
title: XUnit Testing Tools
categories:
- JAVA
tags:
- Java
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

<p>Just collect some document here, for convenience. Maybe will do some illustration later.</p>
<div>
<p>Java:</p>
<p>* TestNG document  from testng.org<br />
* Junit  document from junit.org</p>
<p>.Net:</p>
<p>* NUnit  review in <a href="http://blog.csdn.net/chinawn/archive/2005/08/23/462560.aspx">CSDN blog</a></p>
<p>[JUnit Usage]:<br />
1.TestCase<br />
java.lang.Object<br />
|<br />
+--junit.framework.Assert<br />
|<br />
+--junit.framework.TestCase<br />
1) implement a subclass of TestCase<br />
2) define instance variables that store the state of the fixture<br />
what is fixture:<br />
..Create a subclass of TestCase<br />
..Create a constructor which accepts a String as a parameter and passes it to the superclass.<br />
..Add an instance variable for each part of the fixture<br />
..Override setUp() to initialize the variables<br />
..Override tearDown() to release any permanent resources you allocated in setUp<br />
3) initialize the fixture state by overriding setUp<br />
4) clean-up after a test by overriding tearDown.<br />
5)Write the test case method( testXXXX() ) in the fixture class. Be sure to make it public, or it can't be invoked through reflection.<br />
6)Create an instance of the TestCase class and pass the name of the test case method to the constructor.</p>
<p>2.TestSuite</p>
<p>1)TestSuite suite = new TestSuite();<br />
2)suite.addTestSuite(XXX.class); || suite.addTest(new XXX("xxx"));<br />
3)suite.run();</p>
<p>3.TestRunner</p>
<p>1)tesxtual: fastest, when don't need red green success indication.<br />
java.lang.Object<br />
|<br />
+--junit.runner.BaseTestRunner<br />
|<br />
+--junit.swingui.TestRunner<br />
2)Graphical: provide graphical progress indication. can be configure to  be either LOADING (reload class each time) or NON-LOADI<br />
java.lang.Object<br />
|<br />
+--junit.runner.BaseTestRunner<br />
|<br />
+--junit.awtui.TestRunner<br />
|<br />
+--junit.textui.TestRunner</p>
<p>[Nunit usage]</p>
<p>1.Setup<br />
..download the NUnit-2.2.7-net-2.0.msi at Nunit.org<br />
<a href="http://www.nunit.org/index.php?p=download">http://www.nunit.org/index.php?p=download</a><br />
..After setup will see a "Nunit-GUI" item in ProgrammeList</p>
<p>2.Create a C# project.Use 'Class Library' template e.g.<br />
(1) neen add nunit.framework to References<br />
(2) using NUnit.Framework;<br />
(3) A simple example to get started here:</p>
<p>using NUnit.Framework;<br />
namespace TestNunit<br />
{<br />
[TestFixture]<br />
public class NumberFixture<br />
{<br />
[Test]<br />
public void AddTwoNumbers() {<br />
int a = 1;<br />
int b = 2;<br />
int sum = a + b;<br />
Assert.AreEqual(sum,3);<br />
}<br />
}<br />
}</p>
<p>.something about the attributes<br />
..TestFixtureAttribute (NUnit 2.0)<br />
-This is the attribute that marks a class that contains tests and, optionally, setup or teardown methods.<br />
-It must be a publicly exported type or NUnit will not see it.<br />
-It must have a default constructor or NUnit will not be able to construct it.</p>
<p>..TestAttribute  (NUnit 2.0)<br />
-The Test attribute marks a specific method inside a class that has already been marked as a TestFixture, as a test method.<br />
-The signature for a test method is defined as follows: public void MethodName() Note that there must be no parameters. If the programmer marks a test method that does not have the correct signature it will not be run and it will appear in the Test Not Run area in the UI that ran the program.</p>
<p>..SetUpAttribute (NUnit 2.0)<br />
-performed just before each test method is called. A TestFixture can have only one SetUp method. If more than one is defined the TestFixture will compile successfully, but its tests will not run.</p>
<p>[SetUp] public void Init()<br />
{ /* ... */ }<br />
..TearDownAttribute (NUnit 2.0)<br />
-performed after each test method is run. Similar with SetUpAttribute.</p>
<p>[TearDown] public void Dispose()<br />
{ /* ... */ }<br />
..SuiteAttribute (NUnit 2.0)<br />
namespace NUnit.Tests<br />
{<br />
using System;<br />
using NUnit.Framework;</p>
<p>public class AllTests<br />
{<br />
[Suite]<br />
public static TestSuite Suite<br />
{<br />
get<br />
{<br />
TestSuite suite = new TestSuite("All Tests");<br />
suite.Add(new OneTestCase());<br />
suite.Add(new Assemblies.AssemblyTests());<br />
suite.Add(new AssertionTest());<br />
return suite;<br />
}<br />
}<br />
}<br />
}<br />
..see more attributes here.http://www.nunit.org/index.php?p=attributes&amp;r=2.2.7</p>
<p>(4)Save All Project,and build it.<br />
3 .Run "NUnit-GUI", create a new nunit project.open the .dll file for the c# project.<br />
the path shld be : urProject/obj/release/XXX.dll<br />
press button &lt;Run&gt; and we can see the result.</p>
</div>
