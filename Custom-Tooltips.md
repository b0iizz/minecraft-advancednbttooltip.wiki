## Getting started
To create a custom tooltip, just create a resourcepack containing a file 
**"assets/_yournamespace_/tooltip/_yourtooltipname_.json"**. The contents of this file may look something like this:
```
{
  "text": {
    "id": "nbt_retarget",
    "tag": "Effects[]",
    "text": {
      "id": "effect",
      "rawId": {
        "id": "nbt_value",
        "tag": "EffectId"
      },
      "duration": {
        "id": "nbt_value",
        "tag": "EffectDuration"
      }
    }
  },
  "condition": {
    "id": "and",
    "conditions": [
      {
        "id": "is_item",
        "items": [
          "minecraft:suspicious_stew"
        ]
      },
      {
        "id": "has_tag",
        "tag": "Effects"
      }
    ]
  }
}
```
This might look quite intimidating at first but in the following we will learn how everything works there.