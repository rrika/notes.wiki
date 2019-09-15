This is a work in progress

Compiling for GPUs is interesting. Users expect to write a program that is executed once for one workitem from top to bottom, but the hardware actually has its registers and arithmetic units duplicated from 4 to 64 times.

```
outline
- loops
- nvidia approach, single IP, stack
- amd approach, single IP, min-depth stack or masks (up to user)
- intel approach, vector IP, automatically chosen by … smallest address?

- deadlocks when one thread blocks on another
- register allocation for sgpr/vgpr differs
- edge deferrence
```

[Partial Control-Flow Linearization](http://compilers.cs.uni-saarland.de/papers/moll_parlin_pldi18.pdf)
To give my own summary, the algorithm has two stages. The first one numbers the blocks, the second one connects them according to the numbering.

The numbering has to be a topological ordering of the basic block of course to be sound, but additionally they find that if the numbering is ALSO a depth-first traversal of the dominator tree of the CFG, certain uniform branches are guaranteed to be preserved.
