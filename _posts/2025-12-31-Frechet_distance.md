---
layout: post
title: "New in CGAL: Computation of Frechet Distance in Any Dimension"
description: ""
long_description: "The dD Fréchet Distance package of CGAL 6.1 computes the Fréchet distance between polylines in any dimension, a classical similarity measure for curves."
image: "/images/frechet_teaser.png"
category:
tags: ["features"]
---
{% include JB/setup %}

<h3><a href="https://www-sop.inria.fr/members/Andre.Nusser/">André Nusser</a>&deg;,
<a href="https://act.iti.kit.edu/people/marvinkuennemann">Marvin Künnemann</a>&dagger;, and
<a href="https://people.mpi-inf.mpg.de/~kbringma/"> Karl Bringmann</a>&#42;
</h3>
<h4>&deg; <a href="https://www.inria.fr/en/inria-centre-universite-cote-azur">CNRS / Inria Center at Université Côte d’Azur</a>,<br>
    &dagger; <a href="https://www.kit.edu/english/">Karlsruhe Institute of Technology</a>,<br>
    &#42; <a href="https://www.uni-saarland.de/en">Saarland University</a> and <a href="https://www.mpi-inf.mpg.de/home">Max Planck Institute for Informatics</a></h4>

<br>
<p>The Fréchet distance is a classical dissimilarity measure between polylines.
Intuitively, the Fréchet distance is commonly explained as follows: Imagine a human walking
on one polyline while a dog walks on the other polyline, they are connected by a leash,
and they are only allowed to walk forward. The Fréchet distance
is the shortest leash length that allows the human and the dog to jointly walk from start to end
on their respective trajectories where they can each vary their speed arbitrarily.
The Fréchet distance has significant advantages over other measures because it
considers the polylines as continuous objects and takes into account the ordering of the points. </p>

<p>The applications of this distance measure are plenty, for example:
<ul>
  <li>Comparing the GPS traces of migrating animals to find the different routes that are being used;</li>
  <li>Measuring the similarity between movement patterns recorded via motion capture;</li>
  <li>Perform map matching to match a GPS trace to a transportation network.</li>
</ul>
</p>

<div style="text-align:center;">
  <a href="{{ '/images/frechet_teaser.png'  | relative_url }}"><img alt="Clusters of polylines computed with the Fréchet distance" src="{{ '/images/frechet_teaser.png'  | relative_url }}" style="max-width:50%"/></a>
  <br><small>Frechet distance is a powerful tool to compute clusters of given polylines [1, Fig. 1]</small>
</div>

<br>
<h3>New Package: dD Fréchet Distance</h3>

<p>This new package provides the means to compute an approximation of the Fréchet distance between
two polylines that is guaranteed to be within an arbitrarily small, user-provided bound.
In addition, a near neighbor data structure for polylines under the Fréchet distance is offered.
These functionalities are provided for polylines in any dimension.</p>

<p>The following code snippet demonstrates how to compute the Fréchet distance between
two polylines, with a maximal additive error of 0.000001 to the exact distance:</p>

```cpp
  std::vector<Point> pA, pB;
  CGAL::IO::read_linestring_WKT("wkt/moebius.wkt", pA);
  CGAL::IO::read_linestring_WKT("wkt/moebius2.wkt", pB);

  std::pair<double, double> res = CGAL::bounded_error_Frechet_distance(pA, pB, 0.000001);
  std::cout << "The Frechet distance between the polylines is between " <<  res.first << " and " << res.second << std::endl;
```

<div style="text-align:center;">
  <a href="{{ '/images/frechet_distance.png'  | relative_url }}"><img alt="Two polylines, in blue and red, and their Fréchet distance, in green" src="{{ '/images/frechet_distance.png'  | relative_url }}" style="max-width:50%"/></a>
  <br><small>The two polylines (blue and red), and the a visualization of the distance (green).</small>
</div>

<br>
<h3>Fast and Correct</h3>

<p>Following the usual <a href="https://www.cgal.org/exact.html">Exact Computation Paradigm</a>,
this package guarantees the correctness of the result, provided functions are called using a kernel offering
filtered predicates or exact predicates, such as provided by the kernel <code>CGAL::Exact_predicates_and_inexact_constructions_kernel</code>.</p>

<p>The implementation is based on state-of-the-art papers by Bringmann et al. [2, 3],
which significantly improved on previous research. Furthermore, the algorithm is not
affected by the curse of dimensionality; we refer to the papers themselves
for a very detailed practical analysis.</p>

<h3>Status</h3>

<p>The package Fréchet Distance has been available since CGAL 6.1, released in the fall of 2025.</p>

<i class="bi bi-book"></i>
<a href="https://doc.cgal.org/latest/Manual/packages.html#PkgFrechetDistance">Documentation of the "dD Fréchet Distance" package</a>
<br>
<i class="bi bi-arrow-down-circle"></i>
<a href="https://github.com/CGAL/cgal/tree/main">CGAL "main" branch on GitHub</a>
<br><br>

<h4>Bibliography</h4>

[1] M. Brankovic, K. Buchin, K. Klaren, A. Nusser, A. Popov,and S. Wong, <em>(k, l)-medians clustering
of trajectories using continuous dynamic time warping.</em> In Proceedings of the 28th International
Conference on Advances in Geographic Information Systems 2020 Nov 3 (pp. 99-110).

[2] Karl Bringmann, Marvin Künnemann, and André Nusser. Walking the dog fast in practice: Algorithm engineering of the fréchet distance. In Gill Barequet and Yusu Wang, editors, 35th International Symposium on Computational Geometry, SoCG 2019, June 18-21, 2019, Portland, Oregon, USA, volume 129 of LIPIcs, pages 17:1–17:21. Schloss Dagstuhl - Leibniz-Zentrum für Informatik, 2019.

[3] Karl Bringmann, Marvin Künnemann, and André Nusser. Walking the dog fast in practice: Algorithm engineering of the fréchet distance. J. Comput. Geom., 12(1):70–108, 2021.