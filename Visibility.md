See also [diary entry of 5 Oct 2019](https://github.com/rrika/notes/wiki/Diary#5-oct-2019), and [github.com/rrika/yvis](https://github.com/rrika/yvis).

## Algorithm in vvis

[vvis source code](https://github.com/ValveSoftware/source-sdk-2013/tree/master/mp/src/utils/vvis)

```
portalfront[p][q] =
  any vertices of q are on the positive side of p's plane and
  any vertices of p are on the negative side of q's plane and
  (optionally, all vertices of of q are at most VISRADIUS units away from p.origin)
  p != q

portalflood[p][q] =
  p can reach q when only traversing through portals with portalfront[p][q] == 1

sortedportals[n] = all portals (p, q) sorted ascending by number of qs where portalflood[p][q] == 1
  portal (q, p) has a separate entry in this list

PortalFlow(p)
  mark p in progress
  RecursiveLeafFlow(p.leaf, p, portalflood[p], p, NULL)
  mark p as done

RecursiveLeafFlow(leaf, base, base_mightsee, base_chopped, prev_pass)
  foreach portal p out of leaf
    if mightsee[p] == 0, skip this portal
    if p is in progress
      foreach q: new_mightsee[q] = mightsee[q] & portalflood[p][q]
    else
      foreach q: new_mightsee[q] = mightsee[q] & portalvis[p][q]

    if portalvis[base][p]
      if exists no q, so that new_mightsee[q] and not portalvis[base][q], skip this portal

    pass   = ChopWinding(p, base.plane) // keep the positive parts
    source = ChopWinding(base_chopped, -p.plane) // keep the negative parts
    if pass is empty or source is empty, skip this portal

    if prev_pass is not empty
      pass = ClipToSeperatorsTwoOne(source, prev_pass, pass)
      pass = ClipToSeperatorsOneTwo(source, prev_pass, pass)
      if pass is empty, skip this portal

    portalvis[base, p] = 1
    RecursiveLeafFlow(p.leaf, base, new_mightsee, source, pass)
```

```
Call hierarchy

CalcVis
  BasePortalVis
    SimpleFlood
  SortPortals
  CalcPortalVis
    PortalFlow
      RecursiveLeafFlow
  ClusterMerge
CalcPAS
BuildClusterTable
CalcVisibleFogVolumes
CalcDistanceFromLeavesToWater
```

## Using Plücker coordinates

Note: I haven't read all of these, this is just the contents of my downloads folder

### Reading on visibility itself
- [Visibility Computations in Densely Occluded Polyhedral Environments](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1992/CSD-92-708.pdf)
- [Stabbing Oriented Convex Polygons in Randomized O(n²) Time](https://pdfs.semanticscholar.org/bc85/202f4fbbf309a0b9bbd97432ffede40dbe55.pdf)
- [FAST AND ACCURATE VISIBILITY PREPROCESSING](https://open.uct.ac.za/bitstream/handle/11427/11412/thesis_sci_2003_nirenstein_s.pdf)
- [Cell to Cell Visibility in PVS Systemen](https://www.hni.uni-paderborn.de/fileadmin/Fachgruppen/Algorithmen/Lehre/Vorlesungsarchiv/SS2011/Methoden_der_Algorithmischen_Geometrie/perlenWS07.pdf#page=139)

### Reading on Fourier-Motzkin, Double Description, etc.
- [Wikipedia: Fourier–Motzkin elimination](https://en.wikipedia.org/wiki/Fourier%E2%80%93Motzkin_elimination)
- [Lectures on Convex Sets](https://www.fmf.uni-lj.si/~lavric/lauritzen.pdf)
- [The Pandore Compiler](https://hal.inria.fr/inria-00074208/PS/RR-2467.ps)
- [Scanning parameterized polyhedron using
Fourier-Motzkin elimination](http://web.cs.ucla.edu/~pouchet/lectures/lefur.cpe.96.pdf)
- [Complexity Estimates for Fourier-Motzkin Elimination](https://arxiv.org/pdf/1811.01510.pdf)
- [Double Description Method Revised](ftp://ftp.math.tu-berlin.de/pub/Lehre/LinOpt/WS06/Uebung15.11.06/fukuda96double.pdf)
- [Polyhedral Computation: The Double Description Algorithm](http://www.lab2.kuis.kyoto-u.ac.jp/~avis/courses/pc/2010/notes/lec5.pdf)
- [Conflict Resolution](http://www.cs.man.ac.uk/~tsiskarn/pdf/CRA.pdf)