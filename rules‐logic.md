# rules‐logic

Boolean logic rule library.

## Import

```js
import {rules as logicRules} from 'yopl/rules/logic.js';
```

## Predicates

| Rule         | Arity | Relation                 |
| ------------ | ----- | ------------------------ |
| `logicalAnd` | 3     | `X ∧ Y = Z`              |
| `logicalOr`  | 3     | `X ∨ Y = Z`              |
| `logicalXor` | 3     | `X ⊕ Y = Z` (reversible) |
| `logicalNot` | 2     | `Y = ¬X` (reversible)    |

Each rule treats its arguments as JavaScript booleans (using `!!` coercion).

## Example

```js
import {variable} from 'deep6/env.js';
import assemble from 'deep6/traverse/assemble.js';
import solve from 'yopl';
import {rules as logicRules} from 'yopl/rules/logic.js';

const Z = variable('Z');
solve(logicRules, 'logicalAnd', [true, false, Z], env => {
  console.log(assemble(Z, env)); // false
});
```
