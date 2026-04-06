# rules‐comp

Comparison rule library.

## Import

```js
import {rules as compRules} from 'yopl/rules/comp.js';
```

## Predicates

| Rule | Arity | Succeeds when                                                     |
| ---- | ----- | ----------------------------------------------------------------- |
| `lt` | 2     | `X < Y` and both are bound, comparable values (number or string). |
| `le` | 2     | `X ≤ Y`, same constraints as `lt`.                                |
| `gt` | 2     | `X > Y`, same constraints.                                        |
| `ge` | 2     | `X ≥ Y`, same constraints.                                        |
| `nz` | 1     | The argument is non-zero (not `0`).                               |

`lt`/`le`/`gt`/`ge` require both operands to be bound and of the same comparable type; mixing a number with a string fails.

## Example

```js
import solve from 'yopl';
import {rules as compRules} from 'yopl/rules/comp.js';

solve(compRules, 'lt', [1, 2], () => console.log('1 < 2'));
solve(compRules, 'lt', ['a', 'b'], () => console.log('a < b'));
```
