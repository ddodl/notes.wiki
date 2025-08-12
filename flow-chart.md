```mermaid
graph LR
start --> pickFirst
pickFirst --> updateBoard
updateBoard --> chooseTarget
updateBoard-->|no atk & def|End
chooseTarget --> attack
attack --> updateBoard
updateBoard-->|team destroyed|End
updateBoard-->|0 attack = skip turn|updateBoard
```