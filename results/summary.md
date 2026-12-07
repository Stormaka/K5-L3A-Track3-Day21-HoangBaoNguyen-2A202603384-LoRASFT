# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.11 | 0.07 | 1.00 | 947 | 16434 | live |
| base-tool-few | tool | few | 0.30 | 0.27 | 1.00 | 1917 | 13081 | live |
| base-tool-many | tool | many | 0.31 | 0.27 | 1.00 | 4087 | 28678 | live |
| base-sql-few | sql | few | 0.30 | 0.10 | 0.72 | 471 | 1680 | live |
| adapted-tool-zero | tool | zero | 0.98 | 0.97 | 1.00 | 1055 | 3465 | live |
| adapted-sql-few | sql | few | 0.45 | 0.43 | 1.00 | 471 | 1134 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.9667
 },
 "tokens_per_solved": {
  "base_best": 13081,
  "adapted": 3465
 },
 "regression": {
  "contract": "sql",
  "base": 0.1,
  "adapted": 0.4333,
  "delta": 0.3333
 }
}
```
