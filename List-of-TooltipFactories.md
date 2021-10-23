This is a List of valid text generators (so-called TooltipFactories) of this mod.
# General TooltipFactories
## `id` `empty`
* Its just nothing
## `id` `literal`
* **Fields:** `"text"`
* Behaves like the short form `""`.
## `id` `translated`
* **Fields:** `"key"` (_Required_) `"arguments"` (_Optional: default is_ `empty`)
* Returns a text translated to the current language of the given translation `"key"`, which are i. e. defined in the `assets/minecraft/lang/en_us.json`. Many translations have arguments which can be filled in (_i. e. book.pageIndicator_), which can be provided by the TooltipFactory `"arguments"` giving one argument on each separate line
## `id` `formatted`
* **Fields:** `"text"` (_Required_) `"bold"` `"italic"` `"strikethrough"` `"underline"` `"obfuscated"` `"centered"` (_All Optional: default false_) `"color"` (_Optional: no default value_)
* Formats the given TooltipFactory `text` according to the given format specifications. Please note that the `centered` parameter just centers the lines in relation to each other not to the whole tooltip itself
## `id` `conditional`
* **Fields:** `"condition"` `"success"` `"fail"`
* Gives either the same output as the TooltipFactory `success` if the TooltipCondition `condition` is met or else the same output as the TooltipFactory `fail`
## `id` `limit`
* **Fields:** `"text"` `"length"`
* Limits each line of the given TooltipFactory `text` to at most contain `length` characters.
## `id` `limit_lines`
* **Fields:** `"text"` `"limit"`
* Limits the given TooltipFactory `text` to at most have `limit` lines.
## `id` `multiple`
* **Fields:** `"texts"`
*  Behaves like the short form `[]`
## `id` `mix`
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
## `id` `effect`
* **Fields:** `"rawId"` `"duration"` (_Both Required_) `"strength"` (_Optional: no default value_)
* For each of the lines of the TooltipFactories `rawId`, `duration` and `strength` a potion effect tooltip is generated based on the given information on each line
# Nbt-related TooltipFactories
## The concept of NbtPaths
A NbtPath is a way of specifying a path to the Nbt data of interest. The format is as follows:
* children of a parent compound are specified after a `.` (_`compound.child`_)
* elements of an array can be selected between `[]` (_`[123]`_)
* to select all elements of an array omit a number between the `[]` (_`[]`_)
* when multiple elements are selected, the are mostly treated individually by the TooltipFactories and put on separate lines.
## `id` `nbt_value`
* **Fields:** `"tag"` (_Required_) `"go_into_compounds"` `"go_into_lists"` `"colored"`(_All Optional: default false_)
* Just returns the element at the specified `tag`. If the element is a compound `go_into_compounds` decides if it prints the whole compound of just writes `{...}`. `go_into_lists` decides the same for lists and `[...]`. if `colored` is true, all values will be colored yellow while all keys are colored gray.
## `id` `nbt_size`
* **Fields:** `"tag"`
* Returns the size of the elements present at `tag` (_length of lists, number of children for compounds, 1 for all non-null primitive values or else 0_)
## `id` `nbt_text`
* **Fields:** `"tag"`
* Returns the JSON-Text specified at the given `tag`
## `id` `nbt_retarget`
* **Fields:** `"tag"` `"text"`
* All the paths of Nbt-related TooltipFactories inside of `text` will now be relative to `tag`. This is useful when extracting multiple things from a single Nbt-element inside of lists.