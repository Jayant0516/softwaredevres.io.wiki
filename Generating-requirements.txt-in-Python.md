<html>
<body>
<!--StartFragment--><h2 data-start="137" data-end="152">Introduction</h2>
<p data-start="154" data-end="536">In Python development, managing dependencies is critical for ensuring that applications run consistently across different systems. A <code data-start="287" data-end="305">requirements.txt</code> file serves as a standardized way to list all the Python packages a project depends on, along with their versions. This allows other developers — or deployment systems — to recreate the exact environment needed to run the project.</p>
<p data-start="538" data-end="667">This article explains what <code data-start="565" data-end="583">requirements.txt</code> is, why it matters, and the different methods available to generate it efficiently.</p>
<hr data-start="669" data-end="672">
<h2 data-start="674" data-end="704">What is <code data-start="685" data-end="703">requirements.txt</code>?</h2>
<p data-start="706" data-end="896"><code data-start="706" data-end="724">requirements.txt</code> is a plain text file that contains a list of Python packages required by a project. Each package is typically pinned to a specific version to prevent compatibility issues.</p>
<p data-start="898" data-end="910"><strong data-start="898" data-end="910">Example:</strong></p>
<pre class="overflow-visible! px-0!" data-start="911" data-end="962"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">flask</span></span><span>==</span><span><span class="hljs-number">3.0</span></span><span>.</span><span><span class="hljs-number">2</span></span><span>
</span><span><span class="hljs-attr">requests</span></span><span>==</span><span><span class="hljs-number">2.31</span></span><span>.</span><span><span class="hljs-number">0</span></span><span>
</span><span><span class="hljs-attr">numpy</span></span><span>==</span><span><span class="hljs-number">1.26</span></span><span>.</span><span><span class="hljs-number">4</span></span><span>
</span></span></code></div></div></pre>
<p data-start="964" data-end="1063">When shared with others, this file enables them to install all dependencies using a single command:</p>
<pre class="overflow-visible! px-0!" data-start="1065" data-end="1108"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip install -r requirements.txt
</span></span></code></div></div></pre>
<hr data-start="1110" data-end="1113">
<h2 data-start="1115" data-end="1151">Why Dependency Management Matters</h2>
<p data-start="1153" data-end="1188">Without proper dependency tracking:</p>
<ul data-start="1190" data-end="1405">
<li data-start="1190" data-end="1231">
<p data-start="1192" data-end="1231">Applications may fail on other machines</p>
</li>
<li data-start="1232" data-end="1279">
<p data-start="1234" data-end="1279">Different package versions can introduce bugs</p>
</li>
<li data-start="1280" data-end="1354">
<p data-start="1282" data-end="1354">Deployment environments (like servers or containers) become inconsistent</p>
</li>
<li data-start="1355" data-end="1405">
<p data-start="1357" data-end="1405">Collaboration becomes difficult in team projects</p>
</li>
</ul>
<p data-start="1407" data-end="1496">Using <code data-start="1413" data-end="1431">requirements.txt</code> ensures <strong data-start="1440" data-end="1459">reproducibility</strong>, <strong data-start="1461" data-end="1474">stability</strong>, and <strong data-start="1480" data-end="1495">portability</strong>.</p>
<hr data-start="1498" data-end="1501">
<h2 data-start="1503" data-end="1552">Best Practice: Use a Virtual Environment First</h2>
<p data-start="1554" data-end="1718">Before generating a requirements file, it is strongly recommended to use a virtual environment. This isolates project dependencies from system-wide Python packages.</p>
<h3 data-start="1720" data-end="1752">Create a virtual environment</h3>
<pre class="overflow-visible! px-0!" data-start="1754" data-end="1785"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>python -m venv venv
</span></span></code></div></div></pre>
<h3 data-start="1787" data-end="1802">Activate it</h3>
<p data-start="1804" data-end="1816"><strong data-start="1804" data-end="1816">Windows:</strong></p>
<pre class="overflow-visible! px-0!" data-start="1817" data-end="1850"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>venv\Scripts\activate
</span></span></code></div></div></pre>
<p data-start="1852" data-end="1866"><strong data-start="1852" data-end="1866">Mac/Linux:</strong></p>
<pre class="overflow-visible! px-0!" data-start="1867" data-end="1903"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">source</span></span><span> venv/bin/activate
</span></span></code></div></div></pre>
<p data-start="1905" data-end="1969">After activation, install only the libraries your project needs.</p>
<hr data-start="1971" data-end="1974">
<h2 data-start="1976" data-end="2027">Method 1: Using <code data-start="1995" data-end="2007">pip freeze</code> (Standard Approach)</h2>
<p data-start="2029" data-end="2065">This is the most widely used method.</p>
<h3 data-start="2067" data-end="2078">Command</h3>
<pre class="overflow-visible! px-0!" data-start="2080" data-end="2121"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip freeze &gt; requirements.txt
</span></span></code></div></div></pre>
<h3 data-start="2123" data-end="2139">How it works</h3>
<ul data-start="2141" data-end="2263">
<li data-start="2141" data-end="2198">
<p data-start="2143" data-end="2198">Lists all installed packages in the current environment</p>
</li>
<li data-start="2199" data-end="2224">
<p data-start="2201" data-end="2224">Includes exact versions</p>
</li>
<li data-start="2225" data-end="2263">
<p data-start="2227" data-end="2263">Outputs them into <code data-start="2245" data-end="2263">requirements.txt</code></p>
</li>
</ul>
<h3 data-start="2265" data-end="2279">Advantages</h3>
<p data-start="2281" data-end="2380">✔ Accurate version pinning<br data-start="2307" data-end="2310">
✔ Ensures environment reproducibility<br data-start="2347" data-end="2350">
✔ Works in all Python setups</p>
<h3 data-start="2382" data-end="2399">Disadvantages</h3>
<p data-start="2401" data-end="2489">✘ Includes unused libraries<br data-start="2428" data-end="2431">
✘ May capture development tools not needed in production</p>
<hr data-start="2491" data-end="2494">
<h2 data-start="2496" data-end="2550">Method 2: Using <code data-start="2515" data-end="2524">pipreqs</code> (Project-Based Detection)</h2>
<p data-start="2552" data-end="2691"><code data-start="2552" data-end="2561">pipreqs</code> generates a requirements file based on the imports found in your source code rather than everything installed in the environment.</p>
<h3 data-start="2693" data-end="2712">Install pipreqs</h3>
<pre class="overflow-visible! px-0!" data-start="2714" data-end="2745"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip install pipreqs
</span></span></code></div></div></pre>
<h3 data-start="2747" data-end="2777">Generate requirements file</h3>
<p data-start="2779" data-end="2819">Navigate to your project folder and run:</p>
<pre class="overflow-visible! px-0!" data-start="2821" data-end="2850"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pipreqs . --force
</span></span></code></div></div></pre>
<h3 data-start="2852" data-end="2868">How it works</h3>
<ul data-start="2870" data-end="2983">
<li data-start="2870" data-end="2911">
<p data-start="2872" data-end="2911">Scans <code data-start="2878" data-end="2883">.py</code> files for import statements</p>
</li>
<li data-start="2912" data-end="2942">
<p data-start="2914" data-end="2942">Identifies required packages</p>
</li>
<li data-start="2943" data-end="2983">
<p data-start="2945" data-end="2983">Generates a minimal <code data-start="2965" data-end="2983">requirements.txt</code></p>
</li>
</ul>
<h3 data-start="2985" data-end="2999">Advantages</h3>
<p data-start="3001" data-end="3096">✔ Cleaner dependency list<br data-start="3026" data-end="3029">
✔ Excludes unused packages<br data-start="3055" data-end="3058">
✔ Good for production-ready projects</p>
<h3 data-start="3098" data-end="3115">Disadvantages</h3>
<p data-start="3117" data-end="3202">✘ May miss dynamically imported packages<br data-start="3157" data-end="3160">
✘ Might not detect optional dependencies</p>
<hr data-start="3204" data-end="3207">
<h2 data-start="3209" data-end="3238">Method 3: Using <code data-start="3228" data-end="3238">pip list</code></h2>
<p data-start="3240" data-end="3271">An alternative to <code data-start="3258" data-end="3270">pip freeze</code>:</p>
<pre class="overflow-visible! px-0!" data-start="3273" data-end="3328"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip list --format=freeze &gt; requirements.txt
</span></span></code></div></div></pre>
<p data-start="3330" data-end="3417">This produces a similar output but may differ slightly in how some packages are listed.</p>
<hr data-start="3419" data-end="3422">
<h2 data-start="3424" data-end="3448">Comparing the Methods</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Method | Includes Versions | Detects Only Used Packages | Best For
-- | -- | -- | --
pip freeze | ✅ Yes | ❌ No | Reproducible environments
pipreqs | ⚠ Sometimes | ✅ Yes | Clean production setups
pip list | ✅ Yes | ❌ No | Alternative to freeze

</div></div>
<hr data-start="3870" data-end="3873">
<h2 data-start="3875" data-end="3912">Installing from <code data-start="3894" data-end="3912">requirements.txt</code></h2>
<p data-start="3914" data-end="3942">To recreate the environment:</p>
<pre class="overflow-visible! px-0!" data-start="3944" data-end="3987"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip install -r requirements.txt
</span></span></code></div></div></pre>
<p data-start="3989" data-end="4047">This installs all listed packages with specified versions.</p>
<hr data-start="4049" data-end="4052">
<h2 data-start="4054" data-end="4070">Advanced Tips</h2>
<h3 data-start="4072" data-end="4103">Upgrade dependencies safely</h3>
<pre class="overflow-visible! px-0!" data-start="4104" data-end="4157"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip install --upgrade -r requirements.txt
</span></span></code></div></div></pre>
<h3 data-start="4159" data-end="4228">Generate without version pinning (not recommended for production)</h3>
<pre class="overflow-visible! px-0!" data-start="4229" data-end="4288"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip freeze | </span><span><span class="hljs-built_in">cut</span></span><span> -d </span><span><span class="hljs-string">'='</span></span><span> -f 1 &gt; requirements.txt
</span></span></code></div></div></pre>
<h3 data-start="4290" data-end="4342">Separate development and production dependencies</h3>
<p data-start="4344" data-end="4376">You can maintain multiple files:</p>


<pre class="overflow-visible! px-0!" data-start="4378" data-end="4489"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>requirements.txt          </span><span><span class="hljs-comment"># production</span></span><span>
requirements-dev.txt      </span><span><span class="hljs-comment"># development tools like pytest, black</span></span><span>
</span></span></code></div></div></pre>
<p data-start="4491" data-end="4520">Install both when developing:</p>
<pre class="overflow-visible! px-0!" data-start="4522" data-end="4601"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip install -r requirements.txt
pip install -r requirements-dev.txt
</span></span></code></div></div></pre>
<!--EndFragment-->
</body>
</html>``