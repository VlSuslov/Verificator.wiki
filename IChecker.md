[[verificator.verificators.checkers]]
<div class="header">
<h2 title="Interface IVerificator" class="title">Interface IChecker</h2>
</div>
<div class="contentContainer">
<div class="description">
<ul class="blockList">
<li class="blockList">
<hr>
<br>
<pre>public interface <span class="typeNameLabel">IChecker</span></pre>
<div class="block">Интерфейс для проверки данных верификаторами аккаунтов конкретного типа</div>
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
<td class="colFirst"><code>java.util.ArrayList&lt;java.lang.String[]&gt;</code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="../../verificator/verificators/IVerificator.html#Verificate-verificator.Account-">check</a></span>(String data, int position, Element element, String fieldName)</td>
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
<a name="Verificate-verificator.Account-">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>check</h4>
<pre>java.util.ArrayList&lt;java.lang.String[]&gt;&nbsp;check(String data, int position, Element element, String fieldName) throws SpecificationException;</pre>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>data</code> -  проверяемое поле</dd>
<dd><code>position</code> -  номер проверяемого поля</dd>
<dd><code>element</code> -  объект с данными для проверки</dd>
<dd><code>fieldName</code> -   название проверяемого поля</dd>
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