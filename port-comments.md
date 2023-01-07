```
# This file is for free-form comments related to porting mathlib3 files to mathlib4.
# For each file, there is a helpful explanation such as 'WIP @digama' or 'Blocked by ring tactic'.
```

```
algebra.hom.centroid: WIP @maxwell-thum
algebra.group.default: do not port default files
algebra.group_power.default: do not port default files
algebra.group_with_zero.default: do not port default files
algebra.order.lattice_group: Blocked by mathlib4#1149 Issue with to_additive
algebra.order.floor: only needs linter fixes!
algebra.order.nonneg.ring: Blocked by difficult to diagnose timeout
algebra.order.ring.with_top: depends on porting the lift tactic.
algebra.punit_instances: Blocked by two to_additive PRs
algebra.ring.default: do not port default files
category_theory.bicategory.basic: 'depends on slice tactic'
category_theory.equivalence: 'depends on obviously and slice tactic'
control.bifunctor: ' blocked on @[higher_order] attr'
control.monad.writer: 'needs control_laws_tac?'
data.fin.basic: 'mathlib4#1084 4 linter errors left'
data.list.big_operators.basic: 'Blocked by mathlib4#1149 Issue with to_additive'
data.mllist: 'probably not needed'
data.nat.choose.central: depends on the decide! tactic
data.nat.sqrt_norm_num: 'meta code, do not port directly, instead rewrite the tactic'
data.rbmap.basic: WIP @digama
data.rbmap.default: WIP @digama
data.rbtree.basic: WIP @digama
data.rbtree.default: WIP @digama
data.rbtree.default_lt: WIP @digama
data.rbtree.find: WIP @digama
data.rbtree.init: WIP @digama
data.rbtree.insert: WIP @digama
data.rbtree.main: WIP @digama
data.rbtree.min_max: WIP @digama
data.sigma.default: do not port default files
data.set.intervals.default: do not port default files
data.set.intervals.iso_Ioo: 'Waiting on tactic field_simp'
data.set.pointwise.basic: 'waiting for scoped instance attributes'
order.circular: 'waiting on tauto; WIP @thorimur'
order.default: do not port default files
order.hom.bounded: Blocked by type class issue. Impossible to satisfy the linter
order.omega_complete_partial_order: blocked by lean4 issue 1937 (re simp)
```