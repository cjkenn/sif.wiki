# SSA Construction

The `ssa` directory within the `sifc_analysis` crate includes an [SSA builder](https://github.com/cjkenn/sif/blob/master/sifc_analysis/src/ssa/builder.rs#L12) to generate a graph based IR in SSA form. The builder requires a valid control flow graph as input, the details of which can be found in the wiki [here](https://github.com/cjkenn/sif/wiki/Control-Flow-Graph-Construction). SSA construction implements the algorithm outlined by Cytron et al., found in [this paper](https://www.cs.utexas.edu/~pingali/CS380C/2010/papers/ssaCytron.pdf). Cooper's [Engineering a Compiler](https://www.amazon.ca/Engineering-Compiler-Keith-Cooper/dp/012088478X) is also used a reference, particularly Ch.9. 

There are certainly other reasonable (and possibly more efficient) ways to compute SSA form, for example [here](https://link.springer.com/chapter/10.1007/3-540-46423-9_8) and [here](https://pp.ipd.kit.edu/uploads/publikationen/braun13cc.pdf), but they are not used in sif.

## Prerequisite Knowledge
1. [Sif's CFG](https://github.com/cjkenn/sif/wiki/Control-Flow-Graph-Construction)
2. [SSA Form](https://en.wikipedia.org/wiki/Static_single_assignment_form)

## Dominance