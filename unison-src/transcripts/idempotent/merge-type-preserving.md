# `merge` keeps the dependents' stored form where it can

Like `update`, `merge` typechecks a dependent again only if it uses something whose type changed, or builds or matches on
a value of a type that changed. The others only take their new references.

``` ucm :hide
scratch/main> builtins.merge lib.builtin
```

Bob edits the body of a function, and Alice adds a dependent of it.

``` unison
helper : Nat -> Nat
helper n = n + 1

one : Nat
one = helper 1
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + helper : Nat -> Nat
  + one    : Nat

  Run `update` to apply these changes to your codebase.
```

``` ucm
scratch/main> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.

scratch/main> branch alice

  Done. I've created the alice branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /alice`.

scratch/main> branch bob

  Done. I've created the bob branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /bob`.
```

``` unison
two : Nat
two = helper 2 + one
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + two : Nat

  Run `update` to apply these changes to your codebase.
```

``` ucm
scratch/alice> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` unison
helper : Nat -> Nat
helper n = n + 2
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  ~ helper : Nat -> Nat

  ~ (modified)

  Run `update` to apply these changes to your codebase.
```

``` ucm
scratch/bob> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  That's done. Nothing that code uses changed its type, so I'm
  saving the results without typechecking it again...

  Done.

scratch/alice> merge /bob

  Loading namespaces...

  Computing diff...

  Loading definitions...

  Computing merge...

  I merged scratch/bob into scratch/alice.

scratch/alice> view one two

  one : Nat
  one = helper 1

  two : Nat
  two =
    use Nat +
    helper 2 + one
```

Bob widens a type, which Alice's dependent is typechecked against. What's above it keeps its type, so it isn't.

``` unison
pick : Nat -> Nat
pick x = x
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + pick : Nat -> Nat

  Run `update` to apply these changes to your codebase.
```

``` ucm
sig/main> builtins.merge lib.builtin

  Done.

sig/main> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.

sig/main> branch alice

  Done. I've created the alice branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /alice`.

sig/main> branch bob

  Done. I've created the bob branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /bob`.
```

``` unison
picked : Nat
picked = pick 1

above : Nat
above = picked + 1
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + above  : Nat
  + picked : Nat

  Run `update` to apply these changes to your codebase.
```

``` ucm
sig/alice> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` unison
pick : a -> a
pick x = x
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  ~ pick : a -> a

  ~ (modified)

  Run `update` to apply these changes to your codebase.
```

``` ucm
sig/bob> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.

sig/alice> merge /bob

  Loading namespaces...

  Computing diff...

  Loading definitions...

  Computing merge...

  I merged sig/bob into sig/alice.

sig/alice> view picked above

  above : Nat
  above =
    use Nat +
    picked + 1

  picked : Nat
  picked = pick 1
```

Bob adds a constructor. Alice's function that only passes a shape along is substituted, and the one that builds a shape
is typechecked again.

``` unison
type Shape = Circle Nat

area : Shape -> Nat
area = cases Circle n -> n
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + type Shape

  + area : Shape -> Nat

  Run `update` to apply these changes to your codebase.
```

``` ucm
shape/main> builtins.merge lib.builtin

  Done.

shape/main> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.

shape/main> branch alice

  Done. I've created the alice branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /alice`.

shape/main> branch bob

  Done. I've created the bob branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /bob`.
```

``` unison
pass : Shape -> Nat
pass shape = area shape

make : Shape
make = Circle 1

type Scene = Scene Shape
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + type Scene

  + make : Shape
  + pass : Shape -> Nat

  Run `update` to apply these changes to your codebase.
```

``` ucm
shape/alice> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` unison
type Shape = Circle Nat | Square Nat

area : Shape -> Nat
area = cases
  Circle n -> n
  Square n -> n
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  ~ type Shape

  ~ area : Shape -> Nat

  ~ (modified)

  Run `update` to apply these changes to your codebase.
```

``` ucm
shape/bob> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.

shape/alice> merge /bob

  Loading namespaces...

  Computing diff...

  Loading definitions...

  Computing merge...

  I merged shape/bob into shape/alice.

shape/alice> view pass make Scene

  type Scene = Scene Shape

  make : Shape
  make = Circle 1

  pass : Shape -> Nat
  pass shape = area shape
```

A dependent that no longer typechecks reports the usual failure.

``` unison
broken : Nat -> Nat
broken x = x
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + broken : Nat -> Nat

  Run `update` to apply these changes to your codebase.
```

``` ucm
fail/main> builtins.merge lib.builtin

  Done.

fail/main> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.

fail/main> branch alice

  Done. I've created the alice branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /alice`.

fail/main> branch bob

  Done. I've created the bob branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /bob`.
```

``` unison
user : Nat
user = broken 1 + 1
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + user : Nat

  Run `update` to apply these changes to your codebase.
```

``` ucm
fail/alice> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` unison
broken : Text -> Text
broken x = x
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  ~ broken : Text -> Text

  ~ (modified)

  Run `update` to apply these changes to your codebase.
```

``` ucm
fail/bob> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` ucm :error
fail/alice> merge /bob

  Loading namespaces...

  Computing diff...

  Loading definitions...

  Computing merge...

  I couldn't automatically merge fail/bob into fail/alice.

  You're now on a temporary branch, merge-bob-into-alice, and
  the definitions to fix are in merge-bob-into-alice-85f396d7.u.

  Edit the file, then run:

      fail/merge-bob-into-alice> load merge-bob-into-alice-85f396d7.u

  If `load` reports errors, fix them and run it again. When the
  file loads with no errors, run:

      fail/merge-bob-into-alice> update

  `update` saves the file's definitions into alice, removes any
  definitions you deleted from the file, and deletes the
  temporary branch. To abandon the merge instead, run `cancel`.

  Note: Definitions listed in the file don't exist in the branch
  until a successful `update`.
```

``` unison :added-by-ucm merge-bob-into-alice-85f396d7.u
user : Nat
user =
  use Nat +
  broken 1 + 1

```

A reference can move to a dependent on the other side that has another type. Alice changes `z` and adds `c`, which uses
`y`, a `Nat` for her. Bob makes `y` a `Text` that still uses `z`, so `c` is typechecked against Bob's `y`.

``` unison
z : Nat
z = 1

y : Nat
y = z + 1
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + y : Nat
  + z : Nat
  ~ broken : Text -> Text
  - user : Nat

  + (added), ~ (modified), - (deleted)

  Run `update` to apply these changes to your codebase and
  complete the merge, or `cancel` to cancel the merge.
```

``` ucm
cross/main> builtins.merge lib.builtin

  Done.

cross/main> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.

cross/main> branch alice

  Done. I've created the alice branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /alice`.

cross/main> branch bob

  Done. I've created the bob branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /bob`.
```

``` unison
z : Nat
z = 2

c : Nat
c = List.size [y]
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  Also typechecking, from the codebase: y. They use what this
  file redefines, so they are part of the file now, and `update`
  saves them rebuilt on the new definition.

  + c : Nat
  ~ y : Nat
  ~ z : Nat

  + (added), ~ (modified)

  Run `update` to apply these changes to your codebase.
```

``` ucm
cross/alice> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` unison
y : Text
y = Nat.toText z
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  ~ y : Text

  ~ (modified)

  Run `update` to apply these changes to your codebase.
```

``` ucm
cross/bob> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` ucm
cross/alice> merge /bob

  Loading namespaces...

  Computing diff...

  Loading definitions...

  Computing merge...

  I merged cross/bob into cross/alice.
```

``` ucm
cross/alice> view c y

  c : Nat
  c = List.size [y]

  y : Text
  y = Nat.toText z
```

When Alice's `c` only typechecks with the `y` she has, the merge fails.

``` unison
z : Nat
z = 1

y : Nat
y = z + 1
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  ~ y : Nat
  ~ z : Nat

  ~ (modified)

  Run `update` to apply these changes to your codebase.
```

``` ucm
crossfail/main> builtins.merge lib.builtin

  Done.

crossfail/main> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.

crossfail/main> branch alice

  Done. I've created the alice branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /alice`.

crossfail/main> branch bob

  Done. I've created the bob branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /bob`.
```

``` unison
z : Nat
z = 2

c : Nat
c = y + 1
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  Also typechecking, from the codebase: y. They use what this
  file redefines, so they are part of the file now, and `update`
  saves them rebuilt on the new definition.

  + c : Nat
  ~ y : Nat
  ~ z : Nat

  + (added), ~ (modified)

  Run `update` to apply these changes to your codebase.
```

``` ucm
crossfail/alice> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` unison
y : Text
y = Nat.toText z
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  ~ y : Text

  ~ (modified)

  Run `update` to apply these changes to your codebase.
```

``` ucm
crossfail/bob> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` ucm :error
crossfail/alice> merge /bob

  Loading namespaces...

  Computing diff...

  Loading definitions...

  Computing merge...

  I couldn't automatically merge crossfail/bob into
  crossfail/alice.

  You're now on a temporary branch, merge-bob-into-alice, and
  the definitions to fix are in merge-bob-into-alice-8c403f29.u.

  Edit the file, then run:

      crossfail/merge-bob-into-alice> load merge-bob-into-alice-8c403f29.u

  If `load` reports errors, fix them and run it again. When the
  file loads with no errors, run:

      crossfail/merge-bob-into-alice> update

  `update` saves the file's definitions into alice, removes any
  definitions you deleted from the file, and deletes the
  temporary branch. To abandon the merge instead, run `cancel`.

  Note: Definitions listed in the file don't exist in the branch
  until a successful `update`.
```

``` unison :added-by-ucm merge-bob-into-alice-8c403f29.u
c : Nat
c =
  use Nat +
  y + 1

y : Text
y = Nat.toText z

```

A name that the other side points at a builtin is typechecked against it as well. Bob makes `x` another name for
`Nat.increment`, and Alice's `c` uses `x` as a `Nat`.

``` unison
x : Nat
x = 1
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + x : Nat
  - c : Nat
  - y : Nat

  (and 1 unchanged term)

  + (added), - (deleted)

  Run `update` to apply these changes to your codebase and
  complete the merge, or `cancel` to cancel the merge.
```

``` ucm
builtin/main> builtins.merge lib.builtin

  Done.

builtin/main> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.

builtin/main> branch alice

  Done. I've created the alice branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /alice`.

builtin/main> branch bob

  Done. I've created the bob branch based off of main.

  Tip: To merge your work back into the main branch, first
       `switch /main` then `merge /bob`.
```

``` unison
c : Nat
c = x + 1
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + c : Nat

  Run `update` to apply these changes to your codebase.
```

``` ucm
builtin/alice> update

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` ucm
builtin/bob> delete.term x

  I deleted these terms:

    1. x

  Tip: You can use `undo` or use a hash from `reflog` to undo
       this change.

builtin/bob> alias.term lib.builtin.Nat.increment x

  Done.
```

``` ucm :error
builtin/alice> merge /bob

  Loading namespaces...

  Computing diff...

  Loading definitions...

  Computing merge...

  I couldn't automatically merge builtin/bob into builtin/alice.

  You're now on a temporary branch, merge-bob-into-alice, and
  the definitions to fix are in merge-bob-into-alice-d88c81f5.u.

  Edit the file, then run:

      builtin/merge-bob-into-alice> load merge-bob-into-alice-d88c81f5.u

  If `load` reports errors, fix them and run it again. When the
  file loads with no errors, run:

      builtin/merge-bob-into-alice> update

  `update` saves the file's definitions into alice, removes any
  definitions you deleted from the file, and deletes the
  temporary branch. To abandon the merge instead, run `cancel`.

  Note: Definitions listed in the file don't exist in the branch
  until a successful `update`.
```

``` unison :added-by-ucm merge-bob-into-alice-d88c81f5.u
c : Nat
c =
  use Nat +
  x + 1

```

A reference moves once. Bob's `n` has the hash that `m` had, so a dependent that uses `n` isn't taken for one that uses
`m`, whether it's typechecked again (`d`, since `pick` changed its type) or substituted (`e` and `g`):

``` ucm :hide
shift/main> builtins.merge lib.builtin
```

``` unison :hide
n : Nat
n = 1

m : Nat
m = 2

pick : Nat -> Nat
pick x = x
```

``` ucm :hide
shift/main> update

shift/main> branch alice

shift/main> branch bob
```

``` unison :hide
d : Nat
d = pick n

e : Nat
e = n + 10

g : Nat
g = m + 10
```

``` ucm :hide
shift/alice> update
```

``` unison :hide
n : Nat
n = 2

m : Nat
m = 3

pick : a -> a
pick x = x
```

``` ucm :hide
shift/bob> update
```

``` ucm
shift/alice> merge /bob

  Loading namespaces...

  Computing diff...

  Loading definitions...

  Computing merge...

  I merged shift/bob into shift/alice.

shift/alice> view n m d e g

  d : Nat
  d = pick n

  e : Nat
  e =
    use Nat +
    n + 10

  g : Nat
  g =
    use Nat +
    m + 10

  m : Nat
  m = 3

  n : Nat
  n = 2
```

``` unison
> (d, e, g)
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  No changes found.

    1 | > (d, e, g)
          ⧩
          (2, 12, 13)
```

Constructors of the same shape can trade places without changing the hash of their type, and a dependent follows their
names:

``` ucm :hide
constructors/main> builtins.merge lib.builtin
```

``` unison :hide
type T = Foo Nat | Bar Nat
```

``` ucm :hide
constructors/main> update

constructors/main> branch alice

constructors/main> branch bob
```

``` unison :hide
f : T
f = Foo 1

g : T -> Text
g = cases
  Foo _ -> "foo"
  Bar _ -> "bar"
```

``` ucm :hide
constructors/alice> update
```

``` unison :hide
type T = Bar Nat | Foo Nat
```

``` ucm :hide
constructors/bob> update
```

``` ucm
constructors/alice> merge /bob

  Loading namespaces...

  Computing diff...

  Loading definitions...

  Computing merge...

  I merged constructors/bob into constructors/alice.

constructors/alice> view T f g

  type T = Bar Nat | Foo Nat

  f : T
  f = Foo 1

  g : T -> Text
  g = cases
    Foo _ -> "foo"
    Bar _ -> "bar"
```
