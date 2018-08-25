# netXpert 0.9.8
#### library for efficient spatial network analysis

## Overview

### Table of Contents

*   [Overview](#s_overview)
    *   [Solver](#solver)
    *   [Features](#features)
    *   [Performance](#performance)
    *   [Dependencies](#dependencies)
    *   [Process](#process)

# <a class="anchor" id="s_overview"></a>Overview

The goal of netxpert is to prove that network analysis on big datasets can be improved regarding performance and functionality compared to existing GIS packages.  

## <a class="anchor" id="solver"></a>Solver

*   shortest path solver (1-1, 1-n, 1-all)
*   origin destination matrix (no geometry, straight lines, real geometries)
*   transportation solver
*   minimum cost flow solver
*   minimum spanning tree

## <a class="anchor" id="features"></a>Features

*   respects barrier geometries
*   respects oneway arcs
*   database backed
*   bindings for Python, C# through SWIG

## <a class="anchor" id="performance"></a>Performance

*   use of highly efficient (in terms of memory usage and computation time) graph analysis algorithms and  
    data structures (LEMON, in future Boost Graph Library)
*   parallelism where applicable through OpenMP
*   database access is optimized where possible (prepared statements, SQLite database optimizations)

## See also

*   [http://stegua.github.io/blog/2012/09/19/dijkstra](http://stegua.github.io/blog/2012/09/19/dijkstra)
*   [http://blog.sommer-forst.de/2016/10/28/solving-the-shortest-path-problem-5-benchmarks](http://blog.sommer-forst.de/2016/10/28/solving-the-shortest-path-problem-5-benchmarks)

## <a class="anchor" id="dependencies"></a>Dependencies

*   cereal
*   FileGDBAPI 1.4
*   GEOS 3.4.2
*   LEMON 1.3.1
*   SpatiaLite 4.3.0
*   SQliteCPP 1.3.0
*   SQLite Amalgamation 3.9.2
*   Boost 1.57

## <a class="anchor" id="process"></a>Process documentation
![](https://github.com/sommergis/netxpert/blob/better-net/doc/img/netxpert_process.png)
