<h2 id="rules"><a href="#rules">Rules</a></h2>
<ul>
<li>
<p><strong>Use 2 spaces</strong> for indentation.</p>
<p>eslint: <a href="http://eslint.org/docs/rules/indent"><code>indent</code></a></p>
<pre><code class="hljs language-js"><span class="function"><span class="keyword">function</span> <span class="title">hello</span> (<span class="params">name</span>) </span>{
  <span class="built_in">console</span>.log(<span class="string">'hi'</span>, name)
}
</code></pre>
</li>
<li>
<p><strong>Use single quotes for strings</strong> except to avoid escaping.</p>
<p>eslint: <a href="http://eslint.org/docs/rules/quotes"><code>quotes</code></a></p>
<pre><code class="hljs language-js"><span class="built_in">console</span>.log(<span class="string">'hello there'</span>)    <span class="comment">// ✓ ok</span>
<span class="built_in">console</span>.log(<span class="string">"hello there"</span>)    <span class="comment">// ✗ avoid</span>
<span class="built_in">console</span>.log(<span class="string">`hello there`</span>)    <span class="comment">// ✗ avoid</span>

$(<span class="string">"&#x3C;div class='box'>"</span>)        <span class="comment">// ✓ ok</span>
<span class="built_in">console</span>.log(<span class="string">`hello <span class="subst">${name}</span>`</span>)  <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No unused variables.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-unused-vars"><code>no-unused-vars</code></a></p>
<pre><code class="hljs language-js"><span class="function"><span class="keyword">function</span> <span class="title">myFunction</span> (<span class="params"></span>) </span>{
  <span class="keyword">var</span> result = something()   <span class="comment">// ✗ avoid</span>
}
</code></pre>
</li>
<li>
<p><strong>Add a space after keywords.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/keyword-spacing"><code>keyword-spacing</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">if</span> (condition) { ... }   <span class="comment">// ✓ ok</span>
<span class="function"><span class="title">if</span>(<span class="params">condition</span>)</span> { ... }    <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Add a space before a function declaration's parentheses.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/space-before-function-paren"><code>space-before-function-paren</code></a></p>
<pre><code class="hljs language-js"><span class="function"><span class="keyword">function</span> <span class="title">name</span> (<span class="params">arg</span>) </span>{ ... }   <span class="comment">// ✓ ok</span>
<span class="function"><span class="keyword">function</span> <span class="title">name</span>(<span class="params">arg</span>) </span>{ ... }    <span class="comment">// ✗ avoid</span>

run(<span class="function"><span class="keyword">function</span> (<span class="params"></span>) </span>{ ... })      <span class="comment">// ✓ ok</span>
run(<span class="function"><span class="keyword">function</span>(<span class="params"></span>) </span>{ ... })       <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Always use</strong> <code>===</code> instead of <code>==</code>.<br>
Exception: <code>obj == null</code> is allowed to check for <code>null || undefined</code>.</p>
<p>eslint: <a href="http://eslint.org/docs/rules/eqeqeq"><code>eqeqeq</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">if</span> (name === <span class="string">'John'</span>)   <span class="comment">// ✓ ok</span>
<span class="keyword">if</span> (name == <span class="string">'John'</span>)    <span class="comment">// ✗ avoid</span>
</code></pre>
<pre><code class="hljs language-js"><span class="keyword">if</span> (name !== <span class="string">'John'</span>)   <span class="comment">// ✓ ok</span>
<span class="keyword">if</span> (name != <span class="string">'John'</span>)    <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Infix operators</strong> must be spaced.</p>
<p>eslint: <a href="http://eslint.org/docs/rules/space-infix-ops"><code>space-infix-ops</code></a></p>
<pre><code class="hljs language-js"><span class="comment">// ✓ ok</span>
<span class="keyword">var</span> x = <span class="number">2</span>
<span class="keyword">var</span> message = <span class="string">'hello, '</span> + name + <span class="string">'!'</span>
</code></pre>
<pre><code class="hljs language-js"><span class="comment">// ✗ avoid</span>
<span class="keyword">var</span> x=<span class="number">2</span>
<span class="keyword">var</span> message = <span class="string">'hello, '</span>+name+<span class="string">'!'</span>
</code></pre>
</li>
<li>
<p><strong>Commas should have a space</strong> after them.</p>
<p>eslint: <a href="http://eslint.org/docs/rules/comma-spacing"><code>comma-spacing</code></a></p>
<pre><code class="hljs language-js"><span class="comment">// ✓ ok</span>
<span class="keyword">var</span> list = [<span class="number">1</span>, <span class="number">2</span>, <span class="number">3</span>, <span class="number">4</span>]
<span class="function"><span class="keyword">function</span> <span class="title">greet</span> (<span class="params">name, options</span>) </span>{ ... }
</code></pre>
<pre><code class="hljs language-js"><span class="comment">// ✗ avoid</span>
<span class="keyword">var</span> list = [<span class="number">1</span>,<span class="number">2</span>,<span class="number">3</span>,<span class="number">4</span>]
<span class="function"><span class="keyword">function</span> <span class="title">greet</span> (<span class="params">name,options</span>) </span>{ ... }
</code></pre>
</li>
<li>
<p><strong>Keep else statements</strong> on the same line as their curly braces.</p>
<p>eslint: <a href="http://eslint.org/docs/rules/brace-style"><code>brace-style</code></a></p>
<pre><code class="hljs language-js"><span class="comment">// ✓ ok</span>
<span class="keyword">if</span> (condition) {
  <span class="comment">// ...</span>
} <span class="keyword">else</span> {
  <span class="comment">// ...</span>
}
</code></pre>
<pre><code class="hljs language-js"><span class="comment">// ✗ avoid</span>
<span class="keyword">if</span> (condition) {
  <span class="comment">// ...</span>
}
<span class="keyword">else</span> {
  <span class="comment">// ...</span>
}
</code></pre>
</li>
<li>
<p><strong>For multi-line if statements,</strong> use curly braces.</p>
<p>eslint: <a href="http://eslint.org/docs/rules/curly"><code>curly</code></a></p>
<pre><code class="hljs language-js"><span class="comment">// ✓ ok</span>
<span class="keyword">if</span> (options.quiet !== <span class="literal">true</span>) <span class="built_in">console</span>.log(<span class="string">'done'</span>)
</code></pre>
<pre><code class="hljs language-js"><span class="comment">// ✓ ok</span>
<span class="keyword">if</span> (options.quiet !== <span class="literal">true</span>) {
  <span class="built_in">console</span>.log(<span class="string">'done'</span>)
}
</code></pre>
<pre><code class="hljs language-js"><span class="comment">// ✗ avoid</span>
<span class="keyword">if</span> (options.quiet !== <span class="literal">true</span>)
  <span class="built_in">console</span>.log(<span class="string">'done'</span>)
</code></pre>
</li>
<li>
<p><strong>Always handle the</strong> <code>err</code> function parameter.</p>
<p>eslint: <a href="http://eslint.org/docs/rules/handle-callback-err"><code>handle-callback-err</code></a></p>
<pre><code class="hljs language-js"><span class="comment">// ✓ ok</span>
run(<span class="function"><span class="keyword">function</span> (<span class="params">err</span>) </span>{
  <span class="keyword">if</span> (err) <span class="keyword">throw</span> err
  <span class="built_in">window</span>.alert(<span class="string">'done'</span>)
})
</code></pre>
<pre><code class="hljs language-js"><span class="comment">// ✗ avoid</span>
run(<span class="function"><span class="keyword">function</span> (<span class="params">err</span>) </span>{
  <span class="built_in">window</span>.alert(<span class="string">'done'</span>)
})
</code></pre>
</li>
<li>
<p><strong>Declare browser globals</strong> with a <code>/* global */</code> comment.<br>
Exceptions are: <code>window</code>, <code>document</code>, and <code>navigator</code>.<br>
Prevents accidental use of poorly-named browser globals like <code>open</code>, <code>length</code>,
<code>event</code>, and <code>name</code>.</p>
<pre><code class="hljs language-js"><span class="comment">/* global alert, prompt */</span>

alert(<span class="string">'hi'</span>)
prompt(<span class="string">'ok?'</span>)
</code></pre>
<p>Explicitly referencing the function or property on <code>window</code> is okay too, though
such code will not run in a Worker which uses <code>self</code> instead of <code>window</code>.</p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-undef"><code>no-undef</code></a></p>
<pre><code class="hljs language-js"><span class="built_in">window</span>.alert(<span class="string">'hi'</span>)   <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Multiple blank lines not allowed.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-multiple-empty-lines"><code>no-multiple-empty-lines</code></a></p>
<pre><code class="hljs language-js"><span class="comment">// ✓ ok</span>
<span class="keyword">var</span> value = <span class="string">'hello world'</span>
<span class="built_in">console</span>.log(value)
</code></pre>
<pre><code class="hljs language-js"><span class="comment">// ✗ avoid</span>
<span class="keyword">var</span> value = <span class="string">'hello world'</span>
<span class="comment">// blank line</span>
<span class="comment">// blank line</span>
<span class="built_in">console</span>.log(value)
</code></pre>
</li>
<li>
<p><strong>For the ternary operator</strong> in a multi-line setting, place <code>?</code> and <code>:</code> on their own lines.</p>
<p>eslint: <a href="http://eslint.org/docs/rules/operator-linebreak"><code>operator-linebreak</code></a></p>
<pre><code class="hljs language-js"><span class="comment">// ✓ ok</span>
<span class="keyword">var</span> location = env.development ? <span class="string">'localhost'</span> : <span class="string">'www.api.com'</span>

<span class="comment">// ✓ ok</span>
<span class="keyword">var</span> location = env.development
  ? <span class="string">'localhost'</span>
  : <span class="string">'www.api.com'</span>

<span class="comment">// ✗ avoid</span>
<span class="keyword">var</span> location = env.development ?
  <span class="string">'localhost'</span> :
  <span class="string">'www.api.com'</span>
</code></pre>
</li>
<li>
<p><strong>For var declarations,</strong> write each declaration in its own statement.</p>
<p>eslint: <a href="http://eslint.org/docs/rules/one-var"><code>one-var</code></a></p>
<pre><code class="hljs language-js"><span class="comment">// ✓ ok</span>
<span class="keyword">var</span> silent = <span class="literal">true</span>
<span class="keyword">var</span> verbose = <span class="literal">true</span>

<span class="comment">// ✗ avoid</span>
<span class="keyword">var</span> silent = <span class="literal">true</span>, verbose = <span class="literal">true</span>

<span class="comment">// ✗ avoid</span>
<span class="keyword">var</span> silent = <span class="literal">true</span>,
    verbose = <span class="literal">true</span>
</code></pre>
</li>
<li>
<p><strong>Wrap conditional assignments</strong> with additional parentheses. This makes it clear that the expression is intentionally an assignment (<code>=</code>) rather than a typo for equality (<code>===</code>).</p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-cond-assign"><code>no-cond-assign</code></a></p>
<pre><code class="hljs language-js"><span class="comment">// ✓ ok</span>
<span class="keyword">while</span> ((m = text.match(expr))) {
  <span class="comment">// ...</span>
}

<span class="comment">// ✗ avoid</span>
<span class="keyword">while</span> (m = text.match(expr)) {
  <span class="comment">// ...</span>
}
</code></pre>
</li>
<li>
<p><strong>Add spaces inside single line blocks.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/block-spacing"><code>block-spacing</code></a></p>
<pre><code class="hljs language-js">  <span class="function"><span class="keyword">function</span> <span class="title">foo</span> (<span class="params"></span>) </span>{<span class="keyword">return</span> <span class="literal">true</span>}    <span class="comment">// ✗ avoid</span>
  <span class="function"><span class="keyword">function</span> <span class="title">foo</span> (<span class="params"></span>) </span>{ <span class="keyword">return</span> <span class="literal">true</span> }  <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Use camelcase when naming variables and functions.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/camelcase"><code>camelcase</code></a></p>
<pre><code class="hljs language-js">  <span class="function"><span class="keyword">function</span> <span class="title">my_function</span> (<span class="params"></span>) </span>{ }    <span class="comment">// ✗ avoid</span>
  <span class="function"><span class="keyword">function</span> <span class="title">myFunction</span> (<span class="params"></span>) </span>{ }     <span class="comment">// ✓ ok</span>

  <span class="keyword">var</span> my_var = <span class="string">'hello'</span>           <span class="comment">// ✗ avoid</span>
  <span class="keyword">var</span> myVar = <span class="string">'hello'</span>            <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Trailing commas not allowed.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/comma-dangle"><code>comma-dangle</code></a></p>
<pre><code class="hljs language-js">  <span class="keyword">var</span> obj = {
    <span class="attr">message</span>: <span class="string">'hello'</span>,   <span class="comment">// ✗ avoid</span>
  }
</code></pre>
</li>
<li>
<p><strong>Commas must be placed at the end of the current line.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/comma-style"><code>comma-style</code></a></p>
<pre><code class="hljs language-js">  <span class="keyword">var</span> obj = {
    <span class="attr">foo</span>: <span class="string">'foo'</span>
    ,<span class="attr">bar</span>: <span class="string">'bar'</span>   <span class="comment">// ✗ avoid</span>
  }

  <span class="keyword">var</span> obj = {
    <span class="attr">foo</span>: <span class="string">'foo'</span>,
    <span class="attr">bar</span>: <span class="string">'bar'</span>   <span class="comment">// ✓ ok</span>
  }
</code></pre>
</li>
<li>
<p><strong>Dot should be on the same line as property.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/dot-location"><code>dot-location</code></a></p>
<pre><code class="hljs language-js">  <span class="built_in">console</span>.
    log(<span class="string">'hello'</span>)  <span class="comment">// ✗ avoid</span>

  <span class="built_in">console</span>
    .log(<span class="string">'hello'</span>) <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Files must end with a newline.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/eol-last"><code>eol-last</code></a></p>
</li>
<li>
<p><strong>No space between function identifiers and their invocations.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/func-call-spacing"><code>func-call-spacing</code></a></p>
<pre><code class="hljs language-js"><span class="built_in">console</span>.log (<span class="string">'hello'</span>) <span class="comment">// ✗ avoid</span>
<span class="built_in">console</span>.log(<span class="string">'hello'</span>)  <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Add space between colon and value in key value pairs.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/key-spacing"><code>key-spacing</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">var</span> obj = { <span class="string">'key'</span> : <span class="string">'value'</span> }    <span class="comment">// ✗ avoid</span>
<span class="keyword">var</span> obj = { <span class="string">'key'</span> :<span class="string">'value'</span> }     <span class="comment">// ✗ avoid</span>
<span class="keyword">var</span> obj = { <span class="string">'key'</span>:<span class="string">'value'</span> }      <span class="comment">// ✗ avoid</span>
<span class="keyword">var</span> obj = { <span class="string">'key'</span>: <span class="string">'value'</span> }     <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Constructor names must begin with a capital letter.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/new-cap"><code>new-cap</code></a></p>
<pre><code class="hljs language-js"><span class="function"><span class="keyword">function</span> <span class="title">animal</span> (<span class="params"></span>) </span>{}
<span class="keyword">var</span> dog = <span class="keyword">new</span> animal()    <span class="comment">// ✗ avoid</span>

<span class="function"><span class="keyword">function</span> <span class="title">Animal</span> (<span class="params"></span>) </span>{}
<span class="keyword">var</span> dog = <span class="keyword">new</span> Animal()    <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Constructor with no arguments must be invoked with parentheses.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/new-parens"><code>new-parens</code></a></p>
<pre><code class="hljs language-js"><span class="function"><span class="keyword">function</span> <span class="title">Animal</span> (<span class="params"></span>) </span>{}
<span class="keyword">var</span> dog = <span class="keyword">new</span> Animal    <span class="comment">// ✗ avoid</span>
<span class="keyword">var</span> dog = <span class="keyword">new</span> Animal()  <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Objects must contain a getter when a setter is defined.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/accessor-pairs"><code>accessor-pairs</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">var</span> person = {
  set name (value) {    <span class="comment">// ✗ avoid</span>
    <span class="built_in">this</span>._name = value
  }
}

<span class="keyword">var</span> person = {
  set name (value) {
    <span class="built_in">this</span>._name = value
  },
  get name () {         <span class="comment">// ✓ ok</span>
    <span class="keyword">return</span> <span class="built_in">this</span>._name
  }
}
</code></pre>
</li>
<li>
<p><strong>Constructors of derived classes must call <code>super</code>.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/constructor-super"><code>constructor-super</code></a></p>
<pre><code class="hljs language-js"><span class="class"><span class="keyword">class</span> <span class="title">Dog</span> </span>{
  <span class="title">constructor</span> (<span class="params"></span>) {
    <span class="built_in">super</span>()             <span class="comment">// ✗ avoid</span>
    <span class="built_in">this</span>.legs = <span class="number">4</span>
  }
}

<span class="class"><span class="keyword">class</span> <span class="title">Dog</span> <span class="keyword">extends</span> <span class="title">Animal</span> </span>{
  <span class="title">constructor</span> (<span class="params"></span>) {      <span class="comment">// ✗ avoid</span>
    <span class="built_in">this</span>.legs = <span class="number">4</span>
  }
}

<span class="class"><span class="keyword">class</span> <span class="title">Dog</span> <span class="keyword">extends</span> <span class="title">Animal</span> </span>{
  <span class="title">constructor</span> (<span class="params"></span>) {
    <span class="built_in">super</span>()             <span class="comment">// ✓ ok</span>
    <span class="built_in">this</span>.legs = <span class="number">4</span>
  }
}
</code></pre>
</li>
<li>
<p><strong>Use array literals instead of array constructors.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-array-constructor"><code>no-array-constructor</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">var</span> nums = <span class="keyword">new</span> <span class="built_in">Array</span>(<span class="number">1</span>, <span class="number">2</span>, <span class="number">3</span>)   <span class="comment">// ✗ avoid</span>
<span class="keyword">var</span> nums = [<span class="number">1</span>, <span class="number">2</span>, <span class="number">3</span>]            <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Avoid using <code>arguments.callee</code> and <code>arguments.caller</code>.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-caller"><code>no-caller</code></a></p>
<pre><code class="hljs language-js"><span class="function"><span class="keyword">function</span> <span class="title">foo</span> (<span class="params">n</span>) </span>{
  <span class="keyword">if</span> (n &#x3C;= <span class="number">0</span>) <span class="keyword">return</span>

  <span class="built_in">arguments</span>.callee(n - <span class="number">1</span>)   <span class="comment">// ✗ avoid</span>
}

<span class="function"><span class="keyword">function</span> <span class="title">foo</span> (<span class="params">n</span>) </span>{
  <span class="keyword">if</span> (n &#x3C;= <span class="number">0</span>) <span class="keyword">return</span>

  foo(n - <span class="number">1</span>)                <span class="comment">// ✓ ok</span>
}
</code></pre>
</li>
<li>
<p><strong>Avoid modifying variables of class declarations.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-class-assign"><code>no-class-assign</code></a></p>
<pre><code class="hljs language-js"><span class="class"><span class="keyword">class</span> <span class="title">Dog</span> </span>{}
Dog = <span class="string">'Fido'</span>    <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Avoid modifying variables declared using <code>const</code>.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-const-assign"><code>no-const-assign</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> score = <span class="number">100</span>
score = <span class="number">125</span>       <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Avoid using constant expressions in conditions (except loops).</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-constant-condition"><code>no-constant-condition</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">if</span> (<span class="literal">false</span>) {    <span class="comment">// ✗ avoid</span>
  <span class="comment">// ...</span>
}

<span class="keyword">if</span> (x === <span class="number">0</span>) {  <span class="comment">// ✓ ok</span>
  <span class="comment">// ...</span>
}

<span class="keyword">while</span> (<span class="literal">true</span>) {  <span class="comment">// ✓ ok</span>
  <span class="comment">// ...</span>
}
</code></pre>
</li>
<li>
<p><strong>No control characters in regular expressions.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-control-regex"><code>no-control-regex</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">var</span> pattern = <span class="regexp">/\x1f/</span>    <span class="comment">// ✗ avoid</span>
<span class="keyword">var</span> pattern = <span class="regexp">/\x20/</span>    <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No <code>debugger</code> statements.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-debugger"><code>no-debugger</code></a></p>
<pre><code class="hljs language-js"><span class="function"><span class="keyword">function</span> <span class="title">sum</span> (<span class="params">a, b</span>) </span>{
  <span class="keyword">debugger</span>      <span class="comment">// ✗ avoid</span>
  <span class="keyword">return</span> a + b
}
</code></pre>
</li>
<li>
<p><strong>No <code>delete</code> operator on variables.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-delete-var"><code>no-delete-var</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">var</span> name
<span class="keyword">delete</span> name     <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>No duplicate arguments in function definitions.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-dupe-args"><code>no-dupe-args</code></a></p>
<pre><code class="hljs language-js"><span class="function"><span class="keyword">function</span> <span class="title">sum</span> (<span class="params">a, b, a</span>) </span>{  <span class="comment">// ✗ avoid</span>
  <span class="comment">// ...</span>
}

<span class="function"><span class="keyword">function</span> <span class="title">sum</span> (<span class="params">a, b, c</span>) </span>{  <span class="comment">// ✓ ok</span>
  <span class="comment">// ...</span>
}
</code></pre>
</li>
<li>
<p><strong>No duplicate name in class members.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-dupe-class-members"><code>no-dupe-class-members</code></a></p>
<pre><code class="hljs language-js"><span class="class"><span class="keyword">class</span> <span class="title">Dog</span> </span>{
  bark () {}
  bark () {}    <span class="comment">// ✗ avoid</span>
}
</code></pre>
</li>
<li>
<p><strong>No duplicate keys in object literals.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-dupe-keys"><code>no-dupe-keys</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">var</span> user = {
  <span class="attr">name</span>: <span class="string">'Jane Doe'</span>,
  <span class="attr">name</span>: <span class="string">'John Doe'</span>    <span class="comment">// ✗ avoid</span>
}
</code></pre>
</li>
<li>
<p><strong>No duplicate <code>case</code> labels in <code>switch</code> statements.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-duplicate-case"><code>no-duplicate-case</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">switch</span> (id) {
  <span class="keyword">case</span> <span class="number">1</span>:
    <span class="comment">// ...</span>
  <span class="keyword">case</span> <span class="number">1</span>:     <span class="comment">// ✗ avoid</span>
}
</code></pre>
</li>
<li>
<p><strong>Use a single import statement per module.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-duplicate-imports"><code>no-duplicate-imports</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">import</span> { myFunc1 } <span class="keyword">from</span> <span class="string">'module'</span>
<span class="keyword">import</span> { myFunc2 } <span class="keyword">from</span> <span class="string">'module'</span>          <span class="comment">// ✗ avoid</span>

<span class="keyword">import</span> { myFunc1, myFunc2 } <span class="keyword">from</span> <span class="string">'module'</span> <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No empty character classes in regular expressions.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-empty-character-class"><code>no-empty-character-class</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> myRegex = <span class="regexp">/^abc[]/</span>      <span class="comment">// ✗ avoid</span>
<span class="keyword">const</span> myRegex = <span class="regexp">/^abc[a-z]/</span>   <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No empty destructuring patterns.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-empty-pattern"><code>no-empty-pattern</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> { <span class="attr">a</span>: {} } = foo         <span class="comment">// ✗ avoid</span>
<span class="keyword">const</span> { <span class="attr">a</span>: { b } } = foo      <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No using <code>eval()</code>.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-eval"><code>no-eval</code></a></p>
<pre><code class="hljs language-js"><span class="built_in">eval</span>( <span class="string">"var result = user."</span> + propName ) <span class="comment">// ✗ avoid</span>
<span class="keyword">var</span> result = user[propName]             <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No reassigning exceptions in <code>catch</code> clauses.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-ex-assign"><code>no-ex-assign</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">try</span> {
  <span class="comment">// ...</span>
} <span class="keyword">catch</span> (e) {
  e = <span class="string">'new value'</span>             <span class="comment">// ✗ avoid</span>
}

<span class="keyword">try</span> {
  <span class="comment">// ...</span>
} <span class="keyword">catch</span> (e) {
  <span class="keyword">const</span> newVal = <span class="string">'new value'</span>  <span class="comment">// ✓ ok</span>
}
</code></pre>
</li>
<li>
<p><strong>No extending native objects.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-extend-native"><code>no-extend-native</code></a></p>
<pre><code class="hljs language-js"><span class="built_in">Object</span>.prototype.age = <span class="number">21</span>     <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Avoid unnecessary function binding.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-extra-bind"><code>no-extra-bind</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> name = <span class="function"><span class="keyword">function</span> (<span class="params"></span>) </span>{
  getName()
}.bind(user)    <span class="comment">// ✗ avoid</span>

<span class="keyword">const</span> name = <span class="function"><span class="keyword">function</span> (<span class="params"></span>) </span>{
  <span class="built_in">this</span>.getName()
}.bind(user)    <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Avoid unnecessary boolean casts.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-extra-boolean-cast"><code>no-extra-boolean-cast</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> result = <span class="literal">true</span>
<span class="keyword">if</span> (!!result) {   <span class="comment">// ✗ avoid</span>
  <span class="comment">// ...</span>
}

<span class="keyword">const</span> result = <span class="literal">true</span>
<span class="keyword">if</span> (result) {     <span class="comment">// ✓ ok</span>
  <span class="comment">// ...</span>
}
</code></pre>
</li>
<li>
<p><strong>No unnecessary parentheses around function expressions.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-extra-parens"><code>no-extra-parens</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> myFunc = (<span class="function"><span class="keyword">function</span> (<span class="params"></span>) </span>{ })   <span class="comment">// ✗ avoid</span>
<span class="keyword">const</span> myFunc = <span class="function"><span class="keyword">function</span> (<span class="params"></span>) </span>{ }     <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Use <code>break</code> to prevent fallthrough in <code>switch</code> cases.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-fallthrough"><code>no-fallthrough</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">switch</span> (filter) {
  <span class="keyword">case</span> <span class="number">1</span>:
    doSomething()    <span class="comment">// ✗ avoid</span>
  <span class="keyword">case</span> <span class="number">2</span>:
    doSomethingElse()
}

<span class="keyword">switch</span> (filter) {
  <span class="keyword">case</span> <span class="number">1</span>:
    doSomething()
    <span class="keyword">break</span>           <span class="comment">// ✓ ok</span>
  <span class="keyword">case</span> <span class="number">2</span>:
    doSomethingElse()
}

<span class="keyword">switch</span> (filter) {
  <span class="keyword">case</span> <span class="number">1</span>:
    doSomething()
    <span class="comment">// fallthrough  // ✓ ok</span>
  <span class="keyword">case</span> <span class="number">2</span>:
    doSomethingElse()
}
</code></pre>
</li>
<li>
<p><strong>No floating decimals.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-floating-decimal"><code>no-floating-decimal</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> discount = <span class="number">.5</span>      <span class="comment">// ✗ avoid</span>
<span class="keyword">const</span> discount = <span class="number">0.5</span>     <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Avoid reassigning function declarations.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-func-assign"><code>no-func-assign</code></a></p>
<pre><code class="hljs language-js"><span class="function"><span class="keyword">function</span> <span class="title">myFunc</span> (<span class="params"></span>) </span>{ }
myFunc = myOtherFunc    <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>No reassigning read-only global variables.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-global-assign"><code>no-global-assign</code></a></p>
<pre><code class="hljs language-js"><span class="built_in">window</span> = {}     <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>No implied <code>eval()</code>.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-implied-eval"><code>no-implied-eval</code></a></p>
<pre><code class="hljs language-js"><span class="built_in">setTimeout</span>(<span class="string">"alert('Hello world')"</span>)                   <span class="comment">// ✗ avoid</span>
<span class="built_in">setTimeout</span>(<span class="function"><span class="keyword">function</span> (<span class="params"></span>) </span>{ alert(<span class="string">'Hello world'</span>) })     <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No function declarations in nested blocks.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-inner-declarations"><code>no-inner-declarations</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">if</span> (authenticated) {
  <span class="function"><span class="keyword">function</span> <span class="title">setAuthUser</span> (<span class="params"></span>) </span>{}    <span class="comment">// ✗ avoid</span>
}
</code></pre>
</li>
<li>
<p><strong>No invalid regular expression strings in  <code>RegExp</code> constructors.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-invalid-regexp"><code>no-invalid-regexp</code></a></p>
<pre><code class="hljs language-js"><span class="built_in">RegExp</span>(<span class="string">'[a-z'</span>)    <span class="comment">// ✗ avoid</span>
<span class="built_in">RegExp</span>(<span class="string">'[a-z]'</span>)   <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No irregular whitespace.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-irregular-whitespace"><code>no-irregular-whitespace</code></a></p>
<pre><code class="hljs language-js"><span class="function"><span class="keyword">function</span> <span class="title">myFunc</span> (<span class="params"></span>) /*&#x3C;<span class="title">NBSP</span>>*/</span>{}   <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>No using <code>__iterator__</code>.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-iterator"><code>no-iterator</code></a></p>
<pre><code class="hljs language-js">Foo.prototype.__iterator__ = <span class="function"><span class="keyword">function</span> (<span class="params"></span>) </span>{}   <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>No labels that share a name with an in scope variable.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-label-var"><code>no-label-var</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">var</span> score = <span class="number">100</span>
<span class="function"><span class="keyword">function</span> <span class="title">game</span> (<span class="params"></span>) </span>{
  <span class="attr">score</span>: <span class="keyword">while</span> (<span class="literal">true</span>) {      <span class="comment">// ✗ avoid</span>
    score -= <span class="number">10</span>
    <span class="keyword">if</span> (score > <span class="number">0</span>) <span class="keyword">continue</span> score
    <span class="keyword">break</span>
  }
}
</code></pre>
</li>
<li>
<p><strong>No label statements.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-labels"><code>no-labels</code></a></p>
<pre><code class="hljs language-js">label:
  <span class="keyword">while</span> (<span class="literal">true</span>) {
    <span class="keyword">break</span> label     <span class="comment">// ✗ avoid</span>
  }
</code></pre>
</li>
<li>
<p><strong>No unnecessary nested blocks.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-lone-blocks"><code>no-lone-blocks</code></a></p>
<pre><code class="hljs language-js"><span class="function"><span class="keyword">function</span> <span class="title">myFunc</span> (<span class="params"></span>) </span>{
  {                   <span class="comment">// ✗ avoid</span>
    myOtherFunc()
  }
}

<span class="function"><span class="keyword">function</span> <span class="title">myFunc</span> (<span class="params"></span>) </span>{
  myOtherFunc()       <span class="comment">// ✓ ok</span>
}
</code></pre>
</li>
<li>
<p><strong>Avoid mixing spaces and tabs for indentation.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-mixed-spaces-and-tabs"><code>no-mixed-spaces-and-tabs</code></a></p>
</li>
<li>
<p><strong>Do not use multiple spaces except for indentation.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-multi-spaces"><code>no-multi-spaces</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> id =    <span class="number">1234</span>    <span class="comment">// ✗ avoid</span>
<span class="keyword">const</span> id = <span class="number">1234</span>       <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No multiline strings.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-multi-str"><code>no-multi-str</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> message = <span class="string">'Hello \
                 world'</span>     <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>No <code>new</code> without assigning object to a variable.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-new"><code>no-new</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">new</span> Character()                     <span class="comment">// ✗ avoid</span>
<span class="keyword">const</span> character = <span class="keyword">new</span> Character()   <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No using the <code>Function</code> constructor.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-new-func"><code>no-new-func</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">var</span> sum = <span class="keyword">new</span> <span class="built_in">Function</span>(<span class="string">'a'</span>, <span class="string">'b'</span>, <span class="string">'return a + b'</span>)    <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>No using the <code>Object</code> constructor.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-new-object"><code>no-new-object</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">let</span> config = <span class="keyword">new</span> <span class="built_in">Object</span>()   <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>No using <code>new require</code>.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-new-require"><code>no-new-require</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> myModule = <span class="keyword">new</span> <span class="built_in">require</span>(<span class="string">'my-module'</span>)    <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>No using the <code>Symbol</code> constructor.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-new-symbol"><code>no-new-symbol</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> foo = <span class="keyword">new</span> <span class="built_in">Symbol</span>(<span class="string">'foo'</span>)   <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>No using primitive wrapper instances.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-new-wrappers"><code>no-new-wrappers</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> message = <span class="keyword">new</span> <span class="built_in">String</span>(<span class="string">'hello'</span>)   <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>No calling global object properties as functions.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-obj-calls"><code>no-obj-calls</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> math = <span class="built_in">Math</span>()   <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>No octal literals.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-octal"><code>no-octal</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> octal = <span class="number">0</span>42         <span class="comment">// ✗ avoid</span>
<span class="keyword">const</span> decimal = <span class="number">34</span>        <span class="comment">// ✓ ok</span>
<span class="keyword">const</span> octalString = <span class="string">'042'</span> <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No octal escape sequences in string literals.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-octal-escape"><code>no-octal-escape</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> copyright = <span class="string">'Copyright \251'</span>  <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Avoid string concatenation when using <code>__dirname</code> and <code>__filename</code>.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-path-concat"><code>no-path-concat</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> pathToFile = __dirname + <span class="string">'/app.js'</span>            <span class="comment">// ✗ avoid</span>
<span class="keyword">const</span> pathToFile = path.join(__dirname, <span class="string">'app.js'</span>)   <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Avoid using <code>__proto__</code>.</strong> Use <code>getPrototypeOf</code> instead.</p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-proto"><code>no-proto</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> foo = obj.__proto__               <span class="comment">// ✗ avoid</span>
<span class="keyword">const</span> foo = <span class="built_in">Object</span>.getPrototypeOf(obj)  <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No redeclaring variables.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-redeclare"><code>no-redeclare</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">let</span> name = <span class="string">'John'</span>
<span class="keyword">let</span> name = <span class="string">'Jane'</span>     <span class="comment">// ✗ avoid</span>

<span class="keyword">let</span> name = <span class="string">'John'</span>
name = <span class="string">'Jane'</span>         <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Avoid multiple spaces in regular expression literals.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-regex-spaces"><code>no-regex-spaces</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> regexp = <span class="regexp">/test   value/</span>   <span class="comment">// ✗ avoid</span>

<span class="keyword">const</span> regexp = <span class="regexp">/test {3}value/</span>  <span class="comment">// ✓ ok</span>
<span class="keyword">const</span> regexp = <span class="regexp">/test value/</span>     <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Assignments in return statements must be surrounded by parentheses.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-return-assign"><code>no-return-assign</code></a></p>
<pre><code class="hljs language-js"><span class="function"><span class="keyword">function</span> <span class="title">sum</span> (<span class="params">a, b</span>) </span>{
  <span class="keyword">return</span> result = a + b     <span class="comment">// ✗ avoid</span>
}

<span class="function"><span class="keyword">function</span> <span class="title">sum</span> (<span class="params">a, b</span>) </span>{
  <span class="keyword">return</span> (result = a + b)   <span class="comment">// ✓ ok</span>
}
</code></pre>
</li>
<li>
<p><strong>Avoid assigning a variable to itself</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-self-assign"><code>no-self-assign</code></a></p>
<pre><code class="hljs language-js">name = name   <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Avoid comparing a variable to itself.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-self-compare"><code>no-self-compare</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">if</span> (score === score) {}   <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Avoid using the comma operator.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-sequences"><code>no-sequences</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">if</span> (doSomething(), !!test) {}   <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Restricted names should not be shadowed.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-shadow-restricted-names"><code>no-shadow-restricted-names</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">let</span> <span class="literal">undefined</span> = <span class="string">'value'</span>     <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Sparse arrays are not allowed.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-sparse-arrays"><code>no-sparse-arrays</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">let</span> fruits = [<span class="string">'apple'</span>,, <span class="string">'orange'</span>]       <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Tabs should not be used</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-tabs"><code>no-tabs</code></a></p>
</li>
<li>
<p><strong>Regular strings must not contain template literal placeholders.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-template-curly-in-string"><code>no-template-curly-in-string</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> message = <span class="string">'Hello ${name}'</span>   <span class="comment">// ✗ avoid</span>
<span class="keyword">const</span> message = <span class="string">`Hello <span class="subst">${name}</span>`</span>   <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong><code>super()</code> must be called before using <code>this</code>.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-this-before-super"><code>no-this-before-super</code></a></p>
<pre><code class="hljs language-js"><span class="class"><span class="keyword">class</span> <span class="title">Dog</span> <span class="keyword">extends</span> <span class="title">Animal</span> </span>{
  <span class="title">constructor</span> (<span class="params"></span>) {
    <span class="built_in">this</span>.legs = <span class="number">4</span>     <span class="comment">// ✗ avoid</span>
    <span class="built_in">super</span>()
  }
}
</code></pre>
</li>
<li>
<p><strong>Only <code>throw</code> an <code>Error</code> object.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-throw-literal"><code>no-throw-literal</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">throw</span> <span class="string">'error'</span>               <span class="comment">// ✗ avoid</span>
<span class="keyword">throw</span> <span class="keyword">new</span> <span class="built_in">Error</span>(<span class="string">'error'</span>)    <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Whitespace not allowed at end of line.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-trailing-spaces"><code>no-trailing-spaces</code></a></p>
</li>
<li>
<p><strong>Initializing to <code>undefined</code> is not allowed.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-undef-init"><code>no-undef-init</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">let</span> name = <span class="literal">undefined</span>    <span class="comment">// ✗ avoid</span>

<span class="keyword">let</span> name
name = <span class="string">'value'</span>          <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No unmodified conditions of loops.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-unmodified-loop-condition"><code>no-unmodified-loop-condition</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">for</span> (<span class="keyword">let</span> i = <span class="number">0</span>; i &#x3C; items.length; j++) {...}    <span class="comment">// ✗ avoid</span>
<span class="keyword">for</span> (<span class="keyword">let</span> i = <span class="number">0</span>; i &#x3C; items.length; i++) {...}    <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No ternary operators when simpler alternatives exist.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-unneeded-ternary"><code>no-unneeded-ternary</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">let</span> score = val ? val : <span class="number">0</span>     <span class="comment">// ✗ avoid</span>
<span class="keyword">let</span> score = val || <span class="number">0</span>          <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No unreachable code after <code>return</code>, <code>throw</code>, <code>continue</code>, and <code>break</code> statements.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-unreachable"><code>no-unreachable</code></a></p>
<pre><code class="hljs language-js"><span class="function"><span class="keyword">function</span> <span class="title">doSomething</span> (<span class="params"></span>) </span>{
  <span class="keyword">return</span> <span class="literal">true</span>
  <span class="built_in">console</span>.log(<span class="string">'never called'</span>)     <span class="comment">// ✗ avoid</span>
}
</code></pre>
</li>
<li>
<p><strong>No flow control statements in <code>finally</code> blocks.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-unsafe-finally"><code>no-unsafe-finally</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">try</span> {
  <span class="comment">// ...</span>
} <span class="keyword">catch</span> (e) {
  <span class="comment">// ...</span>
} <span class="keyword">finally</span> {
  <span class="keyword">return</span> <span class="number">42</span>     <span class="comment">// ✗ avoid</span>
}
</code></pre>
</li>
<li>
<p><strong>The left operand of relational operators must not be negated.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-unsafe-negation"><code>no-unsafe-negation</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">if</span> (!key <span class="keyword">in</span> obj) {}       <span class="comment">// ✗ avoid</span>
<span class="keyword">if</span> (!(key <span class="keyword">in</span> obj)) {}     <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Avoid unnecessary use of <code>.call()</code> and <code>.apply()</code>.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-useless-call"><code>no-useless-call</code></a></p>
<pre><code class="hljs language-js">sum.call(<span class="literal">null</span>, <span class="number">1</span>, <span class="number">2</span>, <span class="number">3</span>)   <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Avoid using unnecessary computed property keys on objects.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-useless-computed-key"><code>no-useless-computed-key</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> user = { [<span class="string">'name'</span>]: <span class="string">'John Doe'</span> }   <span class="comment">// ✗ avoid</span>
<span class="keyword">const</span> user = { <span class="attr">name</span>: <span class="string">'John Doe'</span> }       <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No unnecessary constructor.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-useless-constructor"><code>no-useless-constructor</code></a></p>
<pre><code class="hljs language-js"><span class="class"><span class="keyword">class</span> <span class="title">Car</span> </span>{
  <span class="title">constructor</span> (<span class="params"></span>) {      <span class="comment">// ✗ avoid</span>
  }
}
</code></pre>
</li>
<li>
<p><strong>No unnecessary use of escape.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-useless-escape"><code>no-useless-escape</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">let</span> message = <span class="string">'Hell\o'</span>  <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Renaming import, export, and destructured assignments to the same name is not allowed.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-useless-rename"><code>no-useless-rename</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">import</span> { config <span class="keyword">as</span> config } <span class="keyword">from</span> <span class="string">'./config'</span>     <span class="comment">// ✗ avoid</span>
<span class="keyword">import</span> { config } <span class="keyword">from</span> <span class="string">'./config'</span>               <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No whitespace before properties.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-whitespace-before-property"><code>no-whitespace-before-property</code></a></p>
<pre><code class="hljs language-js">user .name      <span class="comment">// ✗ avoid</span>
user.name       <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No using <code>with</code> statements.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-with"><code>no-with</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">with</span> (val) {...}    <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p><strong>Maintain consistency of newlines between object properties.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/object-property-newline"><code>object-property-newline</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> user = {
  <span class="attr">name</span>: <span class="string">'Jane Doe'</span>, <span class="attr">age</span>: <span class="number">30</span>,
  <span class="attr">username</span>: <span class="string">'jdoe86'</span>            <span class="comment">// ✗ avoid</span>
}

<span class="keyword">const</span> user = { <span class="attr">name</span>: <span class="string">'Jane Doe'</span>, <span class="attr">age</span>: <span class="number">30</span>, <span class="attr">username</span>: <span class="string">'jdoe86'</span> }    <span class="comment">// ✓ ok</span>

<span class="keyword">const</span> user = {
  <span class="attr">name</span>: <span class="string">'Jane Doe'</span>,
  <span class="attr">age</span>: <span class="number">30</span>,
  <span class="attr">username</span>: <span class="string">'jdoe86'</span>
}                                                                 <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No padding within blocks.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/padded-blocks"><code>padded-blocks</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">if</span> (user) {
                            <span class="comment">// ✗ avoid</span>
  <span class="keyword">const</span> name = getName()

}

<span class="keyword">if</span> (user) {
  <span class="keyword">const</span> name = getName()    <span class="comment">// ✓ ok</span>
}
</code></pre>
</li>
<li>
<p><strong>No whitespace between spread operators and their expressions.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/rest-spread-spacing"><code>rest-spread-spacing</code></a></p>
<pre><code class="hljs language-js">fn(... args)    <span class="comment">// ✗ avoid</span>
fn(...args)     <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Semicolons must have a space after and no space before.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/semi-spacing"><code>semi-spacing</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">for</span> (<span class="keyword">let</span> i = <span class="number">0</span> ;i &#x3C; items.length ;i++) {...}    <span class="comment">// ✗ avoid</span>
<span class="keyword">for</span> (<span class="keyword">let</span> i = <span class="number">0</span>; i &#x3C; items.length; i++) {...}    <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Must have a space before blocks.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/space-before-blocks"><code>space-before-blocks</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">if</span> (admin){...}     <span class="comment">// ✗ avoid</span>
<span class="keyword">if</span> (admin) {...}    <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No spaces inside parentheses.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/space-in-parens"><code>space-in-parens</code></a></p>
<pre><code class="hljs language-js">getName( name )     <span class="comment">// ✗ avoid</span>
getName(name)       <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Unary operators must have a space after.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/space-unary-ops"><code>space-unary-ops</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">typeof</span>!admin        <span class="comment">// ✗ avoid</span>
<span class="keyword">typeof</span> !admin        <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Use spaces inside comments.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/spaced-comment"><code>spaced-comment</code></a></p>
<pre><code class="hljs language-js"><span class="comment">//comment           // ✗ avoid</span>
<span class="comment">// comment          // ✓ ok</span>

<span class="comment">/*comment*/</span>         <span class="comment">// ✗ avoid</span>
<span class="comment">/* comment */</span>       <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>No spacing in template strings.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/template-curly-spacing"><code>template-curly-spacing</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> message = <span class="string">`Hello, <span class="subst">${ name }</span>`</span>    <span class="comment">// ✗ avoid</span>
<span class="keyword">const</span> message = <span class="string">`Hello, <span class="subst">${name}</span>`</span>      <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Use <code>isNaN()</code> when checking for <code>NaN</code>.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/use-isnan"><code>use-isnan</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">if</span> (price === <span class="literal">NaN</span>) { }      <span class="comment">// ✗ avoid</span>
<span class="keyword">if</span> (<span class="built_in">isNaN</span>(price)) { }       <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong><code>typeof</code> must be compared to a valid string.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/valid-typeof"><code>valid-typeof</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">typeof</span> name === <span class="string">'undefimed'</span>     <span class="comment">// ✗ avoid</span>
<span class="keyword">typeof</span> name === <span class="string">'undefined'</span>     <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Immediately Invoked Function Expressions (IIFEs) must be wrapped.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/wrap-iife"><code>wrap-iife</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">const</span> getName = <span class="function"><span class="keyword">function</span> (<span class="params"></span>) </span>{ }()     <span class="comment">// ✗ avoid</span>

<span class="keyword">const</span> getName = (<span class="function"><span class="keyword">function</span> (<span class="params"></span>) </span>{ }())   <span class="comment">// ✓ ok</span>
<span class="keyword">const</span> getName = (<span class="function"><span class="keyword">function</span> (<span class="params"></span>) </span>{ })()   <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>The <code>*</code> in <code>yield*</code>expressions must have a space before and after.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/yield-star-spacing"><code>yield-star-spacing</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">yield</span>* increment()    <span class="comment">// ✗ avoid</span>
<span class="keyword">yield</span> * increment()   <span class="comment">// ✓ ok</span>
</code></pre>
</li>
<li>
<p><strong>Avoid Yoda conditions.</strong></p>
<p>eslint: <a href="http://eslint.org/docs/rules/yoda"><code>yoda</code></a></p>
<pre><code class="hljs language-js"><span class="keyword">if</span> (<span class="number">42</span> === age) { }    <span class="comment">// ✗ avoid</span>
<span class="keyword">if</span> (age === <span class="number">42</span>) { }    <span class="comment">// ✓ ok</span>
</code></pre>
</li>
</ul>
<h2 id="semicolons"><a href="#semicolons">Semicolons</a></h2>
<ul>
<li>
<p>No semicolons. (see: <a href="http://blog.izs.me/post/2353458699/an-open-letter-to-javascript-leaders-regarding">1</a>, <a href="http://inimino.org/%7Einimino/blog/javascript_semicolons">2</a>, <a href="https://www.youtube.com/watch?v=gsfbh17Ax9I">3</a>)</p>
<p>eslint: <a href="http://eslint.org/docs/rules/semi"><code>semi</code></a></p>
<pre><code class="hljs language-js"><span class="built_in">window</span>.alert(<span class="string">'hi'</span>)   <span class="comment">// ✓ ok</span>
<span class="built_in">window</span>.alert(<span class="string">'hi'</span>);  <span class="comment">// ✗ avoid</span>
</code></pre>
</li>
<li>
<p>Never start a line with <code>(</code>, <code>[</code>, <code>`</code>, or a handful of other unlikely possibilities.</p>
<p>This is the only gotcha with omitting semicolons, and <code>standard</code> protects you from this potential issue.</p>
<p>(The full list is: <code>[</code>, <code>(</code>, <code>`</code>, <code>+</code>, <code>*</code>, <code>/</code>, <code>-</code>, <code>,</code>, <code>.</code>, but most of these will never appear at the start of a line in real code.)</p>
<p>eslint: <a href="http://eslint.org/docs/rules/no-unexpected-multiline"><code>no-unexpected-multiline</code></a></p>
<pre><code class="hljs language-js"><span class="comment">// ✓ ok</span>
;(<span class="function"><span class="keyword">function</span> (<span class="params"></span>) </span>{
  <span class="built_in">window</span>.alert(<span class="string">'ok'</span>)
}())

<span class="comment">// ✗ avoid</span>
(<span class="function"><span class="keyword">function</span> (<span class="params"></span>) </span>{
  <span class="built_in">window</span>.alert(<span class="string">'ok'</span>)
}())
</code></pre>
<pre><code class="hljs language-js"><span class="comment">// ✓ ok</span>
;[<span class="number">1</span>, <span class="number">2</span>, <span class="number">3</span>].forEach(bar)

<span class="comment">// ✗ avoid</span>
[<span class="number">1</span>, <span class="number">2</span>, <span class="number">3</span>].forEach(bar)
</code></pre>
<pre><code class="hljs language-js"><span class="comment">// ✓ ok</span>
;<span class="string">`hello`</span>.indexOf(<span class="string">'o'</span>)

<span class="comment">// ✗ avoid</span>
<span class="string">`hello`</span>.indexOf(<span class="string">'o'</span>)
</code></pre>
<p>Note: If you're often writing code like this, you may be trying to be too clever.</p>
<p>Clever short-hands are discouraged, in favor of clear and readable expressions, whenever
possible.</p>
<p>Instead of this:</p>
<pre><code class="hljs language-js">;[<span class="number">1</span>, <span class="number">2</span>, <span class="number">3</span>].forEach(bar)
</code></pre>
<p>This is strongly preferred:</p>
<pre><code class="hljs language-js"><span class="keyword">var</span> nums = [<span class="number">1</span>, <span class="number">2</span>, <span class="number">3</span>]
nums.forEach(bar)
</code></pre>
</li>
</ul>
