```
# This file is for free-form comments related to porting mathlib3 files to mathlib4.
# For each file, there is a helpful explanation such as 'WIP @digama0' or 'Blocked by ring tactic'.
# There is no need to mention the mathlib4 porting PR, as this is tracked in the other data file.

# Do not use `:` in a comment, or wrap the entire comment in `""`.
```

```
algebra.big_operators.norm_num: >
  @Vierkantor work in progress on `norm_num-bigop` branch
algebraic_geometry.open_immersion: >
  please wait for mathlib3#19149
control.simp_set: 'ad hoc port exists'
data.array.basic: 'ad hoc port exists, we should port completely in terms of the new Array'
data.array.defs: 'ad hoc port exists, we should port completely in terms of the new Array'
data.array.lemmas:
  message: 'port (perhaps already in Std), but in terms of the new Array'
data.binary_heap: 'ad hoc port exists'
data.buffer.basic: 'not needed'
data.byte_array: 'ad hoc port exists'
data.equiv.functor: 'ad hoc port exists'
data.fintype.array:
  message: 'port, but completely rewrite in terms of the new array'
data.hashmap: 'not needed, ad hoc port exists'
data.json:
  message: is ported to `Mathlib.Lean.Json`
  should_port: false
data.kvmap: 'ad hoc port exists'
data.list.card: 'ad hoc port exists'
data.mllist: 'probably not needed'
data.polynomial.cancel_leads: 'Relies on `compute_degree_le` tactic which is not yet implemented'
data.set.pointwise.smul: Only minor fixes to to_additive required
data.string.defs: 'ad hoc port exists, WIP @chabulhwi'
data.string.Lemmas: 'ad hoc port exists'
data.uint: 'ad hoc port exists'
data.union_find: 'ad hoc port exists'
init.algebra.classes: 'ad hoc port exists'
init.algebra.functions: 'ad hoc port exists'
init.algebra.order: 'ad hoc port exists'
init.align: 'ad hoc port exists'
init.cc_lemmas: 'ad hoc port exists'
init.classical: 'ad hoc port exists'
init.control.combinators: 'ad hoc port exists'
init.core: 'ad hoc port exists'
init.data.bool.basic: 'ad hoc port exists'
linear_algebra.matrix.schur_complement: >
  Please wait for mathlib3#18843
logic.equiv.array:
  message: 'port, but rewrite in terms of the new array'
set_theory.game.pgame: 'Contains a local tactic `pgame_wf_tac`'
topology.tactic:
  message: Contains the `continuity` tactic, which is now in `Tactic.Continuity`
  should_port: false
analysis.convex.cone.proper: 'Please wait for mathlib3#19008'
```