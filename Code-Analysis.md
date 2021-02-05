# Analysis
`sifc_analysis` provides some code analysis prior to execution. This is useful for experimenting with some traditional compiler backend algorithms, like CFG construction, SSA construction, optimizations, register allocation, and other fun things. At the moment, there isn't much there yet, but more is planned.

## SSA Construction
The `ssa` package within the `sifc_analysis` crate includes an SSA builder to generate programs in SSA form, given a valid control flow graph. The builder implements the algorithm outlined by Cytron et al., found [here](https://www.cs.utexas.edu/~pingali/CS380C/2010/papers/ssaCytron.pdf). Cooper's [Engineering a Compiler](https://www.amazon.ca/Engineering-Compiler-Keith-Cooper/dp/012088478X) is also used a reference, particularly Ch.9 in the 2nd ed. There are certainly other reasonable ways to compute SSA form, for example [here](https://link.springer.com/chapter/10.1007/3-540-46423-9_8) and [here](https://pp.ipd.kit.edu/uploads/publikationen/braun13cc.pdf).

### Control Flow Graph Construction
First, sif has to take its linear, three address bytecode and convert it into a valid control flow graph as an input to the SSA builder. The resulting graph requires two major features:
1. Instructions should be placed into [basic blocks](https://en.wikipedia.org/wiki/Basic_block), and blocks should be split correctly at the appropriate instructions.
2. Edges should connect blocks where program control can flow from one block to another.

Sif uses the following algorithm to build its CFG:
1. The bytecode compiler generates instructions that contain labels. Labels are used as arguments for `jmp` instructions, and they also provide us a convenient way to determine how to build basic blocks. Iterating through the instructions in the program, we compare labels. If we find a new label, we can mark that instruction as a `leader`, or one that might be the start of a new block. While constructing the CFG, when we encounter leader instructions, we create a new block for them.
2. 