<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Bitimports</h1>
<section>
<header>
<h2>
Bitimports
</h2>
<div class="class-description"><p>Bitimports is a facade that exposes an interface for module
management.</p></div>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Bitimports"><span class="type-signature"></span>new Bitimports<span class="signature">(options)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Bitimports is a facade that exposes an interface for module management.
It exposes methods like <code>require</code>, <code>define</code>, <code>import</code>, and <code>register</code> to
provide a comprehensive system for loading modules synchronously and
asynchronously in <code>AMD</code> and <code>CJS</code> module formats.</p>
<p>In the browser, the primary way of loading bit imports into the host
application is via script tag, in which case it is exported to the global
object as <code>Bitimports</code>. <code>Bitimports</code> is already a fully functioning instance
that you generally configure to teach it how your application is structured.
bit imports is <code>UMD</code> compliant, so feel free to load it via <code>AMD</code> or <code>CJS</code>.
The goal of the configuration step is to help you make your code simple and
readable when importing and exporting modules.</p>
</div>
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
<td class="name"><code>options</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Configuration settings to create bit imports
instance.
Please take a look over at <a href="https://github.com/MiguelCastillo/amd-resolver">amd resolver</a>
for details on the options.</p>
<h6>Properties</h6>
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
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Is the root URL that all modules are
relative to.</p></td>
</tr>
<tr>
<td class="name"><code>paths</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Is a map of module names to module locations
This really useful for setting up module names that are more legible and
easier to maintain.</p></td>
</tr>
<tr>
<td class="name"><code>transforms[]</code></td>
<td class="type">
<span class="param-type">Array.&lt;(string|function()|Object)></span>
</td>
<td class="description last"><p>Collection of
transforms to be applied to module meta sources.</p></td>
</tr>
<tr>
<td class="name"><code>transforms[]</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Transform to be loaded as a named
module.</p></td>
</tr>
<tr>
<td class="name"><code>transforms[]</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Anonymous transformation that
transforms module meta source.</p></td>
</tr>
<tr>
<td class="name"><code>transforms[]</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>More specific transform configuration
where either a name or handler function must be provided.</p>
<h6>Properties</h6>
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
<td class="name"><code>name</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>If item.handler isn't present,
then bit imports will load the transform as a module. Otherwise, it is
pretty much only used for logging purposes.</p></td>
</tr>
<tr>
<td class="name"><code>handler</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>If item.name isn't present,
then the handler is considered an anonymous transform, otherwise it is
considered a named transformed. Named transforms are very useful when
debugging because transforms' names are logged</p></td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js">bit-imports.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js#L70">lineno 70</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="AST"><span class="type-signature"></span>AST<span class="signature">(source, options)</span><span class="type-signature"> &rarr; {Object}</span></h4>
</dt>
<dd>
<div class="description">
<p>Convenience method to create an AST (Abstract Syntax Tree) from the input
source string. The ast is built with <a href="http://marijnhaverbeke.nl/acorn/">acorn</a>,
so please feel free to check it out for details on how it works and its
options.</p>
</div>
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
<td class="name"><code>source</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Source string to create the AST from.</p></td>
</tr>
<tr>
<td class="name"><code>options</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Configuration settings passed directly into acorn.
Please refer to <a href="http://marijnhaverbeke.nl/acorn/">acorn</a> for all
valid options.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js">bit-imports.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js#L233">lineno 233</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Object with built ast and a helper
function called walk, which is provider by acorn to help in the tree
traversal process.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Object</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="config"><span class="type-signature"></span>config<span class="signature">(<span class="optional">options</span>)</span><span class="type-signature"> &rarr; {<a href="Bitimports.html">Bitimports</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Method to configure an instance of bit imports.</p>
<p>config applies configuration settings to the particular instance of bit
imports. It will also create and return a new instance of bit imports with
the configuration settings passed in. The config method is generally your
primary way of configuring bit imports.</p>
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
<td class="name"><code>options</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Configuration settings used for creating the
instance of bit imports.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js">bit-imports.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js#L178">lineno 178</a>
</li>
</ul></dd>
<dt class="tag-see">See:</dt>
<dd class="tag-see">
<ul>
<li><p><a href="Bitimports.html"><code>imports settings</code></a> for more details.</p></li>
</ul>
</dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Instance of bit imports</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="Bitimports.html">Bitimports</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="define"><span class="type-signature"></span>define<span class="signature">(<span class="optional">name</span>, <span class="optional">dependencies</span>, factory)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Method to define a Module using AMD format, which can be dynamically
imported.</p>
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
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>is the name of the module to define. If no name
is present, then the last anonymous <code>define</code> is coerced to be the named
module definition. An anonymous module is one with no name.</p></td>
</tr>
<tr>
<td class="name"><code>dependencies</code></td>
<td class="type">
<span class="param-type">Array.&lt;string></span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>list of module names to be loaded
before the module definition is processed and executed (evaluated).</p></td>
</tr>
<tr>
<td class="name"><code>factory</code></td>
<td class="type">
<span class="param-type">*</span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>When factory is a function, it is called when the
module is executed (evaluated) to define the module code. Whatever is
returned from calling factory becomes the actual module code that's
returned when the module is imported.
When dependencies are defined, those are passed to factory as arguments.
If factory is not a function, then that is the actual module code that is
returned when the module is imported.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js">bit-imports.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js#L155">lineno 155</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="factory"><span class="type-signature"></span>factory<span class="signature">(options)</span><span class="type-signature"> &rarr; {<a href="Bitimports.html">Bitimports</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Method that creates bit import instances. Options is the same as
<a href="Bitimports.html#config"><code>config</code></a>, so please refer to that for details.</p>
</div>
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
<td class="name"><code>options</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Configuration settings used for creating the
instance of bit imports.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js">bit-imports.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js#L195">lineno 195</a>
</li>
</ul></dd>
<dt class="tag-see">See:</dt>
<dd class="tag-see">
<ul>
<li><p><a href="Bitimports.html"><code>imports settings</code></a> for more details.</p></li>
</ul>
</dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Instance of bit imports</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="Bitimports.html">Bitimports</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="import"><span class="type-signature"></span>import<span class="signature">(names)</span><span class="type-signature"> &rarr; {Promise}</span></h4>
</dt>
<dd>
<div class="description">
<p>Method to asynchronously load modules</p>
</div>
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
<td class="name"><code>names</code></td>
<td class="type">
<span class="param-type">string</span>
|
<span class="param-type">Array.&lt;string></span>
</td>
<td class="description last"><p>Module or list of modules names to
load. These names map back to the paths settings Bitimports was created
with.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js">bit-imports.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js#L92">lineno 92</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>That when resolved, all the imported modules are passed
back as arguments.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Promise</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="register"><span class="type-signature"></span>register<span class="signature">(name, deps, factory)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Method to define a module to be asynchronously loaded via the
<a href="Bitimports.html#import"><code>import</code></a> method</p>
</div>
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
<td class="name"><code>name</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Name of the module to register</p></td>
</tr>
<tr>
<td class="name"><code>deps</code></td>
<td class="type">
<span class="param-type">Array.&lt;string></span>
</td>
<td class="description last"><p>Collection of dependencies to be loaded and
passed into the factory callback method.</p></td>
</tr>
<tr>
<td class="name"><code>factory</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Function to be called in order to instantiate
(realize) the module</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js">bit-imports.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js#L107">lineno 107</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="require"><span class="type-signature"></span>require<span class="signature">(names, ready, options)</span><span class="type-signature"> &rarr; {Promise|Module}</span></h4>
</dt>
<dd>
<div class="description">
<p>Method to get modules.</p>
</div>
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
<td class="name"><code>names</code></td>
<td class="type">
<span class="param-type">string</span>
|
<span class="param-type">Array.&lt;string></span>
</td>
<td class="description last"><p>module name(s) to be loaded. When
array is provided, the ready callback is always called to get the
resulting modules.</p></td>
</tr>
<tr>
<td class="name"><code>ready</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Callback function, which is called when the
module(s) are loaded and ready for the application to consume.</p></td>
</tr>
<tr>
<td class="name"><code>options</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Configuration settings specific to the
<a href="Bitimports.html#require"><code>require</code></a> call. For example, you can specify a
<code>modules</code> map to tell bit imports to use those modules before loading
them from storage or cache.
This is particularly useful for unit tests where dependency injection of
mocked modules is needed.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js">bit-imports.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js#L133">lineno 133</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>When <code>require</code> is called with a single string and
the module has already been loaded, then the actual module is returned.
This is to follow <code>CJS</code> module format. If more than one module is
<code>require</code>d, then a Promise is returned that when resolved, all the
<code>require</code>d modules are passed in.</p>
</div>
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
<h4 class="name" id="transform"><span class="type-signature"></span>transform<span class="signature">(source)</span><span class="type-signature"> &rarr; {Promise}</span></h4>
</dt>
<dd>
<div class="description">
<p>Convenience method to run the input string through the transformation
workflow</p>
</div>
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
<td class="name"><code>source</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Source string to be processed by the transformation
workflow.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js">bit-imports.js</a>
<span>, </span>
<a href="https://github.com/MiguelCastillo/bit-imports/blob/docs/bit-imports.js#L209">lineno 209</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>That when resolved, the processed text is returned.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Promise</span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>