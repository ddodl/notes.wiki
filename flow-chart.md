```mermaid
graph LR
createBoard --> End
createBoard --> choose_AtkDef_Player
choose_AtkDef_Player --> no_attack_minions
no_attack_minions --> choose_AtkDef_Player
choose_AtkDef_Player --> battle
battle --> End
```