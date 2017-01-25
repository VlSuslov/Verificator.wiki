<div class="header">
<div class="subTitle">[[verificator.similarity_checkers]]</div>
<h2 title="Class LevenshteinSimilarityChecker" class="title">Class LevenshteinSimilarityChecker</h2>
</div>
<div class="contentContainer">
<ul class="inheritance">
<li>java.lang.Object</li>
<li>
<ul class="inheritance">
<li>verificator.similarity_checkers.LevenshteinSimilarityChecker</li>
</ul>
</li>
</ul>
<div class="description">
<ul class="blockList">
<li class="blockList">
<dl>
<dt>All Implemented Interfaces:</dt>
<dd>verificator.similarity_checkers.ISimilarityChecker</dd>
</dl>
<hr>
<br>
<pre>public class <span class="typeNameLabel">LevenshteinSimilarityChecker</span>
extends java.lang.Object
implements verificator.similarity_checkers.ISimilarityChecker</pre>
<div class="block">Класс сравниващий строки на схожесть путем нахождения растояния Левенштейна</div>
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
<td class="colOne"><code><span class="memberNameLink"><a href="#LevenshteinSimilarityChecker--">LevenshteinSimilarityChecker</a></span>()</code>&nbsp;</td>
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
<td class="colFirst"><code>int</code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="#compare-java.lang.String-java.lang.String-">compare</a></span>(java.lang.String&nbsp;source,
       java.lang.String&nbsp;target)</code>
<div class="block">Находит растояние Левенштейна для двух строк</div>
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
<a name="LevenshteinSimilarityChecker--">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>LevenshteinSimilarityChecker</h4>
<pre>public&nbsp;LevenshteinSimilarityChecker()</pre>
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
<a name="compare-java.lang.String-java.lang.String-">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>compare</h4>
<pre>public&nbsp;int&nbsp;compare(java.lang.String&nbsp;source,
                   java.lang.String&nbsp;target)</pre>
<div class="block">Находит растояние Левенштейна для двух строк</div>
<dl>
<dt><span class="overrideSpecifyLabel">Specified by:</span></dt>
<dd><code>compare</code>&nbsp;in interface&nbsp;<code>verificator.similarity_checkers.ISimilarityChecker</code></dd>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>source</code> -  Строка с которой идет сравнение</dd>
<dd><code>target</code> -  Сравниваемая строка</dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dd>показатель различия строк</dd>
</dl>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</div>