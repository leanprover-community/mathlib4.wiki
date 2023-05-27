```
# This file is for free-form comments related to porting mathlib3 files to mathlib4.
# For each file, there is a helpful explanation such as 'WIP @digama0' or 'Blocked by ring tactic'.
# There is no need to mention the mathlib4 porting PR, as this is tracked in the other data file.
```

```
algebra.big_operators.default:
  message: do not port default files
  should_port: false
algebra.big_operators.norm_num: >
  @Vierkantor: work in progress on `norm_num-bigop` branch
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
algebra.ring.default:
  message: do not port default files
  should_port: false
algebra.ring.default:
  message: do not port default files
  should_port: false
algebra.order.to_interval_mod: >
  mathlib4#3388 can be used to help (re-)port the file.
category_theory.adjunction.default:
  message: do not port default files
  should_port: false
category_theory.concrete_category.default:
  message: do not port default files
  should_port: false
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
data.finite.default:
  message: do not port default files
  should_port: false
data.finite.default:
  message: do not port default files
  should_port: false
data.finset.default:
  message: do not port default files
  should_port: false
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
data.fintype.quotient: 'please wait for [this Zulip thread](https://leanprover.zulipchat.com/#narrow/stream/217875-Is-there-code-for-X.3F/topic/quotient.2Elift_on_family/near/286096782) to resolve'
data.hashmap: 'not needed, ad hoc port exists'
data.kvmap: 'ad hoc port exists'
data.list.card: 'ad hoc port exists'
data.list.default:
  message: do not port default files
  should_port: false
data.matrix.notation: 'Needs the ToLevel construction in mathlib4#3215'
data.mllist: 'probably not needed'
data.multiset.default:
  message: do not port default files
  should_port: false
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
data.set.default:
  message: do not port default files
  should_port: false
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
data.string.defs: 'ad hoc port exists, WIP @chabulhwi'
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
linear_algebra.matrix.default:
  message: do not port default files
  should_port: false
linear_algebra.matrix.schur_complement: >
  Please wait for mathlib3#18843
logic.equiv.array:
  message: 'not needed'
  should_port: false
number_theory.padics.default:
  message: do not port default files
  should_port: false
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
ring_theory.derivation: >
  Please wait for the pre-requisites of #18936 (but not that PR itself)
ring_theory.polynomial.default:
  message: do not port default files
  should_port: false
ring_theory.polynomial.hermite.basic: 'Do not port without pinging @lukemantle who is actively developing this new file'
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
topology.category.Top.default:
  message: do not port default files
  should_port: false
topology.tactic:
  message: Contains the `continuity` tactic, which is now in `Tactic.Continuity`
  should_port: false
analysis.convex.cone.proper: 'Please wait for mathlib3#18913 and mathlib3#19008'
analysis.calculus.fderiv.basic: 'Please do not port without pinging @urkud'
topology.vector_bundle.basic: >
  21 May @hrmacbeth is thinking about a definition that may need to be changed, please wait 1 week
analysis.normed_space.triv_sq_zero_ext: >
  Please wait for mathlib3#19049
analysis.special_functions.exponential: >
  Please wait for mathlib3#19062
measure_theory.function.l1_space: >
  Please wait for mathlib3#19073, which depends on mathlib3#19080 and mathlib3#19081
measure_theory.function.lp_space: >
  Please wait for mathlib3#19083, and [this Zulip thread](https://leanprover.zulipchat.com/#narrow/stream/113488-general/topic/Splitting.20file.23measure_theory.2Ffunction.2Flp_space/near/361359360)
analysis.normed_space.lp_space: >
  Please wait for mathlib3#19085
analysis.schwartz_space: >
  Please wait for mathlib3#18649 and mathlib3#18755
measure_theory.function.simple_func_dense_lp:
  Please wait for mathlib3#19111
```