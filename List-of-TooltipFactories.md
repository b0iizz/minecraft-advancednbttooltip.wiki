This is a List of valid text generators (so-called TooltipFactories) of this mod.
### `id` `"literal"`
* **Fields:** `"text"`
* Behaves like the short form `""`.
### `id` `multiple`
* **Fields:** `"texts"`
*  Behaves like the short form `[]`
### `id` `mix`
* **Fields:** `"texts"`(_Required_) `"separate_lines"` (_Optional: default true_)
* Behaves almost like `"multiple"` but instead appends the given TooltipFactories `texts` on the same line. The additional parameter `"separate_lines"` is used to control whether everything is squished on one line or if it should match lines for each of the TooltipFactories: 
```
lineA1 lineA2 lineB1 lineB2
``` 
or 
```
lineA1 lineB1 
lineA2 lineB2
```
### `id` `translated`
* **Fields:** `"key"` (_Required_) `"arguments"` (_Optional: default is_ `empty`)
* Returns a text translated to the current language of the given translation `"key"`, which are i. e. defined in the `assets/minecraft/lang/en_us.json`. Many translations have arguments which can be filled in (_i. e. book.pageIndicator_), which can be provided by the TooltipFactory `"arguments"` giving one argument on each separate line
### `id` `limit`
* **Fields:** `"text"` `"length"`
* Limits each line of the given TooltipFactory `text` to at most contain `length` characters.
### `id` `limit_lines`
* **Fields:** `"text"` `"limit"`
* Limits the given TooltipFactory `text` to at most have `limit` lines.
### `id` `conditional`
* **Fields:** `"condition"` `"success"` `"fail"`
* Gives either the same output as the TooltipFactory `success` if the TooltipCondition `condition` is met or else the same output as the TooltipFactory `fail`
### `id` `formatted`
* **Fields:** `"text"` (_Required_) `"bold"` `"italic"` `"strikethrough"` `"underline"` `"obfuscated"` `"centered"` (_All Optional: default false_) `"color"` (_Optional: no default value_)
* Formats the given TooltipFactory `text` according to the given format specifications. Please note that the `centered` parameter just centers the lines in relation to each other not to the whole tooltip itself
### `id` `effect`
* **Fields:** `"rawId"` `"duration"` (_Both Required_) `"strength"` (_Optional: no default value_)
* For each of the lines of the TooltipFactories `rawId`, `duration` and `strength` a potion effect tooltip is generated based on the given information on each line
