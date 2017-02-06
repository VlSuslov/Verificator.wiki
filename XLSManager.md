<div class="header">
<div class="subTitle">[[verificator.managers]]</div>
<h2 title="Class XLSManager" class="title">Class XLSManager</h2>
</div>
<div class="contentContainer">
<ul class="inheritance">
<li>java.lang.Object</li>
<li>
<ul class="inheritance">
<li>verificator.managers.XLSManager</li>
</ul>
</li>
</ul>
<div class="description">
<ul class="blockList">
<li class="blockList">
<dl>
<dt>All Implemented Interfaces:</dt>
<dd>[[IManager]]</dd>
</dl>
<hr>
<br>
public class <span class="typeNameLabel">XLSManager</span>
extends java.lang.Object
implements [[IManager]]
<div class="block"> Создает экземпляр словаря из соответсвующих значений аккаунтов по каждому полю из заданного файла</div>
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
<td class="colOne"><code><span class="memberNameLink"><a href="#XLSManager--">XLSManager</a></span>()</code>&nbsp;</td>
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
<td class="colFirst"><code>Dictionary<String, ArrayList<String>></code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="#CreateAccount-java.lang.String-">CreateAccount</a></span>(java.lang.String&nbsp;file)</code>
<div class="block">Создает экземпляр словаря из соответсвующих значений аккаунтов по каждому полю из заданного файла</div>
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
<h4>XLSManager</h4>
<pre>public&nbsp;XLSManager()</pre>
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
public&nbsp;[[Account]]&nbsp;CreateAccount(java.lang.String&nbsp;file)
                      throws java.io.IOException
<div class="block">Создает экземпляр словаря из соответсвующих значений аккаунтов по каждому полю из заданного файла</div>
<dl>
<dt><span class="overrideSpecifyLabel">Specified by:</span></dt>
<dd><code><a href="#CreateAccount-java.lang.String-">CreateAccount</a></code>&nbsp;in interface&nbsp;[[IManager]]</dd>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>file</code> - Путь к файлу в формате XLS содержащему требуемые данные</dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dd>Словарь из соответсвующих значений аккаунтов по каждому полю</dd>
<dt><span class="throwsLabel">Throws:</span></dt>
<dd><code>IOException</code> -если требуемое поле пусто</dd>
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