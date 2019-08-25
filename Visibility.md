### Algorithm in vvis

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
