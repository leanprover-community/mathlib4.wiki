# Links
* Lean 4 cheatsheet: https://github.com/madvorak/lean4-cheatsheet/blob/main/lean-tactics.pdf
* Differences with Lean 3 from the official Lean 4 manual: https://leanprover.github.io/lean4/doc/lean3changes.html

# Syntax changes

# Naming Conventions

# Tactic changes

## Tactic block changes

* Enter tactic mode by using `by` and then a newline, 

## Specific tactic changes
* The analogue of `refine` is `refine'`.
* The square brackets in `rw [h]` are mandatory
* `split` has been removed. Use `constructor`.
* To work on the first goal use `· exact foo` instead of `{exact foo}`. Note that `·` is `\.`, *not* `\cdot`.

# How do I do X?

