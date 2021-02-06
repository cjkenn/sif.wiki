# Sif's Control Flow Graph (CFG)

This document assumes some knowledge of the following topics:
1. [Control Flow Graphs](https://en.wikipedia.org/wiki/Control-flow_graph)
2. [Basic Blocks](https://en.wikipedia.org/wiki/Basic_block)
3. [Three Address Code](https://en.wikipedia.org/wiki/Three-address_code)

It might help to look at [sif's bytecode instructions](https://github.com/cjkenn/sif/blob/master/sifc_bytecode/README.md) as well (particularly `jmpt`, `jmpf`, and `jmpa`, since they are referenced below).

## SifBlock and SifBlockRef
The [SifBlock](https://github.com/cjkenn/sif/blob/master/sifc_analysis/src/block.rs#L19) struct represents a basic block. It is represented by its `id` field, and contains a vector of instructions as its main data. There is also additional CFG information encoded into each block, such as dominance data, outgoing edges, and predecessor blocks.

In general, sif doesn't use `SifBlock` directly, but rather a reference to blocks using `Rc` and `RefCell`:
```rust
pub(crate) type SifBlockRef = Rc<RefCell<SifBlock>>;
```
This enables mutability when traversing the CFG, notably for adding edges to the `edges` vector. This is a fairly common rust pattern, and is described in the rust book's [interior mutability section](https://doc.rust-lang.org/book/ch15-05-interior-mutability.html). For graph specific use, see this [example repo](https://github.com/nrc/r4cppp/blob/master/graphs/README.md). The `new()` function in the `SifBlock` struct returns a `SifBlockRef`.

## CFG
Sif's [CFG](https://github.com/cjkenn/sif/blob/master/sifc_analysis/src/cfg.rs#L12) contains a list of `SifBlockRef`'s, as well as a reference to the entry node of the graph. Nodes in the graph can be referenced by either structure: for traversals, it's easier to get the entry node reference and traverse in a standard DFS/BFS fashion. To get nodes by their `id` field, or get references to nodes anywhere in the graph, the vector of blocks can be used.

## Construction
To enable further analysis, sif has to take its linear, three address bytecode and convert it into a valid control flow graph. The resulting graph requires two major features:
1. Instructions should be placed into `SifBlock`s, and instructions with different labels should be placed into different blocks.
2. Edges should connect blocks where program control can flow from one block to another.

Sif uses the following algorithm to build its CFG:
1. The bytecode compiler generates instructions that contain labels. Labels are used as arguments for `jmp` instructions, and they also provide us a convenient way to determine how to build basic blocks. We iterate through the instruction vector, comparing pairs of instruction labels. If we find a pair of instructions with different labels, we can mark the second instruction in that pair as a `leader`. A leader instruction will become the first instruction in a block. While constructing the CFG, when we encounter leader instructions, we create a new block for them. When we _don't_ encounter a leader instruction (ie. the labels for two instructions are the same), we simply insert that instruction into the current block.
2. Once our blocks are created and filled with instructions, we need to connect them with the appropriate edges. In sif, we determine edges in three separate cases:
    1. An unconditional `jmp`. We get the target block from the `jmp` instruction arguments, and add an edge from the current block to the target block.
    2. A conditional `jmp`. In this case we need to add outgoing edges to two blocks: one for when the condition is true, and another when the condition is false, assuming those targets are different.
    3. Instruction fallthrough. When we simply find that labels change between instructions, this indicates that if the program is followed linearly, we will move between blocks. We must insert an edge for these blocks as well.

The following pseudocode illustrates this process:
```
instrs <- []SifInstruction array of size n
blocks <- []SifBlock
current block <- blocks[0]
for i <- 1 to n:
  if instrs[i].label != instrs[i-1].label:
    b <- new SifBlock containing instrs[i]
    append b to blocks list
    current block <- b
  else:
    add instrs[i] to current block

for i <- 1 to n:
  if instrs[i] is unconditional jmp:
    add an edge from instrs[i].source to instrs[i].target
  else if instrs[i] is conditional jmp:
    add an edge from instrs[i].source to instrs[i].target_if_true
    add an edge from instrs[i].source to instrs[i].target_if_false
  else if instrs[i].label != instrs[i-1].label:
    add an edge from instrs[i-1] to instrs[i]
```
The CFG construction implementation is located in [cfg.rs](https://github.com/cjkenn/sif/blob/master/sifc_analysis/src/cfg.rs#L37).

## Block Splitting
One issue here is that blocks might be split too readily. Consider the following program:
```
a:
	 ldn y r0
	 ldn x r1
	 sub r0 r1 r2
	 str r2 y
b:
	 nop
	 incrr r1
	 str r1 x
	 gt r1 r2 r3
	 jmpt r3 a
```
In this case, we create two blocks `a` and `b`, but the program _always_ flows from `a` to `b`, _and_ `b` is not a jump target from any other block. This means we could actually do with one block, `a`:
```
a:
	 ldn y r0
	 ldn x r1
	 sub r0 r1 r2
	 str r2 y
	 nop
	 incrr r1
	 str r1 x
	 gt r1 r2 r3
	 jmpt r3 a
```

Note that this is mitigated by carefully choosing labels in the bytecode compiler, which makes this situation more rare. Nonetheless, the CFG construction algorithm is not guaranteed to produce the minimum amount of blocks, given any valid sequence of instructions.