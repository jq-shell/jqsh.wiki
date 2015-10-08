The **context** is a collection of metadata which is passed around as part of [channels](channel). It contains the following info:

*   The argument vector `jqsh` was called with
*   A boolean flag indicating whether or not the current code is being imported, for `isMain`
*   The built-in functions and other filters

## Built-in context

The default context defines the following filters:

*   Addition (`α + β`)
*   Alternative (`α // β`)
*   Apply (`α.β`, `a β γ δ`)
*   Array literal (`[α]`)
*   Assignment (`α = β`)
*   Channel chaining (`α, β`)
*   Channel pairing (`α ++ β`)
*   Channel repetition (`α ** β`)
*   Channel zipping (`α,, β`)
*   Command (`!α β γ δ`, `!!α β γ δ`, `!-α β γ δ`)
*   Comparison (`α != β`, `α < β`, `α <= β`, `α == β`, `α > β`, `α >= β`)
*   Copy file (`α >|> β`)
*   Division (`α / β`)
*   Empty (no syntactic representation)
*   Exit-wise and (`α && β`)
*   Exit-wise or (`α || β`)
*   Exponentiation (`α ^ β`)
*   Filter assignment (`α |= β`)
*   Filter grouping (`(α)`)
*   Function definition (`α β γ := δ`)
*   Ignore exceptions (`α?`)
*   Last output (`_`, only available in the [repl](repl))
*   Match (`~α`)
*   Match and replace (`~/α/β/`)
*   Matches (`α ~= β`)
*   Modulo (`α % β`)
*   Move file (`α >> β`)
*   Multiplication (`α * β`)
*   Object entry (`α: β`)
*   Object literal (`{α}`)
*   Operator assignment (`%=`, `**=`, `*=`, `++=`, `-=`, `//=`, `/=`, `^=`)
*   Parallel evaluation (`α; β`)
*   Pipe (`α | β`)
*   Pipe from file (`α >>| β`, `α >| β`)
*   Pipe to file (`α |> β`, `α |>> β`)
*   Quote (`'α`)
*   Recurse down (`..`)
*   Sequential evaluation (`;;`)
*   Slice (`α[]`, `α[β]`, `α{}`, `α{β}`)
*   String literal (`"..."`, `"...\(α)..."`)
*   Subtraction (`α - β`)
*   Symlink file (`α << β`)
*   Variable (`$α`, `@α`, `\α`)

And the following keywords:

*   `and`
*   `catch`
*   `else`
*   `elseIf`
*   `end`
*   `except`
*   `if`
*   `or`
*   `then`
*   `try`