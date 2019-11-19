Diary for the tech stuff I'm up to.

## 19 Nov 2019

### Rendering

I'm very excited about differentiable rendering and hope I can get around to understanding and implementing [\[1\]](https://rgl.epfl.ch/publications/Loubet2019Reparameterizing) at some point. The source code for Mitsuba 2 should be released any minute now since SIGGRAPH is happening, though their underlying library for backpropagation, [enoki](https://github.com/mitsuba-renderer/enoki), has been public for a while. (I should get around to seeing what's new at SIGGRAPH.)

\[1\] [Reparameterizing discontinuous integrands for differentiable rendering](https://rgl.epfl.ch/publications/Loubet2019Reparameterizing)

### Constraint Solving

I made good progress on my Python implementation of a [constraint propagator](https://en.wikipedia.org/wiki/Local_consistency) for the [cumulative constraint](https://sofdem.github.io/gccat/gccat/Ccumulative.html) based on [\[2\]](http://vilim.eu/petr/cpaior2009.pdf)/[\[3\]](http://vilim.eu/petr/cp2009.pdf). ([preview](https://gist.github.com/rrika/a6267ad57b9e4b2fabcb7a997418d003)) I also have [\[4\]](https://www.info.ucl.ac.be/~pschaus/assets/publi/cp2015_cumulative.pdf) on my reading list though, which uses time-tabling instead. Further I started to port my implementation to Coq and while extremely tedious I made some progress there too. ([preview](https://gist.github.com/rrika/127b6af95260dc50700d6f6325db8445))

I had this idea that it might be possible to extract (cumulative) scheduling problems from QSAT instances, if it's possible to factorize ∃othervars ∀time P(time, othervars) into a conjunction of comparison of a sum of comparisons, and the remainder of the formula (C > (if b1<t<e1 then c1 else 0) + (if b2<t<e2 then c2 else 0) + ... ∧ Q(time, othervars)).

The reason I'm looking at all this though is that instruction scheduling problems are always in the back of my mind and [Unison](https://unison-code.github.io/publications.html) tries to tackle the problems of spilling, register allocation, coalescing, live range splitting, instruction scheduling, etc. by encoding them in [MiniZinc](https://www.minizinc.org/) (or interfacing directly with a constraint solver).

In hindsight, I looked at the wrong constraint. I was interested in having minimal register pressure, but that aspect they use a [diffn](https://sofdem.github.io/gccat/gccat/Cdiffn.html) constraint, which make sure that rectangles representing the live ranges of the variables aren't overlapping. The cumulative constraint is instead used to encode that the execution units are a limited resource, which doesn't matter for my target as there's only one execution unit of each kind because the parallelism happens on a different level.<br/>
It occurred to me when I realized that a live range has a fixed start time, but its end is the maximum of its users, but cumulative constraint propagators expect the length to be fixed while the wiggle room is what gets narrowed down. Well, I don't know if the no-overlap constraint is going to fare any better then. Maybe the lesson here is that propagators don't matter if you branch-and-bound in a smart way??

That's the sneaky thing about the term "instruction scheduling for register pressure". Most scheduling assumes that an event is assigned a time and then a resource is consumed in a fixed range around that time. While register pressure spans between an value producer event and a group of value consumer events.

Anyway, this is probably a good time to also revisit this [Scheduling and SAT](https://web.imt-atlantique.fr/x-info/cpaior-2012/uploads/slides%20master%20class/5-scheduling-Hebrard.pdf) slide deck.

\[2\] [Max Energy Filtering Algorithm for Discrete
Cumulative Resources](http://vilim.eu/petr/cpaior2009.pdf)<br/>
\[3\] [Edge Finding Filtering Algorithm for Discrete
Cumulative Resources in O(kn log n)](http://vilim.eu/petr/cp2009.pdf)<br/>
\[4\] [Simple and Scalable Time-Table
Filtering for the Cumulative Constraint](https://www.info.ucl.ac.be/~pschaus/assets/publi/cp2015_cumulative.pdf)

### Performance Regressions

At work, I've been thinking about performance regressions in our compiler. While we do have charts of the its performance on a benchmark, they only show a sliding window over the past hundred commits, so once a regression falls off that window, we'll forget about it. The other problem is though that many times, bugs (eg. compiler erroneously removing code) will result in suspiciously good performance. As there's a constant coming and going of bugs it's hard to tell what data points are legitimate.

So I was thinking, what if, similar to a CI system, some server (with human guidance) tried to rebase the fixes to earlier points in time to recalculate bad data-points, as well as record regression events and hold on to them until someone dismisses them. Maybe it's even possible to just determine a correction factor. If I do PCA on all the test runs to assign a short characteristic vector to every test, then at the boundary of good and bad commit do a least square to fit a projection, I can derive a custom correction factor for each test. My hope is that these vectors would characterize the tests like "is ALU-heavy", "has a lot of control flow", etc.

### FPGA

I haven't gotten around to much. Since I was stuck at getting a PCIe connect last time, I decided to look at Lattice's example code, only to realize they only offer the equivalent of an object file for a critical part of the design. *flips table* Very tired of this. There's one last implementation I could try ([litepcie](https://github.com/enjoy-digital/litepcie)) but I avoided that first because unlike the first time it's never been attempted on an ecp5, and I'd have to port it myself. Unrelatedly: I discovered [livehd](https://github.com/masc-ucsc/livehd) through GitHub yesterday and am curious what they currently offer.

### yvis

I understand the problem space better than ever, and I'd be this close to having a preview release, but I have a bug somewhere and I don't have the tools to diagnose it. Funny really, to write 3D software and not have a 3D viewport to look around what the algorithm is doing. It seems to be underestimating visibility. "Explain why you have line of sight" is easy because you can let the program print the path it took from A to B. "Explain why you don't have line of sight" is harder because there's a million infeasible paths so which should it print debug info on? I might just try to do A* between two portals (based on their bounding boxes) to narrow it down. Aah, I'm not looking forward to it.

Also, all the tricks I initially expected to gain me speed ups turned out to be infeasible or not that effective. Using linear programming for line-of-sight checks works but the two implementations I have (lpsolve, and my own implementation of Fourier-Motzkin elimination) fail or use excessive memory respectively, also, they don't actually remove too much (unless I have a bug somewhere). Using SAT-style clause-learning also turned out to be unnecessary as I realized that the kind of filtering happening in the algorithm subsumes their benefit while also being faster by using bit-vectors. (I'll have to explain this in more detail at some point.)
But just replacing dense bit-vectors by sparse bit-vectors was a huge win. Tried to be too smart there, I guess.

Until now I could only test on .bsp files I had the corresponding .prt to, but after reading the map compiler's source, I realized that it's entirely derived from the bsp-tree, so I can reconstruct it from there. I implemented that and tried it on some of the maps of Half-Life 2. Of course, it still looks broken.

### CSS

I read [CSS Minification via Constraint Solving](https://arxiv.org/abs/1812.02989). Imagine CSS source code as a [bipartite graph](https://en.wikipedia.org/wiki/Bipartite_graph) between selectors and attributes.
```
a, #n {
  background-color: red;
  font-size: 10pt;
};
```
giving the edge list
```
a  -- background-color: red;
#n -- background-color: red;
a  -- font-size: 10pt;
#n -- font-size: 10pt;
```
Then iteratively [bicliques](https://en.wikipedia.org/wiki/Complete_bipartite_graph) are removed from this graph again, weighted by the amount of letter they'd take, to form new rules for the output file. Things get more complicated because there are ordering constraints on the edges because:
1. Later rules override earlier rules.
2. Attributes that are not understood are ignored, so what was previously assigned matters.
3. CSS has a concept of [specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity). (`div#test` is more specific than `div` regardless of order.)
4. There are sibling selectors to deal with.

Two edges `selector1 -- property: value1` and `selector2 -- property: value2` can always be reordered when their selectors never apply to the same element. That check is done by encoding each selector as an [automaton](https://en.wikipedia.org/wiki/Finite-state_machine) and checking if their intersection/product automaton has an accepting input. What should the input be though? For `<a> <b><c></c></b> <d><e></e><f></f></d> </a>`, the pre-order traversal is `a b c d e f` but an automaton to match `f` would be constructed to accept the sequence `a b d e f`, skipping `c` and only descending into nodes that contain the node to be matched (`a` and `d`).

All in all, on their benchmarks this technique gives 3.79% reduction in file size of un-minified code and 4.70% on minified code.

### On my reading list

[A Survey of Compiler Testing](https://software-lab.org/publications/csur2019_compiler_testing.pdf)<br/>
[CompCertM: CompCert with C-Assembly Linking and Lightweight Modular Verification](https://sf.snu.ac.kr/compcertm/)

## 30 Oct 2019
The compiler I work on didn't simplify the data[i].y reads in this code:
```c
struct { int x, y; } data[2] = { <zero init> };
data[0].x = <some value>;
data[1].x = <some value>;
int xx=0, yy=0;
for (int i=0; i<2; i++)
    xx+=data[i].x, yy+=data[i].y; // data[i].y always zero
```

### Current approach
The reason was our method to match loads with stores. Consider this example:
```c
a[0] = 0;
a[1] = 1;
a[x] = 2;
r = a[0] + a[1] + a[x];
```
First, the pointer expressions can be categorized by whether they will alias (overlap) or not.
```
Aliasing   a[0]  a[1]  a[x]
    a[0]   yes   no    maybe
    a[1]   no    yes   maybe
    a[x]   maybe maybe yes
```
Then, knowledge of the values can be tracked through out the program, setting it where there's certain aliasing, clearing it where there's uncertain aliasing, maintaining it where there's no aliasing.
```
Knowledge  a[0] a[1] a[x]
 a[0] = 0  0    --   --   // yes   no    no
 a[1] = 1  0    1    --   // no    yes   no
 a[x] = 2  --   --   2    // maybe maybe yes
```
The last line clears knowledge of a[0] and a[1] because it's not clear whether or not they get overwritten by a[x]=2. All in all this method saves one read:
```c
a[0] = 0;
a[1] = 1;
a[x] = 2;
r = a[0] + a[1] + 2;
```

### Improvements
For the original example this table would look like:
```
Knowledge data[0].y data[1].y data[i].y
          --        --        --
 init     0         --        --
 init     0         0         --
```
If this was main memory it'd take an exhaustive check to see if for every value of `i` there's a corresponding write of 0. However, `data` is a local variable and, as in C, the source language considers reads of uninitialized memory to be undefined behavior (UB). It would be within its rights to compile `int data[10]; data[i] = x; return data[j];` to `return x;` because that's what happens in the i==j scenario which is the only one that it has to consider because i!=j would read uninitialized memory. With that, there are three improvements to make it all work:

1. A distinction in alias analysis between "aliasing in any way" (eg. a int pointer and a char pointer pointing to somewhere within the int) and "aliasing fully or not at all" (eg. either the same or a different cell in the same int array). So I'll call those four kinds: yes, no, maybe and aligned-maybe.
2. A distinction between `unknown` (eg. function arguments) and `uninitialized` (local variables). When aligned-maybe-writing to a location with unknown value, it will stay so. When aligned-maybe-writing to a location with uninitialized value it can act as a certain write, because the only situation in which it matters (when it is read afterwards) necessitates the aligned-maybe-write to have written there of all places, as else it would be a read of uninitialized memory (UB).
3. An aligned-maybe-write of the same value that's already known to be at a location doesn't clear that information.

The improved tables are:
```
Aliasing  data[0].y data[1].y data[i].y
data[0].y yes       no        aligned
data[1].y no        yes       aligned
data[2].y aligned   aligned   yes

Knowledge data[0].y data[1].y data[i].y
          uninit    uninit    uninit
 init     0         --        0      // data[i].y is set because its old value was uninit,
                                     // and data[0] is aligned with data[i]
 init     0         0         0      // data[i].y is maintained because new value (0) matches old (0),
                                     // and data[1] is aligned with data[i]
```
And indeed this time by the end knowledge of data[i].y being 0 is present at the end.

## 15 Oct 2019

At work I was trying to come up with a way to automatically detect morton encoding/decoding, or more specifically, when the user tries to double space the bits in a number, or the reverse.
```c
z = a;
z &= 0x5555;
z = ((z >> 1) | z) & 0x3333;
z = ((z >> 2) | z) & 0x0f0f;
z = ((z >> 4) | z) & 0x00ff;
// recognize as z = deinterleave(a) & 0xff
```
### Per-bit approach
```
originbit[a, a, i] = i
originbit[b>>k, a, i] = originbit[b, a, i+k]
originbit[b|c, a, i] = originbit[b, a, i] if knownzero[c, i]
originbit[b&c, a, i] = originbit[b, a, i] if knownone[c, i]

Then looking at originbit[z, a, i] for i 0..15, identify runs of numbers
   x  x  x  x  x  x  x  x 14 12 10  8  6  4  2  0
with a constant space like ^^^^^^^^^^^^^^^^^^^^^^.
```
### Compressed approach
```
regroup_step_from_expr[((a&k)|((a&k)>>m)] = regroup_step(a, k, m)
    if k & (k>>m) == 0

... I didn't think further than this ...
```

## 14 Oct 2019
I learned how to do JTAG from python and upload and launch an ECP5 bitstream. ([Demo](https://gist.github.com/rrika/47e7ba6c8eb5414aa49ea2e6e9d95d46)) I also learned how to use the JTAGG element (mentioned in the [FPGA Libraries Reference Guide](http://www.latticesemi.com/-/media/LatticeSemi/Documents/UserManuals/EI2/FPGA_Libraries_Reference_Guide_311.pdf) but unlike JTAGA through JTAGF not documented) to expose data through the JTAG interface. What's unintuitive: the data in signal is delayed relative to the shift signal. I wasn't sure whether my logic should be on the positive or negative edge of the JTAG clock but both seem to work? The clock stops one cycle after the last bit of data. ([Demo](https://gist.github.com/rrika/74ab1bd892f616ed715c870f927d260e))

## 11 Oct 2019
Note to self: On Linux, compare whether two file descriptors are the same using kcmp. Compare whether two descriptors are opposite ends of the same pipe by doing readlink("/proc/self/fd/<number>") and comparing the results.

## 5 Oct 2019
A long while ago I was writing a converter of levels from [Sauerbraten/Cube 2](http://sauerbraten.org/) (octree-based) to [source engine](https://developer.valvesoftware.com/wiki/Category:Level_Design) (bsp-based). It kind of worked but had a critical flaw: Its exceeded [brush](https://developer.valvesoftware.com/wiki/Brush) limits or made the map compilation tools ([vbsp](https://developer.valvesoftware.com/wiki/VBSP)/[vvis](https://developer.valvesoftware.com/wiki/VVIS)) time out.

For a while I tried to approach it from an algorithmic perspective. How to intelligently merge brushes before even submitting them to the map compiler? But I eventually got stuck and thought, what if I bypassed those tools, made my own bsp directly from the octree. That would only replace the vbsp portion, vvis would still run. But as I was thinking about all this I felt curious about vvis as well, and had some ideas to make it run faster that I wanted to try.

I'm not going to write about this in detail just yet but I have put some links and notes on the [Visibility](https://github.com/rrika/notes/wiki/Visibility) page, and uploaded some code to [github.com/rrika/yvis](https://github.com/rrika/yvis). It takes a .prt file and runs (my understanding) of the vvis algorithm on it. The end goal however is to see whether I can use an [SMT](https://en.wikipedia.org/wiki/Satisfiability_modulo_theories) approach to shortcut similar visibility queries, as well increase accuracy. And then add nice things like multi-threading, etc.

Note: vvis traces back to quake's visibility precomputer but I never looked to find out how they differ. Algorithmically I expect them to be 95% the same.

## 3 Oct 2019
As you might already know, one of my goals is to make my own GPU. I'm very ambitious and I need to be careful to set achievable goals, to make a series of progressively more complex designs instead of jumping right to the final one.

So what parts of a GPU are optional? Vertex shaders are optional, you can precompute their work on the CPU. Fragment shaders are optional, you can just use combiners instead: a fixed number of texture inputs and vertex colors and predefined ways to combine them (eg. multiplication). Actually, you can also skip textures too, just write your UVs + texture ID to a buffer and later run a fullscreen pass that does all the texture lookups. Index buffers are optional (though not too hard to add and useful). You can also do without a depth buffer. Was it PS1 or PS2 that required the users to sort their triangles ahead of time? I think generation of UVs is the only feature after cutting which the advantage of a dedicated hardware unit becomes questionable. 

I already wrote a [rasterizer 1-2 years ago](https://gist.github.com/rrika/12bcfbdca6e6e6a1ddd2b20472e22d33) in Verilog before I had an FPGA, I ported it to my ECP5 later, with transmission of the framebuffer via serial and then UDP. It had nice [glitchy graphics](https://twitter.com/rrika9/status/1111449517566640130) when I was still working on some bugs :D. I was trying to figure out how to use the block ram on the chip, and it was easier to just render the image in slices just big enough to fit my memory. In theory I should have about 2mb on there (and 1GB more if I use the dram) but I messed up. And of course tiled rendering IS a thing but not at that scale.

I think the issue was related to there being [narrow criteria when yosys can map an array to bram](https://github.com/YosysHQ/yosys/blob/master/techlibs/ecp5/bram.txt), one of which is the number of ports (coresponding to the the maximum number of simultaneous accesses/addresses). I was just slightly above the limit  of two ports, with both the rasterizer writing into it (1 access to 4 bits), and scanout reading from it (2 accesses to 4 bits). The reason was that my serial connection wants its input data in units of 8.

This time I'll use [nmigen](https://github.com/m-labs/nmigen). I was looking for an excuse to learn [Chisel](https://www.chisel-lang.org/) (and consequently Scala) but to not change take on too many challenges at once I'll stick to the familiar thing (as using nmigen roughly feels like using a Verilog AST builder, except less likely to stab you in the back). I created a repo for the project five days ago: [github.com/rrika/gpu](https://github.com/rrika/gpu). So far I tried starting with the simplest thing I could think of: texture sampling with bilinear interpolation (yeah, yeah, I know it's too far ahead on the roadmap, I shouldn't). The math required is little more than: 
```
bilinear_interp(a, b, c, d, t, u):
  ab = a + t*(b-a)
  cd = c + t*(d-c)
  return ab + u*(cd-ab)
```
But that already took me about [a hundred lines of code](https://github.com/rrika/gpu/blob/6b75f766644a75d058f371499a9dd3245dbdad3e/gpu/sample.py#L25) and way too long to write. I could just written down these formulas, but that would mean taking up gates for three multiplications and additions, when I could just reuse one generic x+i*(y-x) module across three cycles. I can't help but thinking about it. I asked a friend who wrote systemverilog for a living to try and do it with fewer lines but her code wasn't significantly shorter. It just seems to be the nature of this language.
I don't want to start the yak-shave of writing my own HDL (compiler) but I might have a workaround I can do within nmigen. An object that represents the reusable part of the computation that I can call (as in python call) and that will set up the data flow automatically.

It's still too soon to worry about drivers but last year, I tried to find a way to make Mesa give me its vertex buffers without having to recompile it: https://gist.github.com/rrika/ae0dc8fa1715421ceab92623b60e7781

Some related links:
- [github.com/VerticalResearchGroup/miaow](https://github.com/VerticalResearchGroup/miaow) an implementation of AMDs ISA, only the compute portion though, so there's no rasterizer, etc.
- [github.com/asicguy/gplgpu](https://github.com/asicguy/gplgpu) I should check what they're up to

## 27 Sep 2019
I tried running Lattice's sample PCIe code and it worked. So what's the difference between that and the migen code I'm trying to use? I used `ecpunpack --input file.bit --textcfg file.config` to turn it into something more readable and looked for DCU, and put the my config file next to it to compare.

The settings for one DCU are split over several tiles (of types DCU0-DCU8). The config file generated by the nextpnr toolchain assigns all settings to all tiles, but each will only retain the bits it's responsible for. For example:
```
.tile_group MIB_R71C42:DCU0 MIB_R71C43:DCU1 MIB_R71C44:DCU2 MIB_R71C45:DCU3 MIB_R71C46:DCU4 MIB_R71C47:DCU5 MIB_R71C48:DCU6 MIB_R71C49:DCU7 MIB_R71C50:DCU8
word: DCU.CH0_AUTO_CALIB_EN 1
word: DCU.CH0_AUTO_FACQ_EN 1
word: DCU.CH0_BAND_THRESHOLD 000000
word: DCU.CH0_CALIB_CK_MODE 0
word: DCU.CH0_CC_MATCH_1 0110111100
word: DCU.CH0_CC_MATCH_2 0100011100
...
```
Compared to what it looks like when going back from a .bit file to a .config file:
```
.tile MIB_R71C42:DCU0
word: DCU.CH0_CC_MATCH_1 0110111100
word: DCU.CH0_CC_MATCH_2 0100011100
...

.tile MIB_R71C43:DCU1
word: DCU.CH0_REQ_EN 1
word: DCU.CH0_RPWDNB 1
...
```
So I knew I had to look under all DCU* sections to find my values, but some occurred in multiple blocks with differing values:
```
.tile MIB_R71C42:DCU0
word: DCU.CH0_UDF_COMMA_A 1110000011
...
.tile MIB_R71C43:DCU1
word: DCU.CH0_UDF_COMMA_A 1011111111
```
Turns out that even the bits of one setting can be split across tiles. Less misleadingly it should be:
```
.tile MIB_R71C42:DCU0
word: DCU.CH0_UDF_COMMA_A --10000011
...
.tile MIB_R71C43:DCU1
word: DCU.CH0_UDF_COMMA_A 10--------
```
(see https://symbiflow.github.io/prjtrellis-db/ECP5/tilehtml/DCU0.html#word_DCU.CH0_UDF_COMMA_A)

So… I learned something but I am still looking for the difference that breaks mine.

***
Even though I don't have connectivity yet, I wanted to see how I'd talk to my device from my laptop. User-mode access to pci seems to exist on Linux at least in the form of the `uio_pci_generic` module ([docs](https://www.kernel.org/doc/html/latest/driver-api/uio-howto.html)). Just as they asked, I ran:
```bash
modprobe uio_pci_generic
echo "1204 ec30" > /sys/bus/pci/drivers/uio_pci_generic/new_id
```
But dmesg showed some error: `can't enable device: BAR ... not claimed`. As [someone](https://stackoverflow.com/questions/46476844/pci-enable-device-fails-after-remove-rescan) on stackoverflow figured out, it's related to the class code.

```diff
--- a/Hardware/PCIe_x1/Versa_PCIeBasic/Source/ecp5/top_basic.v	2019-09-22 16:19:03.820631118 +0100
+++ b/Hardware/PCIe_x1/Versa_PCIeBasic/Source/ecp5/top_basic.v	2019-09-26 14:42:33.835929612 +0100
@@ -145,7 +145,7 @@
           .pcie_x1_vendor_id            ( 16'h1204   ),
           .pcie_x1_device_id            ( 16'hec30   ),
           .pcie_x1_rev_id               ( 8'h00      ),
-          .pcie_x1_class_code           ( 24'h000000 ),
+          .pcie_x1_class_code           ( 24'hff0000 ),
           .pcie_x1_subsys_ven_id        ( 16'h1204   ),
           .pcie_x1_subsys_id            ( 16'h3010   ),
           .pcie_x1_load_id              ( 1'b1       ),
```

## 15 Sep 2019
Another evening I try to figure out how to speak PCIe to my FPGA. I borrowed [some code from whitequark](https://github.com/whitequark/Yumewatari) but it won't establish a connection in my setup. The connecting LED flickers, my laptop becomes unresponsive until I reset the board. The project comes with some debug output that shows its way through the state machine, so I enhanced it with some extra information: the exact received words in certain states, and the values of four counters for how many TS1 and TS2 (fixed-sized pcie packets sent repeatedly during what they call "training") the circuit has ever sent or received.
```
received    TS1: 230572519
received    TS2:         0
transmitted TS1:   1004614
transmitted TS2: 308799201
```
I seem to never receive TS2 from my laptop. I have a theory that is… my laptop doesn't ever receive anything, so it just stays in the first stage forever, sending TS1. Idk how to diagnose this, dmesg is empty, the entire process is probably handled in a way the laptop CPU doesn't even notice (other than getting DoSed).

## 14 Sep 2019
Finally figured out why I couldn't get rid of the window decoration around Firefox. I launched xfce through xfce4-session instead of startxfce4, meaning XDG_CURRENT_DESKTOP doesn't get set and Firefox checks that against a whitelist.

## 13 Sep 2019
Now knowing that my ECP5 can be reconfigured while it's running I was thinking of possible applications or interesting projects around that. I don't know nextpnr's exact feature set yet but I assume I'll have to add some myself. I know you can restrict elements to be or not be in certain locations but I don't know how to make a subset of them be placed in the exact same position they were in a previous run (while not biasing it in a way that is optimal for the first configuration and worse for the second one).

I looked around the sources and UI and found that (unlike for the iCE40) the graphical overview had all the boxes but none of the connections. "I could add that maybe??" I thought. I'd need to have an idea where to put all the graphical elements though. I started looking at the pdfs and what the vendor tools (Diamond) do and what it looks like for iCE40. Diamond just draws one big switchbox rectangle and four smaller rectangles for pairs of LUTs, and most connections go through there. I was wondering if I can find some hidden structure in there. The pins in each of the four sets {A0, A1, A2, A3, B4, B5, B6, B7}, {B0, B1, B2, B3, A4, A5, A6, A7}, {C0, C1, C2, C3, D4, D5, D6, D7}, {D0, D1, D2, D3, C4, C5, C6, C7} have similar sets of sources but I can't see a way yet to use that information to make a better visualization. I also felt there's gotta be a better way to than load all that knowledge about the design space into my head, decide on one layout I like and distill it back into some hard to read C expressions. No one can reuse that. Also, shouldn't it be possible to find a nice arrangement of switchboxes and other visual elements automatically? I feel there's some optimization problem here but I don't know how to put it.

Even not knowing the exact positions of the wires, I patched nextpnr to draw a random line and it already slowed down a lot. I wondered about faster ways to draw the view. If I rasterized one cell at high resolution, instead of having three channels RGB, having one channel per visual element that can be hidden or colored (so basically, the alpha maps of all visual elements of a channel on separate layers) and then recombined these in a shader using a pre-downscaled version, I could side step all that. There are things to consider of course: at lower zoom levels it might be acceptable to conflate the visibility information of closely spaced lines. My intuition tells me there's a matrix factorization problem somewhere but the whole non-linearity through occlusion might mess it up… And ultimately from a design POV it makes sense for elements to get sligthly thicker when zooming out.

Paralyzed by the decision to do the yakshave of writing a DSL and/or layout tool for FPGA wirings or just take the easy route this time I stopped for the day. Wish I had more to show for this day, and more clarity in my head.

## 12 Sep 2019
I finally got frustrated enough with the lack of storage on my Android phone that I tried to figure out what's wrong. I connected with adb, poked around with some tools (`sm`, `cmd`, `pm`, `dumpsys` and `logcat`). As it turns out Android will try to free up memory before moving any app when memory is low, and falls over when it tries. I reported it [here](https://issuetracker.google.com/issues/140956414). This bug is in master and has been since last year, I don't know how no one noticed until now.

## 10 Sep 2019
Someone joked about making a compiler targeting Excel. I felt inspired to try for an hour. [Source code](https://gist.github.com/rrika/bc24d4e57791a6a46be0aab9dc371a5a). It doesn't handle nested loops but maybe I'll add that some time.

## 7 Nov 2018
I have some WH1000-XM2 noise cancelling headphones and was wondering how to control them via bluetooth (as the Android app does). I encountered some [weird behavior](https://twitter.com/rrika9/status/1060270708822106113) from pybluetooth and/or the linux bluetooth stack. Some queries to list what a device can do will return an empty list unless you pass magic values. By reading the decompiled Headphone Companion App I learned enough about the protocol to be able to [query the current volume](https://gist.github.com/rrika/4a4aefd420bee57ad32349128dfc1327).