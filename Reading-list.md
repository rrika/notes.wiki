PDFs that are interesting, and maybe some comments on one or the other.

# SAT

* [Inprocessing Rules](https://www.cs.helsinki.fi/u/mjarvisa/papers/jarvisalo-heule-biere.ijcar12.pdf)
* [Learning for Dynamic Subsumption](https://arxiv.org/pdf/0904.0029.pdf)

## Unsat proofs (TODO: find links)
* [Seminar decision procedures: Certification of SAT and unSAT proofs](https://www21.in.tum.de/teaching/decproc/SS16/material/1slides.pdf)
* Blocked Clause Elimination
* Everything You Always Wanted to Know About Blocked Sets (But Were Afraid to Ask)
* Verifying RUP Proofs of Propositional Unsatisfiability
* Verifying Refutations with Extended Resolution
* DRAT-trim: Efficient Checking and Trimming Using Expressive Clausal Proof
* Trimming while Checking Clausal Proofs
* Efficient Certified RAT Verification
* Super-Blocked Clauses / Local Redundancy in SAT: Generalizations of Blocked Clauses.
* PRuning Through Satisfaction
* What a Difference a Variable Makes
* Short Proofs Without New Variables

## Unsat cores

* [A Scalable Algorithm for Minimal Unsatisfiable Core Extraction](https://arxiv.org/pdf/cs/0605085.pdf)
* [AMUSE: A Minimally-Unsatisfiable Subformula Extractor](https://web.eecs.umich.edu/~karem/papers/Oh-DAC04.pdf)
* [Approximating minimal unsatisfiable subformulae by means of adaptive core search](https://core.ac.uk/download/pdf/81143640.pdf)

## Interpolants
* [Craig Interpolation in SAT and SMT](http://satsmt2014.forsyte.at/files/2014/01/interpolation_philipp.pdf)
* [DRUPing for Interpolants](https://www.cs.utexas.edu/users/hunt/FMCAD/FMCAD14/proceedings/19_gurfinkel.pdf)

## Sampling and counting (TODO: find links)
* On Parallel Scalable Uniform SAT Witness Generation
* Algorithms for Propositional Model Counting
* Improving implementation of SLS solvers for SAT and new heuristics for k-SAT with long clauses

## Symmetries and graphs
* [On the Quest for an Acyclic Graph](http://sat.inesc-id.pt/~mikolas/rcra-cyc-slides.pdf)
* [Symmetry and Satisfiability: An Update](http://alcom.ee.ntu.edu.tw/system/privatezone/meetingfile/201210041839101.pdf)
* [The Quest for Perfect and Compact Symmetry Breaking for Graph Problems](https://www.cs.utexas.edu/~marijn/talks/synasc16-talk.pdf)

## Other
* [MaxSAT Solving with SAT Oracles](http://materials.dagstuhl.de/files/15/15171/15171.JoaoMarques-Silva1.Slides.pdf)

# QBF/QSAT ("SAT with quantifiers")

## Resolution proofs

* On Unification of QBF Resolution-Based Calculi
* [Expansion-Based QBF Solving Without Recursion](https://arxiv.org/pdf/1807.08964.pdf)
* Unified QBF certification and its applications
* [Q-Resolution with Generalized Axioms](https://arxiv.org/pdf/1604.05994.pdf)

## Clausal proofs

* [QRAT+: Generalizing QRAT by a More Powerful QBF Redundancy Property](https://arxiv.org/pdf/1804.02908.pdf)
* [A Unified Proof System for QBF Preprocessing](https://www.cs.utexas.edu/~marijn/publications/qrat.pdf)
* Efficient Extraction of Skolem Functions from QRAT Proofs
* [Efficient Extraction of Skolem Functions from QRAT Proofs (slides)](https://www.cs.utexas.edu/users/hunt/FMCAD/FMCAD14/slides/QRAT-FMCAD.pdf)

## Clausal abstraction

* [CAQE: A Certifying QBF Solver](https://www.react.uni-saarland.de/publications/RT15.pdf)
* [Synthesis of Boolean Functions with Clausal Abstraction](https://arxiv.org/pdf/1808.08759.pdf)

## About dependencies

* [Integrating Dependency Schemes in Search-Based QBF Solvers](http://fmv.jku.at/papers/LonsingBiere-SAT10.pdf)
* Backdoor Sets of Quantified Boolean Formulas
* [Soundness of Q-resolution with dependency schemes](https://publik.tuwien.ac.at/files/publik_253433.pdf)

## DQBF

* HQSpre – An Effective Preprocessor for QBF and DQBF
* [Lifting QBF Resolution Calculi to DQBF](https://arxiv.org/pdf/1604.08058.pdf)
* [Reinterpreting Dependency Schemes: Soundness Meets Incompleteness in DQBF](http://eprints.whiterose.ac.uk/138399/1/10.1007_s10817-018-9482-4.pdf)
* Henkin Quantifiers and Boolean Formulae: A Certification Perspective of DQBF
* [iDQ: Instantiation-Based DQBF Solving](http://fmv.jku.at/papers/FroehlichKovasznaiBiereVeith-POS14.pdf)

## Tree decomposition based
* [Expansion-based QBF Solving on Tree Decompositions](https://www.dbai.tuwien.ac.at/proj/decodyn/dynqbf/articles/fi2019-dynqbf-v1.pdf)
* [Solving (Q)SAT Problems via Tree Decomposition
and Dynamic Programming](https://www.dbai.tuwien.ac.at/staff/woltran/amiens18.pdf)

## General/Other

* [Extracting and Checking Q-Resolution Proofs from a State-Of-The-Art QBF-Solver](http://fmv.jku.at/master/Niemetz-MasterThesis-2012.pdf)
* [Extracting and Validating Skolem/Herbrand Function-Based QBF Certificates](http://fmv.jku.at/master/Preiner-MasterThesis-2012.pdf)
* [Proof Complexity of
Quantified Boolean Formulas](http://fmv.jku.at/quantify15/Beyersdorff-QUANTIFY2015-slides.pdf)
* [Current trends in qbf solving](http://beyondnp.org/workshop16/invited/Janota-QBF.pdf)
* [DepQBF 6.0: A Search-Based QBF Solver Beyond Traditional QCDCL](https://arxiv.org/pdf/1702.08256.pdf)
* [On Propositional QBF Expansions and Q-Resolution](http://sat.inesc-id.pt/~mikolas/sat13talk.pdf)
* [Solving QBF with
Counterexample Guided Refinement](https://www.wklieber.com/papers/qbf-cegar-sat-2012.pdf)
* [Short Proofs for Some Symmetric Quantified Boolean Formulas](https://arxiv.org/pdf/1804.01437.pdf)
* [Exploiting Structure in an AIG Based QBF Solver](https://abs.informatik.uni-freiburg.de/papers/2009/PS_2009b.pdf)
* Are Short Proofs Narrow? QBF Resolution is not Simple.
* [Clause/Term Resolution and Learning in the Evaluation of Quantified Boolean Formulas](https://arxiv.org/pdf/1111.0860.pdf)

# Model Checking ("SAT through time")

* [SAT-Based Model Checking](http://satsmt2014.forsyte.at/files/2014/01/slidesSatBasedMc.pdf)
* K-Induction without Unrolling
* Checking Safety by Inductive Generalization of Counterexamples to Induction
* Better Generalization in IC3

# Reactive Synthesis ("SAT with quantifiers through time")

* SAT-Based Methods for Circuit Synthesis
* Demiurge: A SAT-Based Synthesis Tool
* AbsSynthe: abstract synthesis from succinct safety specifications
* SAT-Based Synthesis Methods for Safety Specs
* A SAT-Based Counterexample Guided Method for Unbounded Synthesis

# Other

## Function decomposition

* [QBF-Based Boolean Function Bi-Decomposition](https://arxiv.org/pdf/1112.2313.pdf)
* [Bi-Decomposing Large Boolean Functions via Interpolation and Satisfiability Solving](https://www.csie.ntu.edu.tw/~b91076/spartan/About_Me_files/dac08-bd.pdf)
* [An Algorithm for Bi-Decomposition of Logic Functions](http://web.cecs.pdx.edu/~mperkows/PerkowskiGoogle/an-algorithm-for-bi.pdf)

## Set covering / logic minimization (TODO: find links)

* Implicit Prime Cover Computation: An Overview
* A New Viewpoint on Two-Level Logic Minimization
* Multiple-Valued Logic Minimization for PLA Synthesis
* SAT-Based Optimization with Don’t-Cares Revisited
* An Efficient Heuristic Approach to Solve the Unate Covering Problem
* On Solving Covering Problems
* Two-level logic minimization: an overview

## Quantifiers in SMT

* Complete instantiation for quantified formulas in Satisfiability Modulo Theories

## Machine Learning
* [End-to-End Differentiable Proving](https://arxiv.org/pdf/1705.11040.pdf)
* [DeepProbLog: Neural Probabilistic Logic Programming](https://arxiv.org/pdf/1805.10872.pdf)

## Constraint Solving

* [Scheduling and SAT](http://web.emn.fr/x-info/cpaior-2012/uploads/slides%20master%20class/5-scheduling-Hebrard.pdf)
* [Global Constraint Catalog: cumulative](https://sofdem.github.io/gccat/gccat/Ccumulative.html)
* [Edge Finding Filtering Algorithm for Discrete Cumulative Resources in O(kn log n)](http://vilim.eu/petr/cp2009.pdf)
* [Simple and Scalable Time-Table
Filtering for the Cumulative Constraint](https://www.info.ucl.ac.be/~pschaus/assets/publi/cp2015_cumulative.pdf)
