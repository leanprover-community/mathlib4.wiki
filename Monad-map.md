A solid arrow upwards from `A` to `B` means "when in the `A` Monad, anything in `B` can be called directly", i.e. there is a lift from `B` to `A`. (If this arrow is labeled, you must call that function to do so.)

A dotted line downwards from `B` to `A` means that you can call a function (possibly with some extra arguments, such as initial state) to run `B` inside `A`. Note that many of these functions have apostrophe variants (e.g. `TermElabM.run` and `TermElabM.run'`): `run` typically returns the final state of the monad that we're running inside the other monad along with the actual return value, whereas `run'` simply discards it.

This diagram is ordered from bottom to top, with simpler monads at the bottom and more complex ones at the top. As such, lifts go up, and `run`-like functions go down.
 
```mermaid
graph BT
  TacticM["<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Elab.Tactic.TacticM#doc'>TacticM</a>"]
  TermElabM["<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Elab.Term.TermElabM#doc'>TermElabM</a>"]
  MetaM["<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Meta.MetaM#doc'>MetaM</a>
"]
  CoreM["<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Core.CoreM#doc'>CoreM</a>
"]
  EIO["<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=EIO#doc'>EIO</a>"]
  IO["<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=IO#doc'>IO</a>"]
  RequestM["<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Server.RequestM#doc'>RequestM</a>"]
  DelabM["<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.PrettyPrinter.Delaborator.DelabM#doc'>DelabM</a>"]
  BaseIO["<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=BaseIO#doc'>BaseIO</a>"]
  CommandElabM["<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Elab.Command.CommandElabM#doc'>CommandElabM</a>"]
  SimpM["<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Meta.Simp.SimpM#doc'>SimpM</a>"]
  FrontendM["<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Elab.Frontend.FrontendM#doc'>FrontendM</a>"]

  TermElabM --> TacticM;
  CoreM --> MetaM;
  IO --> FrontendM & CommandElabM & RequestM;
  MetaM -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Elab.Term.TermElabM.run#doc'>TermElabM.run</a>" ..- TermElabM;
  MetaM --> TermElabM;
  MetaM --> DelabM;
  MetaM -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.PrettyPrinter.delab#doc'>PrettyPrinter.delab</a>" .- DelabM;
  MetaM --> SimpM;
  IO -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Elab.Term.TermElabM.toIO#doc'>TermElabM.toIO</a>" .- TermElabM;
  BaseIO --> IO;
  BaseIO -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=EIO.toBaseIO#doc'>EIO.toBaseIO</a>" .- EIO;
  BaseIO --> EIO;
  EIO -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=IO.toEIO#doc'>IO.toEIO</a>" .- IO
  EIO -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=EIO.toIO#doc'>EIO.toIO</a>" .-> IO
  IO --> CoreM;
  IO -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Core.CoreM.toIO#doc'>CoreM.toIO</a>" .- CoreM;
  IO -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Meta.MetaM.toIO#doc'>MetaM.toIO</a>" .- MetaM;
  EIO -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Core.CoreM.run#doc'>CoreM.run</a>" .- CoreM;
  MetaM -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=StateRefT'.run'>StateRefT#doc'.run</a>" .- SimpM;
  TermElabM -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Elab.Tactic.run#doc'>Tactic.run</a>" .- TacticM;
  CoreM -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Meta.MetaM.run#doc'>MetaM.run</a>" .- MetaM;
  RequestM -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Server.RequestM.runCommandElabM#doc'>RequestM.runCommandElabM</a>" .- CommandElabM;
  RequestM -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Server.RequestM.runTermElabM#doc'>RequestM.runTermElabM</a>" .- TermElabM;
  CommandElabM -.-|"<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Elab.Command.liftTermElabM#doc'>liftTermElabM</a>"| TermElabM;
  FrontendM -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Elab.Frontend.runCommandElabM#doc'>Frontend.runCommandElabM</a>" .- CommandElabM;
  RequestM -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Server.RequestM.runCoreM#doc'>RequestM.runCoreM</a>" .- CoreM;
  CommandElabM -. "<a href='https://leanprover-community.github.io/mathlib4_docs/find/?pattern=Lean.Elab.Command.liftCoreM#doc'>liftCoreM</a>" .- CoreM;
```

Note that `IO` and `EIO` are taken to each other by the functions `IO.toEIO` and `EIO.toIO`, neither of which is a lift, so in this case, the top-to-bottom directionality of dotted lines isn't meaningful.

Many application-specific monads are defined in terms of monad transformers on top of typical metaprogramming monads; for example, in addition to `SimpM`, we have `SimpAll.M`, and many others. Instead of having dedicated functions to `run` in the monad they're defined on top of, many of these simply use the function given by the monad transformer, e.g. `StateRefT'.run` for `SimpM` to return to the `MetaM` monad. `SimpM` is given here as an example.