# rules‐system

Built-in helpers and control predicates. Provides both the low-level term builders used to write rules and a `rules` object you can spread into your own rule database.

## Import

```js
import {head, term, list, listHead, rest, call, cut, fail, halt, isBound, rules as systemRules} from 'yopl/rules/system.js';
```

## Term builders

| Helper                | Returns                        | Description                                                                          |
| --------------------- | ------------------------------ | ------------------------------------------------------------------------------------ |
| `head(...args)`       | `{args}`                       | Rule head with the given argument vector.                                            |
| `term(name, ...args)` | `{name, args}`                 | Structured goal term.                                                                |
| `list(...args)`       | cons-list (or `null` if empty) | Build a yopl cons-list. Wrap the last arg in `rest()` to splice in an explicit tail. |
| `listHead(...args)`   | cons-list                      | Like `list`, but the _last_ argument is the tail directly. Requires ≥ 2 args.        |
| `rest(value)`         | `Tail`                         | Mark a value as the tail position for `list`.                                        |

```js
import {head, term, list, rest, listHead} from 'yopl/rules/system.js';

head(1, 2, 3); // → {args: [1, 2, 3]}
term('member', X, list); // → {name: 'member', args: [X, list]}
list(1, 2, 3); // → {value: 1, next: {value: 2, next: {value: 3, next: null}}}
list(1, 2, rest(tail)); // tail spliced in at the end
listHead(1, 2, tail); // {value: 1, next: {value: 2, next: tail}}
```

## Control predicates (inline goal functions)

| Helper             | Description                                                                               |
| ------------------ | ----------------------------------------------------------------------------------------- |
| `fail`             | Always fails — forces backtracking.                                                       |
| `halt`             | Aborts the proof search by clearing the driver stack.                                     |
| `cut(sys)`         | Builds a Prolog-style cut. Pass the trailing `...sys` rest-args from the rule definition. |
| `call(X)`          | Meta-call — evaluate `X` (a goal name, term, or bound variable) as a goal.                |
| `isBound(...vars)` | Succeeds when every supplied variable is bound.                                           |

```js
import {head, cut, fail, list, rest, term} from 'yopl/rules/system.js';

const rules = {
  // member with cut: stop after first match
  member: [(V, X, ...sys) => [head(list(V, rest(X)), V), cut(sys)], (V, X) => [head({next: X}, V), term('member', X, V)]]
};
```

## The `rules` object

Spreadable rule database. Includes:

- **Type tests:** `isVar`, `isNonVar`, `isNumber`, `isString`, `isNull`, `isUndefined`, `isArray`.
- **Equality:** `eq` (alias `unify`), `notEq` (alias `notUnifiable`).
- **Control:** `call`, `not`, `isUnifiable`, `conjunction`, `disjunction`, `true`, `once`.
- **Extended logic:** `counterExample`, `implies`.
- **Higher-order:** `map`, `filter`, `foldl`, `foldr`, `compose`, `converse`.

```js
import solve from 'yopl';
import {rules as systemRules} from 'yopl/rules/system.js';

const rules = {
  ...systemRules,
  myRule: () => [
    /* … */
  ]
};
solve(rules, 'myRule', [], env => {
  /* … */
});
```
