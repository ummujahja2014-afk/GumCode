
# GumCode — NPC Creation

## Command
`Create_NPC`

Used to create an NPC in Minecraft Bedrock.

## Example

```text
/
Create_NPC

#walk=true
#jump=false
#run=true
#what*does*he*do:walk like others and run when he sees monster
#react=true
#explain-:(when he gets hit, he reacts and runs. When night he goes to his bed.)
```

## Settings

- `#walk` — Enables or disables walking.
- `#jump` — Enables or disables jumping.
- `#run` — Enables or disables running.
- `#what*does*he*do` — Describes what the NPC does.
- `#react` — Controls whether the NPC reacts.
- `#explain-:(...)` — Describes additional behavior not already controlled by other settings.
