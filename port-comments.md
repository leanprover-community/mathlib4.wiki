```
# This file is for free-form comments related to porting mathlib3 files to mathlib4.
# For each file, there is a helpful explanation such as 'WIP @digama' or 'Blocked by ring tactic'.
```

```
algebra.group_with_zero.default: do not port default files
algebra.order.ring.with_top: depends on porting the lift tactic.
algebra.ring.default: do not port default files
algebra.ring.equiv: WIP @ADedecker 
category_theory.bicategory.basic: 'depends on slice tactic'
data.int.gcd: not really ready before Algebra.GroupPower.Lemmas lands
data.list.basic: 'mathlib4#966'
data.mllist: 'probably not needed'
data.nat.choose.central: depends on the decide! tactic
data.nat.with_bot: depends on tauto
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
order.circular: 'waiting on tauto; WIP @thorimur'
order.complete_boolean_algebra: WIP @ADedecker
```