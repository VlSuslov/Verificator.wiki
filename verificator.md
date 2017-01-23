[[verificator.verificators]]
<div class="header">
<h2 title="Class Verificator" class="title">Class Verificator</h2>
</div>
<div class="contentContainer">
<ul class="inheritance">
<li>java.lang.Object</li>
<li>
<ul class="inheritance">
<li>verificator.verificators.Verificator</li>
</ul>
</li>
</ul>
<div class="description">
<ul class="blockList">
<li class="blockList">
<dl>
<dt>All Implemented Interfaces:</dt>
<dd>verificator.verificators.IVerificator</dd>
</dl>
<hr>
<br>
<pre>public class <span class="typeNameLabel">Verificator</span>
extends java.lang.Object
implements verificator.verificators.IVerificator</pre>
<div class="block">класс для верификации объекта Account</div>
</li>
</ul>
</div>
<div class="summary">
<ul class="blockList">
<li class="blockList">
<!-- ======== CONSTRUCTOR SUMMARY ======== -->
<ul class="blockList">
<li class="blockList"><a name="constructor.summary">
<!--   -->
</a>
<h3>Constructor Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Constructor Summary table, listing constructors, and an explanation">
<caption><span>Constructors</span><span class="tabEnd">&nbsp;</span></caption>
<tbody><tr>
<th class="colOne" scope="col">Constructor and Description</th>
</tr>
<tr class="altColor">
<td class="colOne"><code><span class="memberNameLink"><a href="#Verificator--">Verificator</a></span>()</code>
<div class="block">Создает экземпляр объекта и проверяет на корректность файл
 specification.xml</div>
</td>
</tr>
</tbody></table>
</li>
</ul>
<!-- ========== METHOD SUMMARY =========== -->
<ul class="blockList">
<li class="blockList"><a name="method.summary">
<!--   -->
</a>
<h3>Method Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Method Summary table, listing methods, and an explanation">
<caption><span id="t0" class="activeTableTab"><span>All Methods</span><span class="tabEnd">&nbsp;</span></span><span id="t2" class="tableTab"><span><a href="javascript:show(2);">Instance Methods</a></span><span class="tabEnd">&nbsp;</span></span><span id="t4" class="tableTab"><span><a href="javascript:show(8);">Concrete Methods</a></span><span class="tabEnd">&nbsp;</span></span></caption>
<tbody><tr>
<th class="colFirst" scope="col">Modifier and Type</th>
<th class="colLast" scope="col">Method and Description</th>
</tr>
<tr id="i0" class="altColor">
<td class="colFirst"><code>java.util.ArrayList&lt;java.lang.String&gt;</code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="../../verificator/verificators/Verificator.html#Verificate-verificator.Account-">Verificate</a></span>(verificator.Account&nbsp;account)</code>
<div class="block">Проверяет объект Account на корректность по правилам описанным в файле
 specification.xml</div>
</td>
</tr>
</tbody></table>
<ul class="blockList">
<li class="blockList"><a name="methods.inherited.from.class.java.lang.Object">
<!--   -->
</a>
<h3>Methods inherited from class&nbsp;java.lang.Object</h3>
<code>clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait</code></li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
<div class="details">
<ul class="blockList">
<li class="blockList">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<ul class="blockList">
<li class="blockList"><a name="constructor.detail">
<!--   -->
</a>
<h3>Constructor Detail</h3>
<a name="Verificator--">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>Verificator</h4>
<pre>public&nbsp;Verificator()
            throws javax.xml.parsers.ParserConfigurationException,
                   org.xml.sax.SAXException,
                   java.io.IOException,
                   verificator.verificators.SpecificationException</pre>
<div class="block">Создает экземпляр объекта и проверяет на корректность файл
 specification.xml</div>
<dl>
<dt><span class="throwsLabel">Throws:</span></dt>
<dd><code>SpecificationException-Если</code> - есть нарушение в требованиях к структуре файла
             specification.xml</dd>
<dd><code>ParserConfigurationException-if</code> - a DocumentBuilder cannot be created which satisfies the
             configuration requested.</dd>
<dd><code>SAXException-If</code> - any parse errors occur.</dd>
<dd><code>IOException-If</code> - any IO errors occur.</dd>
<dd><code>javax.xml.parsers.ParserConfigurationException</code></dd>
<dd><code>org.xml.sax.SAXException</code></dd>
<dd><code>java.io.IOException</code></dd>
<dd><code>verificator.verificators.SpecificationException</code></dd>
</dl>
</li>
</ul>
</li>
</ul>
<!-- ============ METHOD DETAIL ========== -->
<ul class="blockList">
<li class="blockList"><a name="method.detail">
<!--   -->
</a>
<h3>Method Detail</h3>
<a name="Verificate-verificator.Account-">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>Verificate</h4>
<pre>public&nbsp;java.util.ArrayList&lt;java.lang.String&gt;&nbsp;Verificate(verificator.Account&nbsp;account)</pre>
<div class="block">Проверяет объект Account на корректность по правилам описанным в файле
 specification.xml</div>
<dl>
<dt><span class="overrideSpecifyLabel">Specified by:</span></dt>
<dd><code>Verificate</code>&nbsp;in interface&nbsp;<code>verificator.verificators.IVerificator</code></dd>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>account</code> - проверяемый объект Account</dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dd>cписок найденых ошибок</dd>
</dl>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</div>