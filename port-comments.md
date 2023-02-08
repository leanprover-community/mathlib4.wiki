```
# This file is for free-form comments related to porting mathlib3 files to mathlib4.
# For each file, there is a helpful explanation such as 'WIP @digama0' or 'Blocked by ring tactic'.
# There is no need to mention the mathlib4 porting PR, as this is tracked in the other data file.
```

```
algebra.add_torsor: blocked by dangerous instances
algebra.big_operators.default:
  message: do not port default files
  should_port: false
algebra.group.default:
  message: do not port default files
  should_port: false
group_theory.group_action.default:
  message: do not port default files
  should_port: false
algebra.group_power.default:
  message: do not port default files
  should_port: false
algebra.group_with_zero.default:
  message: do not port default files
  should_port: false
algebra.module.default:
  message: do not port default files
  should_port: false
algebra.order.nonneg.ring: Blocked by difficult to diagnose timeout
algebra.order.to_interval_mod: Would be nice to finish mathlib3#17743 first
algebra.ring.default:
  message: do not port default files
  should_port: false
algebra.quaternion: 'please wait for mathlib3#18382, mathlib3#18347'
algebra.triv_sq_zero_ext: 'please wait for mathlib3#18384'
category_theory.bicategory.basic: 'depends on slice tactic'
category_theory.equivalence: 'depends on obviously and slice tactic'
combinatorics.catalan: 'please wait for mathlib3#16583'
control.bifunctor: ' blocked on @[higher_order] attr'
control.monad.writer: 'needs control_laws_tac?'
control.random: 'ad hoc port exists'
control.simp_set: 'ad hoc port exists'
control.traversable.default:
  message: do not port default files
  should_port: false
control.writer: 'ad hoc port exists'
data.array.basic: 'ad hoc port exists'
data.array.defs: 'ad hoc port exists'
data.binary_heap: 'ad hoc port exists'
data.byte_array: 'ad hoc port exists'
data.equiv.functor: 'ad hoc port exists'
data.fin.basic: 'mathlib4#1084 ; waiting for backport of algebraic instances on `fin n` to mathlib3 (https://github.com/leanprover-community/mathlib/pull/18107)'
data.fin.tuple.default:
  message: do not port default files
  should_port: false
data.finite.default:
  message: do not port default files
  should_port: false
data.finset.basic: 'mathlib4#1555 ; ad hoc port exists'
data.finsupp.basic: 'Please wait for mathlib3#17012'
data.fintype.basic: 'ad hoc port exists'
data.fintype.quotient: 'please wait for [this Zulip thread](https://leanprover.zulipchat.com/#narrow/stream/217875-Is-there-code-for-X.3F/topic/quotient.2Elift_on_family/near/286096782) to resolve'
data.hashmap: 'ad hoc port exists'
data.kvmap: 'ad hoc port exists'
data.list.card: 'ad hoc port exists'
data.list.of_fn: Would be nice to finish mathlib3#18192 first
data.list.pairwise: 'ad hoc port exists'
data.list.perm: mathlib4#1478 ; WIP @JamesGallicchio
data.list.range: 'mathlib4#1463 ; ad hoc port exists'
data.matrix.basic: 'Likely to be annoying without leanprover/lean4#2042'
data.mllist: 'probably not needed'
data.multiset.basic: 'mathlib4#1491 ; ad hoc port exists'
data.multiset.functor: mathlib4#1790 ; WIP; `control_laws_tac` would be useful for this
data.multiset.nodup: 'ad hoc port exists'
data.nat.choose.central: depends on the decide! tactic
data.nat.prime_norm_num: 'meta code, do not port directly, instead rewrite the tactic'
data.nat.sqrt_norm_num: 'meta code, do not port directly, instead rewrite the tactic'
data.rat.default:
  message: do not port default files
  should_port: false
data.rbmap.basic: WIP @digama0
data.rbmap.default: WIP @digama0
data.rbtree.basic: WIP @digama0
data.rbtree.default_lt: WIP @digama0
data.rbtree.default: WIP @digama0
data.rbtree.find: WIP @digama0
data.rbtree.init: WIP @digama0
data.rbtree.insert: WIP @digama0
data.rbtree.main: WIP @digama0
data.rbtree.min_max: WIP @digama0
data.seq.seq: merge mathlib#18284 first
data.set.intervals.default:
  message: do not port default files
  should_port: false
data.set.pointwise.smul: Only minor fixes to to_additive required
data.sigma.default:
  message: do not port default files
  should_port: false
data.string.defs: 'ad hoc port exists'
data.string.Lemmas: 'ad hoc port exists'
data.uint: 'ad hoc port exists'
data.union_find: 'ad hoc port exists'
group_theory.submonoid.default:
  message: do not port default files
  should_port: false
init.algebra.classes: 'ad hoc port exists'
init.algebra.functions: 'ad hoc port exists'
init.algebra.order: 'ad hoc port exists'
init.align: 'ad hoc port exists'
init.cc_lemmas: 'ad hoc port exists'
init.classical: 'ad hoc port exists'
init.control.combinators: 'ad hoc port exists'
init.core: 'ad hoc port exists'
init.data.bool.basic: 'ad hoc port exists'
lean_core.data.dlist: 'Waiting on tactic abstract'
logic.equiv.array: 'currently contains `d_array`s which I believe are not in Lean 4; maybe see `data.array.lemmas` above?'
order.circular: 'waiting on tauto; WIP @thorimur'
order.compactly_generated: 'needs TFAE tactic'
order.default:
  message: do not port default files
  should_port: false
order.hom.bounded: Blocked by type class issue. Impossible to satisfy the linter
set_theory.game.pgame: 'Contains a local tactic `pgame_wf_tac`'
```