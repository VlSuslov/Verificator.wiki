<div class="header">
<div class="subTitle">[[verificator.similarity_checkers]]</div>
<h2 title="Interface ISimilarityChecker" class="title">Interface ISimilarityChecker</h2>
</div>
<div class="contentContainer">
<div class="description">
<ul class="blockList">
<li class="blockList">
<hr>
<br>
<pre>public interface <span class="typeNameLabel">ISimilarityChecker</span></pre>
<div class="block">Интерфейс модуля отвечающего за сравнение строк на схожесть</div>
</li>
</ul>
</div>
<div class="summary">
<ul class="blockList">
<li class="blockList">
<!-- ========== METHOD SUMMARY =========== -->
<ul class="blockList">
<li class="blockList"><a name="method.summary">
<!--   -->
</a>
<h3>Method Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Method Summary table, listing methods, and an explanation">
<caption><span id="t0" class="activeTableTab"><span>All Methods</span><span class="tabEnd">&nbsp;</span></span><span id="t2" class="tableTab"><span><a href="javascript:show(2);">Instance Methods</a></span><span class="tabEnd">&nbsp;</span></span><span id="t3" class="tableTab"><span><a href="javascript:show(4);">Abstract Methods</a></span><span class="tabEnd">&nbsp;</span></span></caption>
<tbody><tr>
<th class="colFirst" scope="col">Modifier and Type</th>
<th class="colLast" scope="col">Method and Description</th>
</tr>
<tr id="i0" class="altColor">
<td class="colFirst"><code>int</code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="#compare-java.lang.String-java.lang.String-">compare</a></span>(java.lang.String&nbsp;source,
       java.lang.String&nbsp;target)</code>
<div class="block">Находит показатель различия строк друг от друга</div>
</td>
</tr>
</tbody></table>
</li>
</ul>
</li>
</ul>
</div>
<div class="details">
<ul class="blockList">
<li class="blockList">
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
<pre>int&nbsp;compare(java.lang.String&nbsp;source,
            java.lang.String&nbsp;target)</pre>
<div class="block">Находит показатель различия строк друг от друга</div>
<dl>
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