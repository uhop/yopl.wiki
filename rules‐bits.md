# rules‐bits

Bitwise rule library.

## Import

```js
import {rules as bitsRules} from 'yopl/rules/bits.js';
```

## Predicates

| Rule     | Arity | Relation     | Notes         |
| -------- | ----- | ------------ | ------------- |
| `bitAnd` | 3     | `X & Y = Z`  | Forward-only. |
| `bitOr`  | 3     | `X \| Y = Z` | Forward-only. |
| `bitXor` | 3     | `X ^ Y = Z`  | Reversible.   |
| `bitNot` | 2     | `X = ~Y`     | Reversible.   |

## Example

```js
import {variable} from 'deep6/env.js';
import assemble from 'deep6/traverse/assemble.js';
import solve from 'yopl';
import {rules as bitsRules} from 'yopl/rules/bits.js';

const Z = variable('Z');
solve(bitsRules, 'bitAnd', [0b1100, 0b1010, Z], env => {
  console.log(assemble(Z, env).toString(2)); // 1000
});
```
