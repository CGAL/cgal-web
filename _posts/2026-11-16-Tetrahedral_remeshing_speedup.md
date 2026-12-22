---
layout: post
title: "New in CGAL 6.3: Tetrahedral Remeshing Is More Than Twice as Fast"
description: "Tetrahedral Remeshing Speedup in CGAL 6.3"
category:
tags: [tetrahedral-remeshing,performance,gsoc,gsoc2026]
---
{% include JB/setup %}

<h3><a href="https://github.com/IasonManolas">Iason Manolas (GSoC 2026)</a>,
<a href="https://geometryfactory.com/who-we-are/">Sébastien Loriot</a>,
<a href="https://geometryfactory.com/who-we-are/">Jane Tournois</a>
</h3>
<h4><a href="https://geometryfactory.com/">GeometryFactory</a></h4>

<br>
<p>In the upcoming CGAL 6.3, the
<a href="https://doc.cgal.org/6.3/Tetrahedral_remeshing/index.html">Tetrahedral Remeshing</a> package runs
<strong>about 2.6× faster</strong> than in CGAL 6.2.1 (1.7× to 4×, depending on the mesh and settings). It
executes 58% fewer CPU instructions, and peak memory drops by about 8% on average. No change in
user code is needed: existing calls to <code>tetrahedral_isotropic_remeshing()</code> simply run faster.</p>

<h3>Tetrahedral Remeshing</h3>

<p><code>tetrahedral_isotropic_remeshing()</code> improves the quality of a multi-material tetrahedral mesh by
repeatedly applying four local operations: edge split, edge collapse, edge flip and vertex
smoothing. Each pass improves badly shaped cells and moves the mesh towards a target edge length.
On meshes with millions of cells, this can take many minutes.</p>

<h3>Benchmarks</h3>

<p>We compared CGAL 6.2.1 with CGAL 6.3 on nine volume meshes generated with
<code>make_mesh_3()</code>, including models from the <a href="https://ten-thousand-models.appspot.com/">Thingi10K</a>
dataset. Each mesh was remeshed with four combinations of target edge length, relative to the
input's average edge length, and number of iterations. These range from coarsening to producing
meshes of more than 15 million cells.</p>

<div style="text-align:center;">
  <a href="../../../../images/speedup_tet_remeshing_benchmark_meshes.png"><img src="../../../../images/speedup_tet_remeshing_benchmark_meshes.png" style="max-width:95%"/></a>
  <br><small>The nine input meshes.</small>
</div>
<br>

<p>The remeshing time drops by 2.62× on average (geometric mean over the 36 runs). The speedup
grows with the size of the output mesh: 2.06× when coarsening to 1.5× the average edge length,
2.24× at 1×, 2.88× at 0.5×, and 3.58× when refining to 0.25×.</p>

<div style="text-align:center;">
  <a href="../../../../images/speedup_tet_remeshing_per_mesh.png"><img src="../../../../images/speedup_tet_remeshing_per_mesh.png" style="max-width:95%"/></a>
  <br><small>Speedup per mesh and setting, from the smallest to the largest mesh.</small>
</div>
<br>
<div style="text-align:center;">
  <a href="../../../../images/speedup_tet_remeshing_runtime_before_after.png"><img src="../../../../images/speedup_tet_remeshing_runtime_before_after.png" style="max-width:85%"/></a>
  <br><small>Remeshing time at 0.25× edge length and 3 iterations, the most demanding setting.
   The longest run, bunny00, goes from 21 minutes to 5 minutes.</small>
</div>
<br>

<p><em>How this was measured.</em> CGAL 6.2.1 against CGAL 6.3. Release
build (g++ 13.3.0, <code>-O3</code>), Intel Core Ultra 9, one thread. Each mesh and setting ran twice per version
in before/after/after/before order, and the charts show the mean. The time covers only the call to
<code>tetrahedral_isotropic_remeshing()</code>. Results will differ on other hardware and compilers.</p>

<h3>Mesh quality</h3>

<p>CGAL 6.2.1 and 6.3 do not produce identical meshes, but the results are comparable. Across the 36
runs, the number of output cells differs by less than 0.7% in 34 runs. The two exceptions are the
smallest outputs, about 3,000 cells after coarsening, where it differs by 2.6% and 13%.</p>

<p>In most runs, the output mesh has a narrower range of dihedral angles than the input, and a higher
minimum dihedral angle.</p>

<h3>Status</h3>
<p>All these improvements are already integrated in CGAL's main branch on the
<a href="https://github.com/CGAL/cgal/">CGAL GitHub repository</a>, and will be officially released in
CGAL 6.3.</p>

<p>The first part of this work was done by <a href="https://github.com/IasonManolas">Iason Manolas</a> during
<a href="https://summerofcode.withgoogle.com/programs/2026/projects/LDQLCNLF">Google Summer of Code 2026</a>,
mentored by <a href="https://geometryfactory.com/who-we-are/">Sébastien Loriot</a>,
<a href="https://geometryfactory.com/who-we-are/">Mael Rouxel-Labbé</a> and
<a href="https://geometryfactory.com/who-we-are/">Jane Tournois</a>.
It was then continued at <a href="https://geometryfactory.com/">GeometryFactory</a>.</p>

<i class="bi bi-book"></i>
<a href="https://doc.cgal.org/6.3/Tetrahedral_remeshing/index.html">Documentation about Tetrahedral Remeshing</a>
<br>
<i class="bi bi-arrow-down-circle"></i>
<a href="https://github.com/CGAL/cgal/">CGAL GitHub repository</a>
<br>
<i class="bi bi-file-earmark-text"></i>
<a href="https://github.com/IasonManolas/gsoc2026/blob/main/final_report.md">GSoC 2026 final report</a>
