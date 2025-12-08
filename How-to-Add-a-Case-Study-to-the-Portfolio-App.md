<html>
<body>
<!--StartFragment--><h1 data-start="170" data-end="222"><strong data-start="172" data-end="220">How to Add a Case Study to the Portfolio App</strong></h1>
<p data-start="223" data-end="283"><em data-start="223" data-end="283">A step-by-step guide for UX designers contributing content</em></p>
<p data-start="285" data-end="448">This guide explains how to create and add a new UX case study to the portfolio.<br data-start="364" data-end="367">
You do <strong data-start="374" data-end="381">not</strong> need to write any React code — just structured content and images.</p>
<p data-start="450" data-end="495">Your case study will automatically appear at:</p>
<pre class="overflow-visible!" data-start="497" data-end="522"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/work/[your-slug]
</span></span></code></div></div></pre>
<hr data-start="524" data-end="527">
<h2 data-start="529" data-end="559"><strong data-start="532" data-end="559">1. Pick Your Case Study</strong></h2>
<p data-start="561" data-end="603">Choose a project that fits this structure:</p>
<ul data-start="605" data-end="831">
<li data-start="605" data-end="688">
<p data-start="607" data-end="688">Clear narrative: <em data-start="624" data-end="688">Context → Problem → Approach → Solution → Outcomes → Learnings</em></p>
</li>
<li data-start="689" data-end="721">
<p data-start="691" data-end="721">At least 3 high-quality images</p>
</li>
<li data-start="722" data-end="780">
<p data-start="724" data-end="780">At least 2 outcome metrics (quantitative or qualitative)</p>
</li>
<li data-start="781" data-end="831">
<p data-start="783" data-end="831">A meaningful story with decisions and trade-offs</p>
</li>
</ul>
<p data-start="833" data-end="931">Refer to the <strong data-start="846" data-end="884">Case Study Writing Guide (Phase 9)</strong> for detailed word counts, tone, and structure.</p>
<hr data-start="933" data-end="936">
<h2 data-start="938" data-end="961"><strong data-start="941" data-end="961">2. Create a Slug</strong></h2>
<p data-start="963" data-end="1012">A <em data-start="965" data-end="971">slug</em> is the short identifier used in the URL.</p>
<p data-start="1014" data-end="1024"><strong data-start="1014" data-end="1024">Rules:</strong></p>
<ul data-start="1026" data-end="1095">
<li data-start="1026" data-end="1039">
<p data-start="1028" data-end="1039">lowercase</p>
</li>
<li data-start="1040" data-end="1069">
<p data-start="1042" data-end="1069">hyphens instead of spaces</p>
</li>
<li data-start="1070" data-end="1095">
<p data-start="1072" data-end="1095">short but descriptive</p>
</li>
</ul>
<p data-start="1097" data-end="1106">Examples:</p>
<pre class="overflow-visible!" data-start="1108" data-end="1203"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">case</span></span><span><span class="hljs-operator">-</span></span><span>management</span><span><span class="hljs-operator">-</span></span><span>platform
workflow</span><span><span class="hljs-operator">-</span></span><span>builder
enterprise</span><span><span class="hljs-operator">-</span></span><span><span class="hljs-keyword">search</span></span><span><span class="hljs-operator">-</span></span><span>redesign
mobile</span><span><span class="hljs-operator">-</span></span><span>intake</span><span><span class="hljs-operator">-</span></span><span>flow
</span></span></code></div></div></pre>
<p data-start="1205" data-end="1231">You will use this slug in:</p>
<ul data-start="1233" data-end="1310">
<li data-start="1233" data-end="1249">
<p data-start="1235" data-end="1249">the filename</p>
</li>
<li data-start="1250" data-end="1271">
<p data-start="1252" data-end="1271">your image folder</p>
</li>
<li data-start="1272" data-end="1287">
<p data-start="1274" data-end="1287">image paths</p>
</li>
<li data-start="1288" data-end="1310">
<p data-start="1290" data-end="1310">the case study URL</p>
</li>
</ul>
<hr data-start="1312" data-end="1315">
<h2 data-start="1317" data-end="1355"><strong data-start="1320" data-end="1355">3. Create a New Case Study File</strong></h2>
<p data-start="1357" data-end="1364">Inside:</p>
<pre class="overflow-visible!" data-start="1366" data-end="1399"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">src</span></span><span>/</span><span><span class="hljs-attribute">content</span></span><span>/case-studies/
</span></span></code></div></div></pre>
<p data-start="1401" data-end="1419">Create a new file:</p>
<pre class="overflow-visible!" data-start="1421" data-end="1438"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>[</span><span><span class="hljs-meta">slug</span></span><span>].js
</span></span></code></div></div></pre>
<p data-start="1440" data-end="1448">Example:</p>
<pre class="overflow-visible!" data-start="1450" data-end="1477"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>workflow-builder.js
</span></span></code></div></div></pre>
<p data-start="1479" data-end="1562">Then paste the <strong data-start="1494" data-end="1523">Empty Case Study Template</strong> from the writing guide and fill it in.</p>
<hr data-start="1564" data-end="1567">
<h2 data-start="1569" data-end="1620"><strong data-start="1572" data-end="1620">4. Fill Out the Case Study Content Structure</strong></h2>
<p data-start="1622" data-end="1680">Each case study contains the following top-level sections:</p>
<ol data-start="1682" data-end="1983">
<li data-start="1682" data-end="1721">
<p data-start="1685" data-end="1721"><strong data-start="1685" data-end="1693">meta</strong> → SEO title + description</p>
</li>
<li data-start="1722" data-end="1774">
<p data-start="1725" data-end="1774"><strong data-start="1725" data-end="1733">hero</strong> → headline, subtitle, tags, hero image</p>
</li>
<li data-start="1775" data-end="1845">
<p data-start="1778" data-end="1845"><strong data-start="1778" data-end="1787">intro</strong> → your role, team, responsibilities, summary paragraphs</p>
</li>
<li data-start="1846" data-end="1886">
<p data-start="1849" data-end="1886"><strong data-start="1849" data-end="1861">outcomes</strong> → metrics + highlights</p>
</li>
<li data-start="1887" data-end="1936">
<p data-start="1890" data-end="1936"><strong data-start="1890" data-end="1904">sections[]</strong> → the main narrative sections</p>
</li>
<li data-start="1937" data-end="1983">
<p data-start="1940" data-end="1983"><strong data-start="1940" data-end="1947">toc</strong> → table of contents configuration</p>
</li>
</ol>
<p data-start="1985" data-end="2081">Follow the Writing Guide for recommended length, tone, examples, formatting, and best practices.</p>
<hr data-start="2083" data-end="2086">
<h2 data-start="2088" data-end="2113"><strong data-start="2091" data-end="2113">5. Add Your Images</strong></h2>
<p data-start="2115" data-end="2131">Create a folder:</p>
<pre class="overflow-visible!" data-start="2133" data-end="2175"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">public</span></span><span><span class="hljs-regexp">/images/</span></span><span><span class="hljs-keyword">case</span></span><span><span class="hljs-operator">-</span></span><span>studies</span><span><span class="hljs-regexp">/[slug]/</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2177" data-end="2200">Place your images here.</p>
<h3 data-start="2202" data-end="2224"><strong data-start="2206" data-end="2224">Required Files</strong></h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
File | Description
-- | --
hero.png | Hero image (16:9)
og.png | Social sharing image
Section images | As needed (2–6 recommended)

</div></div>
<h3 data-start="2392" data-end="2412"><strong data-start="2396" data-end="2412">Naming Rules</strong></h3>
<ul data-start="2413" data-end="2472">
<li data-start="2413" data-end="2426">
<p data-start="2415" data-end="2426">lowercase</p>
</li>
<li data-start="2427" data-end="2443">
<p data-start="2429" data-end="2443">hyphens only</p>
</li>
<li data-start="2444" data-end="2472">
<p data-start="2446" data-end="2472">descriptive, not generic</p>
</li>
</ul>
<p data-start="2474" data-end="2479">Good:</p>
<pre class="overflow-visible!" data-start="2481" data-end="2550"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>workflow-diagram.png
user-journey-map.png
dashboard-</span><span><span class="hljs-keyword">final</span></span><span>.png
</span></span></code></div></div></pre>
<p data-start="2552" data-end="2556">Bad:</p>
<pre class="overflow-visible!" data-start="2558" data-end="2623"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-string">IMG_8392.png</span></span><span>
</span><span><span class="hljs-string">Screenshot</span></span><span> </span><span><span class="hljs-number">2024-02-11.</span></span><span><span class="hljs-string">png</span></span><span>
</span><span><span class="hljs-string">final_v2_FINAL.png</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2625" data-end="2628">
<h2 data-start="2630" data-end="2667"><strong data-start="2633" data-end="2667">6. Write Alt Text and Captions</strong></h2>
<p data-start="2669" data-end="2693">Each image must include:</p>
<ul data-start="2695" data-end="2765">
<li data-start="2695" data-end="2722">
<p data-start="2697" data-end="2722"><strong data-start="2697" data-end="2711"><code data-start="2699" data-end="2704">alt</code> text</strong> (required)</p>
</li>
<li data-start="2723" data-end="2765">
<p data-start="2725" data-end="2765"><strong data-start="2725" data-end="2738"><code data-start="2727" data-end="2736">caption</code></strong> (optional but recommended)</p>
</li>
</ul>
<p data-start="2767" data-end="2775">Example:</p>
<pre class="overflow-visible!" data-start="2777" data-end="3025"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span>{
  </span><span><span class="hljs-attr">id</span></span><span>: </span><span><span class="hljs-string">"journey-map"</span></span><span>,
  </span><span><span class="hljs-attr">type</span></span><span>: </span><span><span class="hljs-string">"image"</span></span><span>,
  </span><span><span class="hljs-attr">src</span></span><span>: </span><span><span class="hljs-string">"/images/case-studies/workflow-builder/journey-map.png"</span></span><span>,
  </span><span><span class="hljs-attr">alt</span></span><span>: </span><span><span class="hljs-string">"Journey map showing pain points across the case lifecycle"</span></span><span>,
  </span><span><span class="hljs-attr">caption</span></span><span>: </span><span><span class="hljs-string">"Mapping the case lifecycle across three departments"</span></span><span>
}
</span></span></code></div></div></pre>
<p data-start="3027" data-end="3069">Follow the Writing Guide’s alt-text rules.</p>
<hr data-start="3071" data-end="3074">
<h2 data-start="3076" data-end="3134"><strong data-start="3079" data-end="3134">7. Add Your Case Study to the Work Index (Optional)</strong></h2>
<p data-start="3136" data-end="3209">If you want your case study to appear on the <strong data-start="3181" data-end="3189">Work</strong> landing page, edit:</p>
<pre class="overflow-visible!" data-start="3211" data-end="3238"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">src</span></span><span>/</span><span><span class="hljs-attribute">content</span></span><span>/work</span><span><span class="hljs-selector-class">.js</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3240" data-end="3244">Add:</p>
<pre class="overflow-visible!" data-start="3246" data-end="3527"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span>{
  </span><span><span class="hljs-attr">slug</span></span><span>: </span><span><span class="hljs-string">"workflow-builder"</span></span><span>,
  </span><span><span class="hljs-attr">title</span></span><span>: </span><span><span class="hljs-string">"Designing a Visual Workflow Builder"</span></span><span>,
  </span><span><span class="hljs-attr">summary</span></span><span>: </span><span><span class="hljs-string">"A no-code tool that helps operations teams automate workflows."</span></span><span>,
  </span><span><span class="hljs-attr">tags</span></span><span>: [</span><span><span class="hljs-string">"Product Design"</span></span><span>, </span><span><span class="hljs-string">"UX Strategy"</span></span><span>, </span><span><span class="hljs-string">"Enterprise"</span></span><span>],
  </span><span><span class="hljs-attr">image</span></span><span>: </span><span><span class="hljs-string">"/images/case-studies/workflow-builder/hero.png"</span></span><span>
}
</span></span></code></div></div></pre>
<hr data-start="3529" data-end="3532">
<h2 data-start="3534" data-end="3567"><strong data-start="3537" data-end="3567">8. Preview Your Case Study</strong></h2>
<p data-start="3569" data-end="3581">Run the app:</p>
<pre class="overflow-visible!" data-start="3583" data-end="3602"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>npm run dev
</span></span></code></div></div></pre>
<p data-start="3604" data-end="3616">Navigate to:</p>
<pre class="overflow-visible!" data-start="3618" data-end="3664"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>http://localhost:5173/work/[your-slug]
</span></span></code></div></div></pre>
<p data-start="3666" data-end="3672">Check:</p>
<ul data-start="3674" data-end="3850">
<li data-start="3674" data-end="3706">
<p data-start="3676" data-end="3706">Does the page load properly?</p>
</li>
<li data-start="3707" data-end="3736">
<p data-start="3709" data-end="3736">Are the images displayed?</p>
</li>
<li data-start="3737" data-end="3759">
<p data-start="3739" data-end="3759">Does the TOC work?</p>
</li>
<li data-start="3760" data-end="3786">
<p data-start="3762" data-end="3786">Are sections readable?</p>
</li>
<li data-start="3787" data-end="3813">
<p data-start="3789" data-end="3813">Do metrics make sense?</p>
</li>
<li data-start="3814" data-end="3850">
<p data-start="3816" data-end="3850">Is writing clear and structured?</p>
</li>
</ul>
<hr data-start="3852" data-end="3855">
<h2 data-start="3857" data-end="3892"><strong data-start="3860" data-end="3892">9. Run the Quality Checklist</strong></h2>
<p data-start="3894" data-end="3901">Ensure:</p>
<ul data-start="3903" data-end="4163">
<li data-start="3903" data-end="3934">
<p data-start="3905" data-end="3934">Word count meets guidelines</p>
</li>
<li data-start="3935" data-end="3976">
<p data-start="3937" data-end="3976">All 6 narrative sections are complete</p>
</li>
<li data-start="3977" data-end="4011">
<p data-start="3979" data-end="4011">Metrics and outcomes are clear</p>
</li>
<li data-start="4012" data-end="4054">
<p data-start="4014" data-end="4054">Images are correct resolution + naming</p>
</li>
<li data-start="4055" data-end="4074">
<p data-start="4057" data-end="4074">Alt text exists</p>
</li>
<li data-start="4075" data-end="4101">
<p data-start="4077" data-end="4101">Section IDs are unique</p>
</li>
<li data-start="4102" data-end="4129">
<p data-start="4104" data-end="4129">TOC matches section IDs</p>
</li>
<li data-start="4130" data-end="4163">
<p data-start="4132" data-end="4163">Slug is consistent everywhere</p>
</li>
</ul>
<p data-start="4165" data-end="4206">Use the checklist from the Writing Guide.</p>
<hr data-start="4208" data-end="4211">
<h2 data-start="4213" data-end="4231"><strong data-start="4216" data-end="4231">10. Done 🎉</strong></h2>
<p data-start="4233" data-end="4247">Once you have:</p>
<ol data-start="4249" data-end="4338">
<li data-start="4249" data-end="4281">
<p data-start="4252" data-end="4281">A completed case study file</p>
</li>
<li data-start="4282" data-end="4302">
<p data-start="4285" data-end="4302">An image folder</p>
</li>
<li data-start="4303" data-end="4338">
<p data-start="4306" data-end="4338">An optional entry in <code data-start="4327" data-end="4336">work.js</code></p>
</li>
</ol>
<p data-start="4340" data-end="4407">Your case study is fully integrated — no engineering help required.</p>
<!--EndFragment-->
Optional: Before You Submit

Ask yourself:

“Would a recruiter understand my impact from this?”

“Does the story show decisions, not just outputs?”

“Are my images clear, cropped well, and meaningful?”
</body>
</html>