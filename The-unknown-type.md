Design desicion: Which Erlang type to use as the unknown type?

Options: `any()`, **?**, `unknown()`.

Using any() as the unknown type
-------------------------------

* `+` The unknown type can be expressed without introducing a new type in the language
* `+` any() is already used in the sense of 'unknown', e.g. `list() :: [any()]`
* `-` any() and term() are not synonyms anymore (slightly confusing)
* `-` Misses type error where any() is used in the sense of term(), i.e. to express the type including all possible values
    * When measuring the amount of typed code, occurences of any() should be counted as untyped.
    * Possibly issue warnings for occurrences of any() in specs and type definitions.

```
missed_type_error() ->
    g(f()).

%% any() used in the sense of term()
-spec f() :: any().
f() -> receive X -> X end.

-spec g(integer()) ->
g(X) -> X + X.
```

Using an unknown type without syntax
------------------------------------

* `-` Not possible to write types containing partially unknown types
    * This forces types or specs to be either fully specified or omitted (non-gradual)
    * (Partially unknown types are still used in the type-checker.)
* `+` any() is still the supertype of everything; any() == term()
* `-` any() used in the sense of 'unknown' in legacy code will give type errors;
  must be replaced by a narrower type or removed.

```Erlang
type_error() ->
    g(f()).

%% any() used in the sense of 'unknown' in legacy code
-spec f() :: any().
f() -> receive X -> X end.

%% Untyped function
g(X) -> X + X.
```

Using unknown()
---------------

* `-` New syntax; incompatible with non-gradual-typing tools
* `-` Re-definition of pre-defined types, e.g.
    * `list() :: [unknown()]`
    * `map() :: #{unknown() => unknown()}`
    ^* `fun() :: fun((...) -> unknown())`
* `+` No confusion with term()
* `+` Errors where any() is used in the sense of unknown(). Correcting these makes code more clear.
* `-` Longer to write than `any()`.