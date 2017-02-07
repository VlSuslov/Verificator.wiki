<div class="header">
<div class="subTitle">[[verificator.verificators.checkers]]</div>
<h2 title="Class ComplexChecker" class="title">Class ComplexChecker </h2>
</div>
<div class="contentContainer">
<ul class="inheritance">
<li>java.lang.Object</li>
<li>
<ul class="inheritance">
<li>verificator.verifications.checkers.ComplexChecker</li>
</ul>
</li>
</ul>
<div class="description">
<ul class="blockList">
<li class="blockList">
<dl>
<dt>All Implemented Interfaces:</dt>
<dd>[[IChecker]]</dd>
</dl>
<hr>
<br>
public class <span class="typeNameLabel">ComplexChecker</span>
extends java.lang.Object
implements [[IChecker]]
<div class="block"> класс для проверки  данных комплексного типа верификаторами аккаунтов данных </div>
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
<td class="colOne"><code><span class="memberNameLink"><a href="#XLSManager--">ComplexChecker</a></span>()</code>&nbsp;</td>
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
<td class="colFirst"><code>Dictionary<String, ArrayList<String[]></code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="#CreateAccount-java.lang.String-">check</a></span>(String data, int position, Element element, String fieldName)</code>
<div class="block">проверяет данные c помощью регулярных выражений</div>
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
<a name="XLSManager--">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>ComplexChecker</h4>
<pre>public&nbsp;ComplexChecker()</pre>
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
<a name="CreateAccount-java.lang.String-">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>CreateAccount</h4>
public&nbsp;java.util.ArrayList&lt;java.lang.String[]&gt;&nbsp;&nbsp;check(String data, int position, Element element, String fieldName)
<div class="block">проверяет данные c помощью регулярных выражений</div>
<dl>
<dt><span class="overrideSpecifyLabel">Specified by:</span></dt>
<dd><code><a href="#CreateAccount-java.lang.String-">check</a></code>&nbsp;in interface&nbsp;[[IChecker]]</dd>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>data</code> -  проверяемое поле</dd>
<dd><code>position</code> -  номер проверяемого поля</dd>
<dd><code>element</code> -  объект с данными для проверки</dd>
<dd><code>fieldName</code> -   название проверяемого поля</dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dd>cписок найденых ошибок</dd>
<dt><span class="returnLabel">Throws:</span></dt>
<dd>SpecificationException-Если
 есть нарушение в требованиях к структуре файла
 specification.xml</dd>

</dl>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</div>