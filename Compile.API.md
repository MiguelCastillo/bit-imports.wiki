<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Class: Compile](#class-compile)
  - [
Compile
](#compile)
      - [new Compile(fetcher, moduleMeta, parentMeta) → {function}](#new-compilefetcher-modulemeta-parentmeta-→-function)
    - [Methods](#methods)
      - [<inner> compile() → {Module}](#inner-compile-→-module)
      - [<inner> compile() → {Module}](#inner-compile-→-module-1)
      - [<private, inner> evaluate()](#private-inner-evaluate)
      - [<private, inner> evaluate()](#private-inner-evaluate-1)
  - [
Compile
](#compile-1)
      - [new Compile(fetcher, moduleMeta, parentMeta) → {function}](#new-compilefetcher-modulemeta-parentmeta-→-function-1)
    - [Methods](#methods-1)
      - [<inner> compile() → {Module}](#inner-compile-→-module-2)
      - [<inner> compile() → {Module}](#inner-compile-→-module-3)
      - [<private, inner> evaluate()](#private-inner-evaluate-2)
      - [<private, inner> evaluate()](#private-inner-evaluate-3)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Compile</h1>
<section>
<header>
<h2>
Compile
</h2>
<div class="class-description"><p>Factory to create <code>compile</code> method to be used by module meta objects to
compile themselves into module instances.</p></div>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Compile"><span class="type-signature"></span>new Compile<span class="signature">(fetcher, moduleMeta, parentMeta)</span><span class="type-signature"> &rarr; {function}</span></h4>
</dt>
<dd>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>fetcher</code></td>
<td class="type">
<span class="param-type"><a href="Fetcher.html">Fetcher</a></span>
</td>
<td class="description last"><p>Instance of fetcher that gives us access to the
importer/loader environment.</p></td>
</tr>
<tr>
<td class="name"><code>moduleMeta</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Module meta object to be compiled whe the
compile method is called.</p></td>
</tr>
<tr>
<td class="name"><code>parentMeta</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Parent module meta object to establish a
hierarchy of modules requesting other modules.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js">compile.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js#L16">lineno 16</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Method that compiles the module meta object passed in.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">function</span>
</dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="compile"><span class="type-signature">&lt;inner> </span>compile<span class="signature">()</span><span class="type-signature"> &rarr; {Module}</span></h4>
</dt>
<dd>
<div class="description">
<p>Method that executes a module meta object in order to generate a final Module product.
It does it by first evaluating the module meta source, then collecting any <code>AMD</code> define
calls, then figuring out what type of Module is created.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js">compile.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js#L48">lineno 48</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Module</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="compile"><span class="type-signature">&lt;inner> </span>compile<span class="signature">()</span><span class="type-signature"> &rarr; {Module}</span></h4>
</dt>
<dd>
<div class="description">
<p>Method that executes a module meta object in order to generate a final Module product.
It does it by first evaluating the module meta source, then collecting any <code>AMD</code> define
calls, then figuring out what type of Module is created.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js">compile.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js#L48">lineno 48</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Module</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="evaluate"><span class="type-signature">&lt;private, inner> </span>evaluate<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Method that evaluates the module meta source</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js">compile.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js#L24">lineno 24</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="evaluate"><span class="type-signature">&lt;private, inner> </span>evaluate<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Method that evaluates the module meta source</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js">compile.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js#L24">lineno 24</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
<section>
<header>
<h2>
Compile
</h2>
<div class="class-description"><p>Factory to create <code>compile</code> method to be used by module meta objects to
compile themselves into module instances.</p></div>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Compile"><span class="type-signature"></span>new Compile<span class="signature">(fetcher, moduleMeta, parentMeta)</span><span class="type-signature"> &rarr; {function}</span></h4>
</dt>
<dd>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>fetcher</code></td>
<td class="type">
<span class="param-type"><a href="Fetcher.html">Fetcher</a></span>
</td>
<td class="description last"><p>Instance of fetcher that gives us access to the
importer/loader environment.</p></td>
</tr>
<tr>
<td class="name"><code>moduleMeta</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Module meta object to be compiled whe the
compile method is called.</p></td>
</tr>
<tr>
<td class="name"><code>parentMeta</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Parent module meta object to establish a
hierarchy of modules requesting other modules.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js">compile.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js#L16">lineno 16</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Method that compiles the module meta object passed in.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">function</span>
</dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="compile"><span class="type-signature">&lt;inner> </span>compile<span class="signature">()</span><span class="type-signature"> &rarr; {Module}</span></h4>
</dt>
<dd>
<div class="description">
<p>Method that executes a module meta object in order to generate a final Module product.
It does it by first evaluating the module meta source, then collecting any <code>AMD</code> define
calls, then figuring out what type of Module is created.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js">compile.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js#L48">lineno 48</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Module</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="compile"><span class="type-signature">&lt;inner> </span>compile<span class="signature">()</span><span class="type-signature"> &rarr; {Module}</span></h4>
</dt>
<dd>
<div class="description">
<p>Method that executes a module meta object in order to generate a final Module product.
It does it by first evaluating the module meta source, then collecting any <code>AMD</code> define
calls, then figuring out what type of Module is created.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js">compile.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js#L48">lineno 48</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Module</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="evaluate"><span class="type-signature">&lt;private, inner> </span>evaluate<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Method that evaluates the module meta source</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js">compile.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js#L24">lineno 24</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="evaluate"><span class="type-signature">&lt;private, inner> </span>evaluate<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Method that evaluates the module meta source</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js">compile.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/compile.js#L24">lineno 24</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>