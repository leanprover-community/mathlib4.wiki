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
analysis.convex.cone.proper: 'Please wait for mathlib3#19008'
data.array.basic: 'ad hoc port exists, we should port completely in terms of the new Array'
data.array.defs: 'ad hoc port exists, we should port completely in terms of the new Array'
data.array.lemmas:
  message: 'port (perhaps already in Std), but in terms of the new Array'
data.buffer.basic: 'not needed'
data.equiv.functor: 'ad hoc port exists'
data.fintype.array:
  message: 'port, but completely rewrite in terms of the new array'
data.list.card: 'ad hoc port exists'
data.polynomial.cancel_leads: 'Relies on `compute_degree_le` tactic which is not yet implemented'
init.data.bool.basic: 'ad hoc port exists'
linear_algebra.matrix.schur_complement: >
  Please wait for mathlib3#18843
logic.equiv.array:
  message: 'port, but rewrite in terms of the new array'
```