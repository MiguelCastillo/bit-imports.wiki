<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Class: Define](#class-define)
  - [
Define
](#define)
      - [new Define()](#new-define)
    - [Methods](#methods)
      - [<private, static> adapters()](#private-static-adapters)
      - [<private, static> adapters()](#private-static-adapters-1)
      - [<private> _clearContext()](#private-_clearcontext)
      - [<private> _getContext()](#private-_getcontext)
      - [<private> _getContext()](#private-_getcontext-1)
      - [<private> _clearContext()](#private-_clearcontext-1)
      - [define()](#define)
      - [define()](#define-1)
      - [getDefinitions()](#getdefinitions)
      - [getDefinitions()](#getdefinitions-1)
  - [
Define
](#define-1)
      - [new Define()](#new-define-1)
    - [Methods](#methods-1)
      - [<private, static> adapters()](#private-static-adapters-2)
      - [<private, static> adapters()](#private-static-adapters-3)
      - [<private> _clearContext()](#private-_clearcontext-2)
      - [<private> _clearContext()](#private-_clearcontext-3)
      - [<private> _getContext()](#private-_getcontext-2)
      - [<private> _getContext()](#private-_getcontext-3)
      - [define()](#define-2)
      - [define()](#define-3)
      - [getDefinitions()](#getdefinitions-2)
      - [getDefinitions()](#getdefinitions-3)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Define</h1>
<section>
<header>
<h2>
Define
</h2>
<div class="class-description"><p>Interface for AMD modules <code>define</code>. It handles anonymous and named module definitions
with a variatery of <code>define</code> signatures.</p></div>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Define"><span class="type-signature"></span>new Define<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L6">lineno 6</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="adapters"><span class="type-signature">&lt;private, static> </span>adapters<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Adapter interfaces to define modules</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L94">lineno 94</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="adapters"><span class="type-signature">&lt;private, static> </span>adapters<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Adapter interfaces to define modules</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L94">lineno 94</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_clearContext"><span class="type-signature">&lt;private> </span>_clearContext<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Deletes and returns the current context.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L82">lineno 82</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_clearContext"><span class="type-signature">&lt;private> </span>_clearContext<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Deletes and returns the current context.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L82">lineno 82</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_getContext"><span class="type-signature">&lt;private> </span>_getContext<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Gets the current context.  If it does not exist, one is created.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L69">lineno 69</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_getContext"><span class="type-signature">&lt;private> </span>_getContext<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Gets the current context.  If it does not exist, one is created.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L69">lineno 69</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="define"><span class="type-signature"></span>define<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Defines a module to be loaded and consumed by other modules.  Two types of
modules come through here, named and anonymous.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L15">lineno 15</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="define"><span class="type-signature"></span>define<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Defines a module to be loaded and consumed by other modules.  Two types of
modules come through here, named and anonymous.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L15">lineno 15</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getDefinitions"><span class="type-signature"></span>getDefinitions<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Processes the current context making sure that any anonymous module definitions
are properly converted to named defintions when applicable.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L38">lineno 38</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getDefinitions"><span class="type-signature"></span>getDefinitions<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Processes the current context making sure that any anonymous module definitions
are properly converted to named defintions when applicable.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L38">lineno 38</a>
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
Define
</h2>
<div class="class-description"><p>Interface for AMD modules <code>define</code>. It handles anonymous and named module definitions
with a variatery of <code>define</code> signatures.</p></div>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Define"><span class="type-signature"></span>new Define<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L6">lineno 6</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="adapters"><span class="type-signature">&lt;private, static> </span>adapters<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Adapter interfaces to define modules</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L94">lineno 94</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="adapters"><span class="type-signature">&lt;private, static> </span>adapters<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Adapter interfaces to define modules</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L94">lineno 94</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_clearContext"><span class="type-signature">&lt;private> </span>_clearContext<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Deletes and returns the current context.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L82">lineno 82</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_clearContext"><span class="type-signature">&lt;private> </span>_clearContext<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Deletes and returns the current context.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L82">lineno 82</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_getContext"><span class="type-signature">&lt;private> </span>_getContext<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Gets the current context.  If it does not exist, one is created.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L69">lineno 69</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_getContext"><span class="type-signature">&lt;private> </span>_getContext<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Gets the current context.  If it does not exist, one is created.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L69">lineno 69</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="define"><span class="type-signature"></span>define<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Defines a module to be loaded and consumed by other modules.  Two types of
modules come through here, named and anonymous.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L15">lineno 15</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="define"><span class="type-signature"></span>define<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Defines a module to be loaded and consumed by other modules.  Two types of
modules come through here, named and anonymous.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L15">lineno 15</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getDefinitions"><span class="type-signature"></span>getDefinitions<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Processes the current context making sure that any anonymous module definitions
are properly converted to named defintions when applicable.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L38">lineno 38</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getDefinitions"><span class="type-signature"></span>getDefinitions<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Processes the current context making sure that any anonymous module definitions
are properly converted to named defintions when applicable.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js">define.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/master/define.js#L38">lineno 38</a>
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