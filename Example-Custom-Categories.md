<details>
<summary style="cursor: pointer;">Example (<a href="https://cdn.discordapp.com/attachments/961857185019727882/961858902146822154/sample_your_category.json" target="_blank">Download File</a>)</summary>

```json
{
  "id": "sample_your_category",
  "name": "My Challenge!",
  "version": ">=1.13",
  "src_category": "mc#idk",
  "conditions": [
    [
      {
        "type": "obtain_item",
        "name": "diamond",
        "item_id": "minecraft:diamond"
      },
      {
        "type": "player_stat",
        "name": "kill_slime",
        "category": "minecraft:killed",
        "stat": "minecraft:slime",
        "goal": 10
      },
      {
        "type": "player_stat",
        "name": "update_stat",
        "category": "minecraft:custom",
        "stat": "minecraft:jump",
        "goal": 10
      }
    ],
    [
      {
        "type": "achieve_advancement",
        "name": "enter_end",
        "advancement": "minecraft:end/root"
      }
    ]
  ]
}
```

</details>