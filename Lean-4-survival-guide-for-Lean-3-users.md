# Links
* Lean 4 cheatsheet: https://github.com/madvorak/lean4-cheatsheet/blob/main/lean-tactics.pdf
* Differences with Lean 3 from the official Lean 4 manual: https://leanprover.github.io/lean4/doc/lean3changes.html

# Syntax changes

# Naming Conventions

# Tactic changes

## Tactic block changes

* Enter tactic mode by using `by` and then a newline, and indenting the tactics. Example:
```lean
example : True := by
  trivial
```
* Don't place comma's after tactics, you can go to the next tactic if you write it on a new line (in the same column)
* If you have multiple goals, you can focus on the first goal using `\.`
```lean
example : (True → p) → q → p ∧ q := by
  intros hp hq
  constructor
  · apply hp
    trivial
  · exact hq
```

## Specific tactic changes
* The analogue of `refine` is `refine'`.
* The square brackets in `rw [h]` are mandatory
* `split` has been removed. Use `constructor`.
* To work on the first goal use `· exact foo` instead of `{exact foo}`. Note that `·` is `\.`, *not* `\cdot`.

# How do I do X?

