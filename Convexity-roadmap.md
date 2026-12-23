# Generalising convexity


Main contributors: Yaël Dillies, Olivia Röhrig, Martin Winter

Assigned reviewers: Yaël Dillies, Ari Iustus, Michael Rothgang, Justus Springer

***


There are two directions in which mathlib's convexity is currently being generalised. Together, we refer to them as "the convexity refactor".

The general shape of the refactor is to translate the old material in the `Analysis.Convex` folder to the new setting found in the `Geometry.Convex` folder. Material that genuinely needs a norm or an inner product (e.g. Krein–Milman, the separation theorems) stays in `Analysis.Convex`, but should eventually be stated in terms of the new notions.

The main innovation is the `Convexity.ConvexSpace R X` typeclass, which holds the data of finitary convex `R`-combinations of elements of `X`, along with compatibility conditions. Category-theoretically, `ConvexSpace R X` is exactly the data of an (Eilenberg–Moore) algebra `X` over the finitely supported distribution monad `StdSimplex R`.

Below we explain the two directions of generalisation, as well as a few convexity notions that deserve attention. We then list the material we would like to add.

## More general scalars

The current approach to convexity derives finitary properties from the binary ones, which only works over fields (or division semirings). Indeed, a ternary convex combination $ax + by + cz$ can be written in terms of binary convex combinations, say $ax + (b + c)\left(\frac b{b + c} y + \frac c{b + c} z\right)$, only if one can divide by the weight $b + c$.

By axiomatising the finitary operations, the typeclass `ConvexSpace` solves this issue.

An application of convexity to non-field scalars can be found in the sphere-eversion project. See [`ReallyConvex`](https://github.com/leanprover-community/sphere-eversion/blob/33ab3d626854a0f0f04ed5772e3102d652e96475/SphereEversion/ToMathlib/Analysis/Convex/Basic.lean#L71).

## More general spaces

The current approach to convexity also limits the spaces in which we can talk about convexity. Indeed, convexity is currently only defined in modules, leaving out affine spaces and convex subsets of such.

Again, the `ConvexSpace` structure solves this issue since it only requires *convex* combinations (not affine nor linear ones) to be defined. Note that *binary* convex combinations would already have solved this issue over fields, so solving this issue is orthogonal to solving the one of scalars.

## Interaction with modules and affine spaces

One cannot have instances constructing the data of `ConvexSpace R M` from `Module R M` or `ConvexSpace R P` from `AddTorsor V P`. If either of these instances existed, then one would have diamonds going from `Module R M` + `Module R N` to `ConvexSpace R (M × N)` or from `AddTorsor V P` + `AddTorsor W Q` to `ConvexSpace R (P × Q)`. If *both* existed, then we would get one more diamond going from `Ring R` + `Module R M` to `ConvexSpace R M`.

Instead, we provide the compatibility typeclasses `IsModuleConvexSpace R M` and `IsAffineConvexSpace R V P` to be assumed in general statements, as well as constructors `ConvexSpace.ofModule` and `ConvexSpace.ofAddTorsor` to be used within proofs or on concrete types.

As a consequence, a statement about convexity in a general real vector space `E` will need assumptions `[ConvexSpace ℝ E] [IsModuleConvexSpace ℝ E]` on top of `[Module ℝ E]`.

## Convex functions

Convex functions are currently defined as those functions satisfying the binary Jensen inequality $f(ax + by) \le af(x) + bf(y)$. As pointed out above, this does not generalise well to non-fields.

Instead, we want to redefine convex functions as those $f : X \to Y$ whose epigraph $\{(x, y) \mid f(x) \le y\}$ is convex in $X \times Y$. This makes sense for all convex spaces $X$ and $Y$ where $Y$ has an order. This definition can be found in [ooovi/Polyhedral](https://github.com/ooovi/Polyhedral/).

Concave functions are similarly defined using the hypograph. Strict convexity has no direct epigraph formulation, but can be defined by asking that every convex combination with positive weights of points of the epigraph whose projections to $X$ are not all equal lands in the strict epigraph $\{(x, y) \mid f(x) < y\}$.

To prove anything non-trivial about convex functions, we need convex combinations in $Y$ to respect the order. This can be easily described in terms of the stochastic order on $R$-distributions on $Y$: we say $Y$ is an *ordered convex space* when its convex combination operation is monotone as a map from the space of $R$-distributions on $Y$ under the stochastic order to $Y$. In a vector space with an order, this is equivalent to the more down-to-earth condition that $ax + by \le ax' + by'$ if $x \le x'$, $y \le y'$ and $a, b \ge 0$, $a + b = 1$. The definition of an ordered convex space is in [#43211](https://github.com/leanprover-community/mathlib4/pull/43211).

## Cancellative convex spaces

Not all convex spaces in the new sense can be embedded in a module. The ones that can are called *cancellative*. Their definition is [#43261](https://github.com/leanprover-community/mathlib4/pull/43261) and the fact that they embed in a module is [#43311](https://github.com/leanprover-community/mathlib4/pull/43311).

## Extreme and exposed points

The definitions of extreme and exposed points can be generalised to `ConvexSpace`, using affine maps `X → R` in place of continuous linear functionals for exposed points.

However, it surfaced that the current definition of extreme points has poor properties when the set isn't convex. For example, the current definition only forbids a point from lying in an open segment between two points of the set, while the natural definition in a convex space forbids it from being any non-trivial convex combination of points of the set. These two definitions disagree on non-convex sets: the centroid of a triangle is extreme in the set made of the triangle's vertices and its centroid in the first sense but not in the second. They agree on convex sets over division semirings.

Although non-convex sets aren't the case of interest, this interacts with other design decisions, e.g. whether to have a type of bundled convex sets. Check [ooovi/Polyhedral](https://github.com/ooovi/Polyhedral/) for ongoing discussions.

# New material

Here is a list of the convexity material that we would like to implement in or upstream to mathlib.

## Extended convex functions

Once convex functions have been refactored as explained above, it will be possible to talk about the convexity of functions taking values in `WithTop X`. These correspond exactly to functions defined on a convex subset and convex there in the sense of `X`.

To do so, one merely needs to register `ConvexSpace R X → ConvexSpace R (WithTop X)` and `IsOrderedConvexSpace R X → IsOrderedConvexSpace R (WithTop X)` instances. The first is [#43209](https://github.com/leanprover-community/mathlib4/pull/43209) and the second is in [ooovi/Polyhedral](https://github.com/ooovi/Polyhedral/).

We remark that a convex function valued in `WithTop (WithBot X)` will not necessarily be convex in `WithBot (WithTop X)`. `WithTop (WithBot X)` is the correct space to talk about convex functions (matching the convention $\infty - \infty = \infty$ of convex analysis), and `WithBot (WithTop X)` the correct space for concave ones.

## Fenchel dual of a function

The Fenchel dual $f^*(\varphi) = \sup_x \varphi(x) - f(x)$ of a function $f : X \to Y$, where $\varphi$ ranges over affine maps $X \to Y$, is always an extended convex function, valued in `WithTop (WithBot Y)`. It is currently implemented in [ooovi/Polyhedral](https://github.com/ooovi/Polyhedral/).

# Relationship to other areas

Although the following areas do not yet have roadmaps, we record their relationship to the current roadmap here.

## Polytope theory

Polytope theory is currently being developed over at [ooovi/Polyhedral](https://github.com/ooovi/Polyhedral/). See the basics in `Geometry.Convex.Cone` and `Geometry.Convex.Polytope`.

## Toric varieties

Convexity will be used through polytope theory to develop toric varieties, which are currently being developed over at [YaelDillies/toric](https://github.com/YaelDillies/toric/).

## Algebraic topology

Every convex space has a singular simplicial set, constructed in `Geometry.Convex.ConvexSpace.ToSSet`. This is a first application of `ConvexSpace` beyond classical convexity.

## Probability

`StdSimplex R X` is the space of finitely supported `R`-distributions on `X`, so convex spaces are the natural setting for finitary probability. It is not yet clear whether any interaction is necessary.
