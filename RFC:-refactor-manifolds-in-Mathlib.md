# Proposal status

This is a draft proposal. I haven't tried implementing any of this yet,
so proposed structures below may miss axioms.

## AI usage disclosure

I wrote the first draft, then asked Claude to proofread it and find weak spots.
The final version incorporates minor fixes by Claude.

# Issues with the current design

- Defeq issues with `ModelProd` and `ModelPi`.
- Extra space `H` in the middle leads to `chartAt`/`extChartAt`,
  and we have to duplicate API.
- We have to carry the relevant model with corners around everywhere.
- It isn't clear how orbifolds fit the picture.

# New class: `ChartedNhdsSpace`

I suggest that we add this class, and it's going to be the only data in the whole construction.
There is no `H` and no `extChartAt` in this design: charts go directly from `M` to `E`.

```lean
class ChartedNhdsSpace (E : outParam Type*) (M : Type*) [TopologicalSpace E] [TopologicalSpace M] where
  chartAt : M → M → E
  invChartAt : M → E → M
  invChartAt_comp_chartAt_eventuallyEq (x : M) : invChartAt x ∘ chartAt x =ᶠ[𝓝 x] id
  eventually_continuousAt_invChartAt (x : M) :
    ∀ᶠ y in 𝓝 (chartAt x x), ContinuousAt (invChartAt x) y
```

Open question: `E` should be either an `outParam` or a `semiOutParam`.
- With `outParam`, `chartAt x` and `MDifferentiableWithinAt 𝕜 f s x` don't need `E`
  to be specified, and `TangentSpace x := E` makes sense without extra arguments.
  The price is that each `M` has a unique model vector space.
- `semiOutParam` keeps the same behaviour for instance search,
  but restricts which instances we can write.
  Need to check which instances (self, product, pi, open subset, sphere, ...) are compatible with it.

We might want to add more `Prop`-valued fields to this class, but no data.
I'm not sure what should go there, and what should go to `Prop`-valued mixins.
E.g., if we want to deal with orbifolds, then we shouldn't require `chartAt x`
to be continuous in a neighborhood of `x`, because it's going to be continuous
only if we compose is with the quotient map at this point.

Continuity of `invChartAt x` in a neighborhood of `chartAt x x` in `E` (not just in the model)
relies on the existence of a continuous retraction of `E` onto the model,
as in the current setup (`I.symm` is continuous on `E`).
Concrete instances define `invChartAt` as the inverse of the chart composed with such a retraction.

Instances:
- `ChartedNhdsSpace E E` with `chartAt _ := id`, `invChartAt _ := id`;
- products and pi types, with `chartAt x y := (chartAt x.1 y.1, chartAt x.2 y.2)`, etc;
- open subsets.

On `E × F`, the self instance and the product of self instances agree up to structure eta
(`(y.1, y.2)` vs `y`), similarly for pi types.
This should be checked to be a defeq at `instances` transparency.

# Models

A model is a structure based on a set with some properties.
It replaces `ModelWithCorners`, but it has no data other than the carrier set.

```lean
structure ManifoldModel (𝕜 : Type*) [NontriviallyNormedField 𝕜]
    (E : Type*) [NormedAddCommGroup E] [NormedSpace 𝕜 E] where
  carrier : Set E
  uniqueDiffOn : UniqueDiffOn 𝕜 carrier
  subset_closure_interior : carrier ⊆ closure (interior carrier)
  exists_retraction : ∃ r : E → E, Continuous r ∧ MapsTo r univ carrier ∧ EqOn r id carrier
```

- `SetLike` instance, so that we can write `x ∈ model`.
- `𝓘(𝕜, E)` is the model with `carrier = univ`.
- `model.prod model'` has `carrier = model ×ˢ model'`; similarly for pi types.
- Half-spaces, quadrants, etc.
- Since `exists_retraction` is a `Prop`, generic constructions (products, open subsets) don't
  need to build a retraction, they use `invChartAt` of the factors.
  Constructions for a specific model use a specific retraction.
- `uniqueDiffOn` ensures that `mfderiv` is well defined.

# `Prop`-valued mixin classes

## Manifold data

```lean
structure ManifoldData {𝕜 E : Type*} [NontriviallyNormedField 𝕜]
    [NormedAddCommGroup E] [NormedSpace 𝕜 E] (model : ManifoldModel 𝕜 E) (n : WithTop ℕ∞)
    (M : Type*) [TopologicalSpace M] [ChartedNhdsSpace E M] where
  source : M → Set M
  mem_source (x : M) : x ∈ source x
  isOpen_source (x : M) : IsOpen (source x)
  mapsTo_chartAt (x : M) : MapsTo (chartAt x) (source x) model
  leftInvOn (x : M) : LeftInvOn (invChartAt x) (chartAt x) (source x)
  isOpen_image_source (x : M) : IsOpen ((model : Set E) ↓∩ (chartAt x '' source x))
  continuousOn_chartAt (x : M) : ContinuousOn (chartAt x) (source x)
  continuousOn_invChartAt (x : M) : ContinuousOn (invChartAt x) (chartAt x '' source x)
  contDiffOn_transition (x y : M) :
    ContDiffOn 𝕜 n (chartAt x ∘ invChartAt y) (chartAt y '' (source x ∩ source y))

class IsManifold {𝕜 E : Type*} [NontriviallyNormedField 𝕜]
    [NormedAddCommGroup E] [NormedSpace 𝕜 E] (model : ManifoldModel 𝕜 E) (n : WithTop ℕ∞)
    (M : Type*) [TopologicalSpace M] [ChartedNhdsSpace E M] : Prop where
  nonempty_manifoldData : Nonempty (ManifoldData model n M)
```

The signature `IsManifold model n M` mirrors the current `IsManifold I n M`,
to minimize changes in the API.
We can refactor `HasGroupoid` in a similar way.

Notes:
- `leftInvOn` implies `RightInvOn (invChartAt x) (chartAt x) (chartAt x '' source x)`,
  so together with continuity and `isOpen_image_source`,
  `chartAt x` is a homeomorphism between `source x` and an open subset of `model`.
- `leftInvOn` also implies that `invChartAt y` maps `chartAt y '' (source x ∩ source y)`
  to `source x ∩ source y`,
  so `contDiffOn_transition` is a statement about genuine transition maps.
- With `mem_source` and `isOpen_source`, `leftInvOn` implies
  `invChartAt_comp_chartAt_eventuallyEq`.
- We need the same "downgrade" instances as now (`ω → ∞ → n`, `2`, `1`, `0`).
- We might want to split:
  - `source` with continuity etc;
  - relation to `model`;
  - `ContDiffOn`
  into 3 separate classes. I'm not yet sure if this will be useful.
- For orbifolds, these `Prop`-valued classes will need to change, see below.

## Products

Since `𝓘(𝕜, E).prod 𝓘(𝕜, E')` is not defeq to `𝓘(𝕜, E × E')`
(`univ ×ˢ univ` is not defeq to `univ`), we have two product instances:

```lean
instance [IsManifold 𝓘(𝕜, E) n M] [IsManifold 𝓘(𝕜, E') n M'] :
    IsManifold 𝓘(𝕜, E × E') n (M × M') := ...

instance [IsManifold I n M] [IsManifold I' n M'] :
    IsManifold (I.prod I') n (M × M') := ...
```

These instances are `Prop`-valued, so they don't create diamonds.
Similarly for pi types.
Note that `ManifoldData` is not a class, so we don't care about defeq too much.

We can prove lemmas about `∀ᶠ y in 𝓝 x, ...` or `∀ᶠ y in 𝓝[model] (chartAt x x), ...`
that assume `IsManifold` and don't rely on specific `ManifoldData`,
or `obtain` data at the start of a proof if it really needs data.

# Local properties without a model

If we want to define a local property of `f : M₁ → M₂`, then we don't need the models.
We just use something like

```lean
def MDifferentiableWithinAt (𝕜 : Type*) {E₁ E₂ M₁ M₂ : Type*} ... [ChartedNhdsSpace E₁ M₁]
    [ChartedNhdsSpace E₂ M₂] (f : M₁ → M₂) (s : Set M₁) (x : M₁) : Prop :=
  ContinuousWithinAt f s x ∧
    ∃ t ∈ 𝓝[s] x, DifferentiableWithinAt 𝕜 (chartAt (f x) ∘ f ∘ invChartAt x)
      (chartAt x '' t) (chartAt x x)
```

Notes:
- `ContinuousWithinAt f s x` is needed, because `chartAt (f x)` is a total function.
  Without it, a discontinuous `f` that jumps to a region where `chartAt (f x)` takes
  "junk" (e.g., constant) values would be differentiable.
- The existential quantifier over `t` cuts away points that are outside of the chart domain
  but whose junk images under `chartAt x` accumulate at `chartAt x x`.
  Under `[IsManifold model₁ n M₁]`, the existential is equivalent to the same statement
  with `t = s ∩ source x` for any `ManifoldData`.
- We can use `(invChartAt x ⁻¹' s) ∩ range (chartAt x)`,
  if we require `MapsTo (chartAt x) univ model` in `ManifoldData`,
  not just `MapsTo (chartAt x) (source x) model`.
- The definition itself doesn't need `IsManifold`,
  but independence of the choice of charts (hence most of the API) does.
  However, in many cases it doesn't matter which `ManifoldModel` is used for the proof.

# Fiber bundles and tangent bundles

TODO: I need to think about this more.

Constructing the topology on the tangent bundle is a problem,
because the topology is data and the chart domains are hidden behind an existential.
Possible approaches:
- do something similar for fiber/vector bundles: total functions
  `trivAt : B → TotalSpace F V → B × F` and `invTrivAt : B → B × F → TotalSpace F V`
  as the only data, with `Prop`-valued mixins (continuity, linearity on fibers, ...) on top;
- for the tangent bundle, the trivialization at `x` can be written using only data from
  `ChartedNhdsSpace`: `v ↦ (v.proj, fderiv 𝕜 (chartAt x ∘ invChartAt v.proj) (chartAt v.proj v.proj) v.2)`;
  then we can try to define the topology on the total space using `chartAt`/`invChartAt` only
  (e.g., via neighborhoods), and prove its properties using `IsManifold`;
- define the topology using `Classical.choose` of `nonempty_manifoldData`,
  then prove that it doesn't depend on the choice.
  This adds non-canonical data, which isn't good.

For now, I think that a refactor to fiber/vector bundles is the right approach here.

# Orbifolds

The `Prop`-valued classes/definitions will have to change for orbifolds,
but I claim that the data (`chartAt`, `invChartAt`) won't need to change.
We might want to add a group and its action at each point as data, not sure yet.

For orbifolds, `chartAt x` is the composition of the chart from `M`
to the quotient space `E ⧸ Γ x` with `Quotient.out`,
so it isn't continuous near `x`.

It would be nice to have manifolds as a special case of orbifolds
(with `Γ x` set to be the trivial action of `Unit`),
but this is out of the scope of the initial refactor.

# Remaining issues

These are the issues that the current draft doesn't address yet.

- **Overlap between `ChartedNhdsSpace` and `ManifoldData`.**
  `invChartAt_comp_chartAt_eventuallyEq` follows from `ManifoldData`,
  and `eventually_continuousAt_invChartAt` is close to `continuousOn_invChartAt`
  plus the retraction. We should decide which axioms go where.
  One possibility is to drop all `Prop`-valued assumptions from `ChartedNhdsSpace`
  and move them to mixins.
- **The model must match syntactically.**
  Lemmas stated for `𝓘(𝕜, E × E')` won't apply to `𝓘(𝕜, E).prod 𝓘(𝕜, E')`,
  but we can have an instance going in one of the directions.
  In most cases, you don't need the model to *state* a theorem,
  especially if we split `ManifoldData` and `IsManifold` into smaller chunks.
- **No maximal atlas.** Several results use charts other than `chartAt x`:
  "smooth iff smooth in any pair of compatible charts",
  constructing a manifold from a `ChartedSpaceCore`-like structure,
  quotients (e.g., of Lie groups), changing `chartAt` to a more convenient compatible chart.
  We need a predicate saying that a given partial homeomorphism `M → E`
  is compatible with the manifold structure, plus API for it.
- **Declarations that need chart domains.** Bump functions, partitions of unity,
  finite atlases on compact manifolds, and Whitney embedding use explicit chart domains.
  Proofs can `obtain` data at the start of the proof,
  but definitions may need refactors and/or `(d : ManifoldData ...)` arguments.
- **Migration cost.** `Geometry/Manifold` and everything downstream (Lie groups, bundles,
  spheres, complex manifolds, ...) is a big migration.
  Before going further, we should prototype: the self instance, products (both instances),
  an open subset, the sphere, `MDifferentiableWithinAt.comp`, and the tangent bundle topology.