<div class="header">
<div class="subTitle">[[verificator.managers]]</div>
<h2 title="Interface IManager" class="title">Interface IManager</h2>
</div>
<div class="contentContainer">
<div class="description">
<ul class="blockList">
<li class="blockList">
<hr>
<br>
<pre>public interface <span class="typeNameLabel">IManager</span></pre>
<div class="block">Интерфейс модуля отвечающего за считывания данных аккаунтов из файла</div>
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
<td class="colFirst">[[Account]]</td>
<td class="colLast"><code><span class="memberNameLink"><a href="#CreateAccount-java.lang.String-">CreateAccount</a></span>(java.lang.String&nbsp;file)</code>&nbsp;</td>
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
<a name="CreateAccount-java.lang.String-">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>CreateAccount</h4>
Dictionary<String, ArrayList<String>> &nbsp;CreateAccount(java.lang.String&nbsp;file)
               throws java.io.IOException
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>file</code> - Путь к файлу в формате XLS содержащему требуемые данные</dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dd>Словарь из соответсвующих значений аккаунтов по каждому полю</dd>
<dt><span class="throwsLabel">Throws:</span></dt>
<dd><code>IOException</code>-если требуемое поле пусто</dd>
<dd><code>java.io.IOException</code></dd>
</dl>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</div>