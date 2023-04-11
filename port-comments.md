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
algebra.big_operators.default:
  message: do not port default files
  should_port: false
algebra.category.Group.default:
  message: do not port default files
  should_port: false
algebra.category.Mon.default:
  message: do not port default files
  should_port: false
algebra.category.Ring.default:
  message: do not port default files
  should_port: false
algebra.char_p.default:
  message: do not port default files
  should_port: false
algebra.continued_fractions.computation.default:
  message: do not port default files
  should_port: false
algebra.continued_fractions.default:
  message: do not port default files
  should_port: false
algebra.default:
  message: do not port default files
  should_port: false
algebra.group.default:
  message: do not port default files
  should_port: false
algebra.group.default:
  message: do not port default files
  should_port: false
algebra.group_power.default:
  message: do not port default files
  should_port: false
algebra.group_power.default:
  message: do not port default files
  should_port: false
algebra.group_with_zero.default:
  message: do not port default files
  should_port: false
algebra.group_with_zero.default:
  message: do not port default files
  should_port: false
algebra.module.default:
  message: do not port default files
  should_port: false
algebra.module.default:
  message: do not port default files
  should_port: false
algebra.module.localized_module: 'please wait for mathlib3#17973'
algebra.module.torsion: 'please wait for mathlib3#14734'
algebra.monoid_algebra.division: >
  note this file's dependent count computation is a severe overestimate, as the dependents are already ported. Please wait for mathlib3#18633 to be through mathport, and for mathlib4#3059.
algebra.order.nonneg.ring: Blocked by difficult to diagnose timeout
algebra.order.to_interval_mod: "Would be nice to finish mathlib3#17743 first. Once that lands, existing work can be found in mathlib4#2148."
algebra.quaternion: 'please wait for mathlib3#18349'
algebra.ring.default:
  message: do not port default files
  should_port: false
algebra.ring.default:
  message: do not port default files
  should_port: false
category_theory.adjunction.default:
  message: do not port default files
  should_port: false
category_theory.concrete_category.default:
  message: do not port default files
  should_port: false
category_theory.elementwise: blocked by missing elementwise tactic
category_theory.functor.default:
  message: do not port default files
  should_port: false
category_theory.limits.constructions.over.default:
  message: do not port default files
  should_port: false
category_theory.limits.shapes.default:
  message: do not port default files
  should_port: false
category_theory.monad.default:
  message: do not port default files
  should_port: false
category_theory.products.default:
  message: do not port default files
  should_port: false
category_theory.subobject.default:
  message: do not port default files
  should_port: false
category_theory.sums.default:
  message: do not port default files
  should_port: false
control.monad.writer: 'needs control_laws_tac?'
control.random: 'ad hoc port exists'
control.simp_set: 'ad hoc port exists'
control.traversable.default:
  message: do not port default files
  should_port: false
control.traversable.default:
  message: do not port default files
  should_port: false
control.writer: 'ad hoc port exists'
data.array.basic: 'ad hoc port exists, not needed'
data.array.defs: 'ad hoc port exists, not needed'
data.array.lemmas:
  message: 'not needed'
  should_port: false
data.binary_heap: 'ad hoc port exists'
data.buffer.basic: 'not needed'
data.byte_array: 'ad hoc port exists'
data.equiv.functor: 'ad hoc port exists'
data.fin.basic: 'mathlib4#1084 ; waiting for backport of algebraic instances on `fin n` to mathlib3 (https://github.com/leanprover-community/mathlib/pull/18107)'
data.finite.default:
  message: do not port default files
  should_port: false
data.finite.default:
  message: do not port default files
  should_port: false
data.finset.basic: 'mathlib4#1555 ; ad hoc port exists'
data.finset.default:
  message: do not port default files
  should_port: false
data.finsupp.basic: 'Please wait for mathlib3#17012'
data.finsupp.default:
  message: do not port default files
  should_port: false
data.fintype.array:
  message: 'not needed'
  should_port: false
data.fin.tuple.default:
  message: do not port default files
  should_port: false
data.fin.tuple.default:
  message: do not port default files
  should_port: false
data.fintype.basic: 'ad hoc port exists'
data.fintype.quotient: 'please wait for [this Zulip thread](https://leanprover.zulipchat.com/#narrow/stream/217875-Is-there-code-for-X.3F/topic/quotient.2Elift_on_family/near/286096782) to resolve'
data.hashmap: 'not needed, ad hoc port exists'
data.kvmap: 'ad hoc port exists'
data.list.card: 'ad hoc port exists'
data.list.default:
  message: do not port default files
  should_port: false
data.list.of_fn: Would be nice to finish mathlib3#18192 first
data.list.pairwise: 'ad hoc port exists'
data.list.perm: mathlib4#1478 ; WIP @JamesGallicchio
data.list.range: 'mathlib4#1463 ; ad hoc port exists'
data.matrix.basic: 'Likely to be annoying without leanprover/lean4#2042. It would be best to wait for mathlib3#18696.'
data.matrix.notation: 'Needs the ToLevel construction in mathlib4#3215'
data.matrix.rank: 'Please wait for mathlib3#18784 and mathlib3#18778'
data.mllist: 'probably not needed'
data.multiset.basic: 'mathlib4#1491 ; ad hoc port exists'
data.multiset.default:
  message: do not port default files
  should_port: false
data.multiset.functor: mathlib4#1790 ; WIP; `control_laws_tac` would be useful for this
data.multiset.nodup: 'ad hoc port exists'
data.mv_polynomial.default:
  message: do not port default files
  should_port: false
data.nat.choose.central: depends on the decide! tactic
data.nat.choose.default:
  message: do not port default files
  should_port: false
data.nat.prime_norm_num: 'meta code, do not port directly, instead rewrite the tactic'
data.nat.sqrt_norm_num: 'meta code, do not port directly, instead rewrite the tactic'
data.pfunctor.univariate.default:
  message: do not port default files
  should_port: false
data.polynomial.cancel_leads: 'Relies on `compute_degree_le` tactic which is not yet implemented'
data.polynomial.default:
  message: do not port default files
  should_port: false
data.polynomial.degree.default:
  message: do not port default files
  should_port: false
data.qpf.multivariate.default:
  message: do not port default files
  should_port: false
data.rat.default:
  message: do not port default files
  should_port: false
data.rat.default:
  message: do not port default files
  should_port: false
data.rbmap.basic: WIP @digama0
data.rbmap.default:
  message: WIP @digama0 do not port default files
  should_port: false 
data.rbtree.basic: WIP @digama0
data.rbtree.default:
  message: WIP @digama0 do not port default files
  should_port: false
data.rbtree.default_lt: WIP @digama0
data.rbtree.find: WIP @digama0
data.rbtree.init: WIP @digama0
data.rbtree.insert: WIP @digama0
data.rbtree.main: WIP @digama0
data.rbtree.min_max: WIP @digama0
data.real.ereal: please wait for mathlib#18481
data.seq.seq: merge mathlib#18284 first
data.set.default:
  message: do not port default files
  should_port: false
data.set.pairwise.basic: depends on forward-port of mathlib3#17880
data.set.intervals.default:
  message: do not port default files
  should_port: false
data.set.intervals.default:
  message: do not port default files
  should_port: false
data.set.pointwise.smul: Only minor fixes to to_additive required
data.sigma.default:
  message: do not port default files
  should_port: false
data.sigma.default:
  message: do not port default files
  should_port: false
data.string.basic: mathlib4#1054
data.string.defs: 'ad hoc port exists'
data.string.Lemmas: 'ad hoc port exists'
data.uint: 'ad hoc port exists'
data.union_find: 'ad hoc port exists'
field_theory.minpoly.default:
  message: do not port default files
  should_port: false
geometry.euclidean.default:
  message: do not port default files
  should_port: false
group_theory.group_action.default:
  message: do not port default files
  should_port: false
group_theory.group_action.default:
  message: do not port default files
  should_port: false
group_theory.submonoid.default:
  message: do not port default files
  should_port: false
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
linear_algebra.clifford_algebra.default:
  message: do not port default files
  should_port: false
linear_algebra.default:
  message: do not port default files
  should_port: false
linear_algebra.alternating: >
  Consider backporting a fun_like instance first (mathlib3#18766)
linear_algebra.dimension: >
  Please wait for the refactor in [this Zulip thread](https://leanprover.zulipchat.com/#narrow/stream/113488-general/topic/naming.3A.20finrank.20and.20rank.20lemmas/near/346790440) to conclude.
linear_algebra.matrix.default:
  message: do not port default files
  should_port: false
linear_algebra.matrix.adjugate: >
  Please wait for mathlib3#18738
logic.equiv.array:
  message: 'not needed'
  should_port: false
number_theory.padics.default:
  message: do not port default files
  should_port: false
order.category.Preorder: 'Wait for the rename in mathlib3#18657'
order.circular: 'waiting on tauto; WIP @thorimur'
order.compactly_generated: 'needs TFAE tactic'
order.default:
  message: do not port default files
  should_port: false
order.default:
  message: do not port default files
  should_port: false
order.filter.default:
  message: do not port default files
  should_port: false
order.hom.bounded: Blocked by type class issue. Impossible to satisfy the linter
ring_theory.adjoin.default:
  message: do not port default files
  should_port: false
ring_theory.polynomial.default:
  message: do not port default files
  should_port: false
set_theory.game.pgame: 'Contains a local tactic `pgame_wf_tac`'
tactic.default:
  message: do not port default files
  should_port: false
tactic.linarith.default:
  message: do not port default files
  should_port: false
tactic.lint.default:
  message: do not port default files
  should_port: false
tactic.monotonicity.default:
  message: do not port default files
  should_port: false
tactic.nth_rewrite.default:
  message: do not port default files
  should_port: false
tactic.omega.default:
  message: do not port default files
  should_port: false
tactic.rewrite_search.default:
  message: do not port default files
  should_port: false
topology.algebra.infinite_sum: 'Please wait for mathlib3#18405'
topology.algebra.module.multilinear: 'Please wait for mathlib3#18766'
topology.category.Top.default:
  message: do not port default files
  should_port: false
topology.tactic:
  message: Contains the `continuity` tactic, which is now in `Tactic.Continuity`
  should_port: false
```