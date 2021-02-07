# CFG Dominance

## Prerequisite Knowledge
1. [Sif's CFG](https://github.com/cjkenn/sif/wiki/Control-Flow-Graph-Construction)
2. [SSA Form](https://en.wikipedia.org/wiki/Static_single_assignment_form)

## Dominators
The first step in converting to SSA form is to calculate dominance lists. A block `a` in a CFG dominates a block `b` if and only if `a` lies on every path from the entry node to `b`, _including `b` itself_. Informally, `a` must be visited before `b` in every graph traversal starting from the entry node. Dominance is encoded into each `SifBlock`, in the [dom_set](https://github.com/cjkenn/sif/blob/master/sifc_analysis/src/block.rs#L39) field. The dominance set is annotated as `DOM(n)`, and `b0` indicates the entry block in the CFG.

To compute dominance sets for each block, we set initial conditions such that:
1. `DOM(b0) = {b0}`: the dominance set for the entry node is the entry node itself.
2. For all blocks `bi` not equal `b0`, `DOM(bi) = the set of all nodes`
3. Each block contains a list of graph predecessors.

Then, we get dominance for a block `b` by calculating the intersection of the dominance sets of each predecessor of `b`, and then performing a union of that intersection with `b` (since dominance of a block includes the block itself). This corresponds to the following equation:

DOM(b) = {b} &cup; ( &cap; DOM(a), for all preds a )

Sif uses the iterative dominance solver provided in Engineering a Compiler, 2nd Ed., pp.479. The following pseudocode illustrates the process:
```
blocks <- []SifBlock, list of all blocks in CFG
blocks[0].dom = {blocks[0]}
for i from 1 to n:
  blocks[i].dom = {all other blocks}

changed <- true
while changed:
  changed <- false
  for i from 1 to n:
    pred_dom_intersection <- intersection of all DOM sets in blocks[i].preds
    temp_set <- blocks[i] union with pred_dom_intersection
    if temp_set != blocks[i].dom_set:
      blocks[i].dom_set <- temp_set
      changed <- true
```
In each iteration, we continue to shrink the DOM set for each block. The while loop will terminate once we perform a full iteration of each block and no DOM set is changed. The code for performing this in sif is located in [dom](https://github.com/cjkenn/sif/blob/master/sifc_analysis/src/dom.rs#L27).

## Immediate Dominators
An immediate dominator is the block `a` in a block `b`'s dominance set that is closest to `b` in the CFG, not including `b` itself. The term closest, in this context, refers to the nearest distance in a CFG traversal. Each `SifBlock` contains an [idom](https://github.com/cjkenn/sif/blob/master/sifc_analysis/src/block.rs#L43) field, containing the block's immediate dominator, if it exists. Immediate dominators do not exist for blocks that have either of the following conditions:
1. The block's dominance set is empty.
2. The block's dominance set contains only the block itself.

To find immediate dominators, sif simply looks at each block's `dom_set`, and extracts the `BlockID` closest to the current block:
```
for each block b:
  idom_id <- MIN_INT
  changed <- false
  for each block d in b.dom_set:
    if d != b:
      idom_id <- max(idom_id, d.id)
      changed <- true
  if changed:
    b.idom <- blocks[idom_id]
```
The [idom_calc](https://github.com/cjkenn/sif/blob/master/sifc_analysis/src/dom.rs#L73) function performs these steps.

## Dominance Frontiers
From [wikipedia](https://en.wikipedia.org/wiki/Static_single_assignment_form), a dominance frontier is defined as:

> a node B is in the dominance frontier of a node A if A does not strictly dominate B,
> but does dominate some immediate predecessor of B, or if node A is an immediate predecessor
> of B, and, since any node dominates itself, node A dominates itself, and as a result
> node A is in the dominance frontier of node B.

Even more informally, the dominance frontier of a block `b` indicates the subsequent blocks where dominance ends. That is, it contains the first blocks that are reachable from `b` that `b` _does not_ dominate, for each path on the CFG that leaves `b`.

To compute dominance frontiers, we first identify join points in the CFG, where paths converge. When we find a block `b` at a join point, we examine the immediate predecessors of `b` for suitable dominance frontier blocks. If the predecessor block `p` is not an immediate dominator of `b`, we add `b` to the dominance frontier set for `p`. We continue this process for immediate predecessors of `p`, until we reach the immediate dominator of `b`. This algorithm is defined in [A Simple, Fast Dominance Algorithm](https://www.cs.rice.edu/~keith/EMBED/dom.pdf). The following pseudocode describes the steps, from Engineering A Compiler, 2nd Ed., pp.499:
```
for each block b in blocks:
  b.dom_front <- {}

for each block b in blocks:
  if b.preds.length > 1:
    for each pred p in b.preds:
      runner <- p
      while runner != b.idom:
        runner.dom_front = runnder.dom_front union b
        runner = runner.idom
```

sif implements this algorithm in the [dom_front_calc](https://github.com/cjkenn/sif/blob/master/sifc_analysis/src/dom.rs#L99) method.

