```
# This file is for free-form comments related to porting mathlib3 files to mathlib4.
# For each file, there is a helpful explanation such as 'WIP @digama' or 'Blocked by ring tactic'.
```

```
algebra.group.default: do not port default files
algebra.group_power.default: do not port default files
algebra.group_with_zero.default: do not port default files
algebra.hom.centroid: WIP @maxwell-thum
algebra.order.floor: only needs linter fixes!
algebra.order.lattice_group: Blocked by mathlib4#1149 Issue with to_additive
algebra.order.nonneg.ring: Blocked by difficult to diagnose timeout
algebra.order.ring.with_top: depends on porting the lift tactic.
algebra.punit_instances: Blocked by two to_additive PRs
algebra.ring.default: do not port default files
category_theory.bicategory.basic: 'depends on slice tactic'
category_theory.equivalence: 'depends on obviously and slice tactic'
control.bifunctor: ' blocked on @[higher_order] attr'
control.monad.writer: 'needs control_laws_tac?'
control.random: 'ad hoc port exists'
control.simp_set: 'ad hoc port exists'
control.writer: 'ad hoc port exists'
data.array.basic: 'ad hoc port exists'
data.array.defs: 'ad hoc port exists'
data.binary_heap: 'ad hoc port exists'
data.byte_array: 'ad hoc port exists'
data.equiv.functor: 'ad hoc port exists'
data.fin.basic: 'mathlib4#1084 4 linter errors left'
data.finset.basic: 'ad hoc port exists'
data.fintype.basic: 'ad hoc port exists'
data.hashmap: 'ad hoc port exists'
data.kvmap: 'ad hoc port exists'
data.list.big_operators.basic: 'Blocked by mathlib4#1149 Issue with to_additive'
data.list.card: 'ad hoc port exists'
data.list.chain: 'ad hoc port exists'
data.list.nodup: 'ad hoc port exists'
data.list.pairwise: 'ad hoc port exists'
data.list.perm: 'ad hoc port exists'
data.list.range: 'ad hoc port exists'
data.mllist: 'probably not needed'
data.multiset.basic: 'ad hoc port exists'
data.multiset.nodup: 'ad hoc port exists'
data.nat.choose.central: depends on the decide! tactic
data.nat.sqrt_norm_num: 'meta code, do not port directly, instead rewrite the tactic'
data.rbmap.basic: WIP @digama
data.rbmap.default: WIP @digama
data.rbtree.basic: WIP @digama
data.rbtree.default_lt: WIP @digama
data.rbtree.default: WIP @digama
data.rbtree.find: WIP @digama
data.rbtree.init: WIP @digama
data.rbtree.insert: WIP @digama
data.rbtree.main: WIP @digama
data.rbtree.min_max: WIP @digama
data.set.intervals.default: do not port default files
data.set.intervals.iso_Ioo: 'Waiting on tactic field_simp'
data.set.pointwise.basic: 'waiting for lean 4 PR 2008'
data.sigma.default: do not port default files
data.string.defs: 'ad hoc port exists'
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
order.circular: 'waiting on tauto; WIP @thorimur'
order.default: do not port default files
order.hom.bounded: Blocked by type class issue. Impossible to satisfy the linter
order.omega_complete_partial_order: hopefully fixed by bump to nightly-2023-01-06
```