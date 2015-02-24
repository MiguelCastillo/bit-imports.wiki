<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Class: Require](#class-require)
  - [
Require
](#require)
      - [new Require()](#new-require)
    - [Methods](#methods)
      - [require(name, ready, options) → {Promise|Module}](#requirename-ready-options-→-promise|module)
      - [require(name, ready, options) → {Promise|Module}](#requirename-ready-options-→-promise|module-1)
  - [
Require
](#require-1)
      - [new Require()](#new-require-1)
    - [Methods](#methods-1)
      - [require(name, ready, options) → {Promise|Module}](#requirename-ready-options-→-promise|module-2)
      - [require(name, ready, options) → {Promise|Module}](#requirename-ready-options-→-promise|module-3)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Require</h1>
<section>
<header>
<h2>
Require
</h2>
<div class="class-description"><p>Interface for <code>require</code> functionality</p></div>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Require"><span class="type-signature"></span>new Require<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/require.js">require.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/require.js#L5">lineno 5</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="require"><span class="type-signature"></span>require<span class="signature">(name, <span class="optional">ready</span>, <span class="optional">options</span>)</span><span class="type-signature"> &rarr; {Promise|Module}</span></h4>
</dt>
<dd>
<div class="description">
<p>Method that imports a module.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Argument</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>name</code></td>
<td class="type">
<span class="param-type">string</span>
|
<span class="param-type">Array.&lt;string></span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>Name or collection of module names to be loaded</p></td>
</tr>
<tr>
<td class="name"><code>ready</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Function called when module(s) are loaded</p></td>
</tr>
<tr>
<td class="name"><code>options</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Options used by the import interface.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/require.js">require.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/require.js#L21">lineno 21</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Promise</span>
|
<span class="param-type">Module</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="require"><span class="type-signature"></span>require<span class="signature">(name, <span class="optional">ready</span>, <span class="optional">options</span>)</span><span class="type-signature"> &rarr; {Promise|Module}</span></h4>
</dt>
<dd>
<div class="description">
<p>Method that imports a module.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Argument</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>name</code></td>
<td class="type">
<span class="param-type">string</span>
|
<span class="param-type">Array.&lt;string></span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>Name or collection of module names to be loaded</p></td>
</tr>
<tr>
<td class="name"><code>ready</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Function called when module(s) are loaded</p></td>
</tr>
<tr>
<td class="name"><code>options</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Options used by the import interface.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/require.js">require.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/require.js#L21">lineno 21</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Promise</span>
|
<span class="param-type">Module</span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
<section>
<header>
<h2>
Require
</h2>
<div class="class-description"><p>Interface for <code>require</code> functionality</p></div>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Require"><span class="type-signature"></span>new Require<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/require.js">require.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/require.js#L5">lineno 5</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="require"><span class="type-signature"></span>require<span class="signature">(name, <span class="optional">ready</span>, <span class="optional">options</span>)</span><span class="type-signature"> &rarr; {Promise|Module}</span></h4>
</dt>
<dd>
<div class="description">
<p>Method that imports a module.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Argument</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>name</code></td>
<td class="type">
<span class="param-type">string</span>
|
<span class="param-type">Array.&lt;string></span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>Name or collection of module names to be loaded</p></td>
</tr>
<tr>
<td class="name"><code>ready</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Function called when module(s) are loaded</p></td>
</tr>
<tr>
<td class="name"><code>options</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Options used by the import interface.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/require.js">require.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/require.js#L21">lineno 21</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Promise</span>
|
<span class="param-type">Module</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="require"><span class="type-signature"></span>require<span class="signature">(name, <span class="optional">ready</span>, <span class="optional">options</span>)</span><span class="type-signature"> &rarr; {Promise|Module}</span></h4>
</dt>
<dd>
<div class="description">
<p>Method that imports a module.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Argument</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>name</code></td>
<td class="type">
<span class="param-type">string</span>
|
<span class="param-type">Array.&lt;string></span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>Name or collection of module names to be loaded</p></td>
</tr>
<tr>
<td class="name"><code>ready</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Function called when module(s) are loaded</p></td>
</tr>
<tr>
<td class="name"><code>options</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Options used by the import interface.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/require.js">require.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/require.js#L21">lineno 21</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Promise</span>
|
<span class="param-type">Module</span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>