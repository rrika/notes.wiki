This is a work in progress

```
What does GCC do?
  VRP (Value Range Propagation)
    single symbolic range (can reference variables, eg. [a+2, 4])
    needs a transform like if (x) {} else {} -> if (x) { assume(x) } else { assume(!x) }
    iterates until fixed point
    deemed complicated by 
  EVPR (Early VPR)
    single (symbolic?) range
    generated during dom-tree walk
    visits everything
  RVPR (Ranger VPR, in development)
    "iranges", up to 3 concrete ranges (non-overlapping, sorted, interpreted as union)
    "range-ops", operations on iranges, can propagate multiple ways (for c=a-b, determine a from b and c)
    "ranger", on-demand range tracker
      note: GORI = Generates Outgoing Range Info
    https://gcc.gnu.org/wiki/AndrewMacLeod/Ranger
    https://gcc.gnu.org/ml/gcc/2019-05/msg00193.html [1/5] - Executive Summary
    https://gcc.gnu.org/ml/gcc/2019-05/msg00194.html [2/5] - Major Components : How it works
    https://gcc.gnu.org/ml/gcc/2019-05/msg00195.html [3/5] - The Prototype
    https://gcc.gnu.org/ml/gcc/2019-05/msg00196.html [4/5] - Performance results
    https://gcc.gnu.org/ml/gcc/2019-05/msg00197.html [5/5] - Looking to the future.
    https://gcc.gnu.org/viewcvs/gcc/branches/ssa-range/gcc/ssa-range.cc?view=markup
    https://gcc.gnu.org/viewcvs/gcc/branches/ssa-range/gcc/ssa-range-vrp.c?view=markup
    https://gcc.gnu.org/viewcvs/gcc/branches/ssa-range/gcc/ssa-range-gori.cc?view=markup
    https://gcc.gnu.org/viewcvs/gcc/branches/ssa-range/gcc/ssa-range-cache.cc?view=markup
  How do they treat PHIs?

What does LLVM do?
  https://github.com/llvm-mirror/llvm/blob/master/lib/IR/ConstantRange.cpp
  https://github.com/llvm-mirror/llvm/blob/master/include/llvm/IR/ConstantRange.h
  How do they treat PHIs?
```