# rules‐math

Arithmetic rule library.

## Import

```js
import {rules as mathRules} from 'yopl/rules/math.js';
```

## Predicates

| Rule  | Arity | Relation    | Notes                                                   |
| ----- | ----- | ----------- | ------------------------------------------------------- |
| `add` | 3     | `X + Y = Z` | Reversible — any one missing operand can be solved for. |
| `sub` | 3     | `X − Y = Z` | Reversible.                                             |
| `mul` | 3     | `X × Y = Z` | Reversible.                                             |
| `div` | 3     | `X ÷ Y = Z` | Reversible.                                             |
| `neg` | 2     | `X = −Y`    | Reversible.                                             |

Each rule includes specialised "shortcut" clauses for common cases (`X + 0 = X`, `0 × _ = 0`, `1 × X = X`, etc.).

## Example

```js
import {variable} from 'deep6/env.js';
import assemble from 'deep6/traverse/assemble.js';
import solve from 'yopl';
import {rules as mathRules} from 'yopl/rules/math.js';

const Z = variable('Z');
solve(mathRules, 'add', [2, 3, Z], env => {
  console.log(assemble(Z, env)); // 5
});
```
