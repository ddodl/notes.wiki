```mermaid
graph LR
start --> pickFirst
pickFirst --> updateBoard
updateBoard --> chooseTarget
updateBoard-->|no atk & def|End
chooseTarget --> attack
attack --> updateBoard
updateBoard-->|team destroyed|End
```