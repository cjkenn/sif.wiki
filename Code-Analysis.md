# Analysis
`sifc_analysis` provides some code analysis prior to execution (or further translation). This is useful for experimenting with some traditional compiler backend algorithms, like CFG construction, SSA construction, optimizations, register allocation, and other fun things.

## Control Flow Graph (CFG) Construction
To enable further analysis, sif has to take its linear, three address bytecode and convert it into a valid [control flow graph](https://en.wikipedia.org/wiki/Control-flow_graph) (CFG). The resulting graph requires two major features:
1. Instructions should be placed into [basic blocks](https://en.wikipedia.org/wiki/Basic_block), and blocks should be split correctly at the appropriate instructions.
2. Edges should connect blocks where program control can flow from one block to another.

Sif uses the following algorithm to build its CFG:
1. The bytecode compiler generates instructions that contain labels. Labels are used as arguments for `jmp` instructions, and they also provide us a convenient way to determine how to build basic blocks. Iterating through the instructions in the program, we compare labels. If we find a pair of instructions with different labels, we can mark the second instruction in that pair as a `leader`. A leader instruction is one that can be the first instruction in a block. While constructing the CFG, when we encounter leader instructions, we create a new block for them. When we _don't_ encounter a leader instruction (ie. the labels for two instructions are the same), we simply insert that instruction into the current block.
2. Once our blocks are created and filled with instructions, we need to connect them with the appropriate edges. In sif, we determine edges in three separate cases:
    1. An unconditional `jmp`. We get the target block from the `jmp` instruction arguments, and add an edge from the current block to the target block.
    2. A conditional `jmp`. While almost the same as the unconditional `jmp`, in this case we need to add outgoing edges to two blocks: one for when the condition is true, and another when the condition is false, assuming those targets are different.
    3. Instruction fallthrough. When we simply find that labels change between instructions, this indicates that if the program is followed linearly, we will move between blocks. We must insert an edge for these blocks as well.

The following pseudocode illustrates this process:
```
instrs <- []SifInstruction array of size n
blocks <- []SifBlock
for i <- 1 to n:
  if instrs[i].label != instrs[i-1].label:
    block <- new SifBlock containing instrs[i]
    append block to blocks list
  else:
    add instrs[i] to current block

for i <- 1 to n:
  if instrs[i] is unconditional jmp:
    add an edge from block instrs[i].source to block instrs[i].target
  else if instrs[i] is conditional jmp:
    add an edge from block instrs[i].source to block instrs[i].target_if_true
    add an edge from block instrs[i].source to block instrs[i].target_if_false
  else if instrs[i].label != instrs[i-1].label:
    add an edge from block instrs[i-1] to block instrs[i]
```
The CFG construction code is located in [cfg.rs](https://github.com/cjkenn/sif/blob/master/sifc_analysis/src/cfg.rs#L37).

### Potential Drawbacks
One issue here is that blocks might be split too readily. For example, the bytecode compiler may generate instructions with labels that differ, but could actually be the same, at least from a control flow perspective. In this case, we create two blocks `a` and `b`, but the program always flows from `a` to `b`, which means we could actually get by with one block. Thus, this algorithm is not guaranteed to produce the minimum amount of blocks.



## SSA Construction
The `ssa` package within the `sifc_analysis` crate includes an SSA builder to generate programs in SSA form, given a valid control flow graph. The builder implements the algorithm outlined by Cytron et al., found [here](https://www.cs.utexas.edu/~pingali/CS380C/2010/papers/ssaCytron.pdf). Cooper's [Engineering a Compiler](https://www.amazon.ca/Engineering-Compiler-Keith-Cooper/dp/012088478X) is also used a reference, particularly Ch.9 in the 2nd ed. There are certainly other reasonable ways to compute SSA form, for example [here](https://link.springer.com/chapter/10.1007/3-540-46423-9_8) and [here](https://pp.ipd.kit.edu/uploads/publikationen/braun13cc.pdf), but they are not used in sif.