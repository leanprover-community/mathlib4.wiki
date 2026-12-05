# Singular homology

Singular homology and its properties (towards the Brouwer fixed point
theorem) was first formalized in Lean 3 by Brendan Seamas Murphy in 2022
https://leanprover.zulipchat.com/#narrow/channel/116395-maths/topic/Completed.20proof.20of.20the.20Brouwer.20Fixed.20Point.20Theorem/near/297494528

This roadmap describes an ongoing effort towards the addition in mathlib of
proofs of essential properties of singular homology. For the application
to the Brouwer fixed point theorem, the main result is the computation
of the homology of spheres.

## Degree of generality

The definition of singular homology was added by Andrew Yang #21559
following a suggestion of definition by Adam Topaz. When reviewing this,
it appeared to Joël Riou that the right generality for the definition
of singular homology was the following.

Let `C` be a preadditive category with coproducts (e.g. the category of
abelian groups, or the category of modules over a ring `A`).
Let `R` be an object of `C` (e.g. an abelian group, or an `A`-module),
the singular chain complex of a topological space `X` with coefficients in `R`
is `((singularChainComplexFunctor C).obj R).obj X : ChainComplex C ℕ` (a more
convenient abbreviation `TopCat.singularChainComplex` shall be added soon),
and in degree `n : ℕ` (i.e. the `n`-chains), it is given by the categorical
coproduct of copies of `R` indexed by the singular `n`-simplices of `X`,
i.e. the continuous maps from the topological standard `n`-simplex to `X`.
(For example, when `R` is the abelian group `ℤ`, this identifies to a
finsupp `"n-simplices to X" →₀ ℤ`.)
(The definition of the singular chain
complex is actually a particular case of the chain complex of a
simplicial set. When it is applicable (e.g. relative homology #41285),
general definitions should be made first for simplicial sets.)

Note: when `C` has products, we may apply this construction to an object
in the opposite category `Cᵒᵖ`, and this would give a candidate definition
of the complex which computes singular **co**homology.

If this is possible, most of the definitions or proofs involving singular
homology should be stated first in terms of these singular chain complexes
(morphisms, homotopies, homotopy equivalences), and only at the very end,
consequences in terms of the actual homology of these complexes
should be derived (this is the only place where we actually need that
`C` is an abelian category).

## Tasks

### Definition of singular homology (completed by Andrew Yang, #21559)

### Homotopy invariance (completed by Fabian Odermatt and Joël Riou, #37091, #32881, #33683)

If `f` and `g` are homotopic maps `X → Y`, they induce homotopic morphisms
between singular chain complexes. This was obtained by obtaining a similar
result for homotopic morphisms of simplicial sets. It follows that an homotopy equivalence
of topological spaces induces an homotopy equivalence on the singular chain complexes
(and thus isomorphisms in singular homology). (A long term goal will be to show
that this also hold for weak homotopy equivalences (maps which induces bijections on
homotopy groups). Joël's plan will be to show the similar result for simplicial sets
and to use Quillen's model category structure that he was formalized.)

### Small simplices lemma, excision's theorem (in the process of being upstreamed from https://github.com/joelriou/excision by Joël Riou, #43524, #43528, ...)

If `X` is a topological space, and `U i` is a family of subsets of `X` such that
the interiors of the `U i` cover `X`, then we introduce a subcomplex of
the singular chain complex of `X` which consists of simplices that are contained
in some of the `U i`, and we show that the inclusion in the singular chain complex
of `X` is a homotopy equivalence. The standard phrasing of the excision theorem
follows (and it is also stated as a homotopy equivalence). The Mayer-Vietoris exact
sequence should also follow very easily: the best phrasing before passing to homology
could be using a distinguished triangle in the homotopy category of complexes.

### Reduced singular chain complex

If `X` is a (nonempty) topological space (or an augmented simplicial set),
one may consider the chain complex $C_\star(X)$ of `X`, and introduce the reduced
complex $\tilde C_*(X)$ obtained by replacing $C_0(X)$ by the kernel of
the augmentation map $C_0(X) → C_0(PUnit)$. This chain complex is homotopically
equivalent to the relative singular chain complex of the pointed space `(X, x)`
for any `x : X`, but in order to handle the homology of spheres cleanly,
it may be easier to work with a definition that is independent of the base-point.

### Homology of spheres

The best phrasing is probably to define an homotopy equivalence between the
reduced chain complex $\tilde C_\star(S^n)$ with the single chain complex
where `R` lies in degree `n`.
If `U` is the complement of the north pole in `S^{n+1}` and `V` the complement
of the south pole, the intersection `U ∩ V` is homotopy equivalent to `S^n`,
and the reduced version of the Mayer-Vietoris sequence (as a distinguished
triangle) gives an homotopy equivalence between $\tilde C_\star(S^{n+1})$ and
the shift of $\tilde C_\star(S^n)$. The "symmetry" properties of the Mayer-Vietoris
sequence/triangle should allow to show that the reflection which swaps the poles 
acts as `(-1) • ·`, which should be the key in understanding the action
of the orthogonal group on the chain complex (up to homotopy, or in homology).
[Sign shenanigans are certainly involved in the definition of the generator
of the homology of `S^n` in degree `n`. It is probably ok, as a first implementation,
not to care too much about the precise convention we want to set, but in the
future, it would be great to check at least that for `n = 1`, the generator
we get is homologous to the obvious path with winding number `1`.]
(It may be difficult to prove all of this at the homotopical level: it may
be easier to state and prove the results for the homology only.)

### Brouwer fixed point theorem

If a continuous map from the ball to itself has no fixed point, one constructs a
continuous retraction from the ball to the sphere, which is not possible because
the homology of the sphere is nonzero.

## References
* [Allen Hatcher, *Algebraic topology*][hatcher02]


# Generalising Convexity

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

To prove anything non-trivial about convex functions, we need convex combinations in $Y$ to respect the order. This can be easily described in terms of the stochastic order on $R$-distributions on $Y$: we say $Y$ is an *ordered convex space* when its convex combination operation is monotone as a map from the space of $R$-distributions on $Y$ under the stochastic order to $Y$. The definition is in [#43211](https://github.com/leanprover-community/mathlib4/pull/43211).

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
