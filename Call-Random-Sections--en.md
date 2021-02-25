## For example:
```
ExampleItem:
  display: '<quality.1> &9Big Sword♂'
  material: '<quality.0>'
  data: 0
  lores:
    - '<quality.2-4>'
    - '&f_______&b<-&8Basic Stats&b->&f_______'
    - '&6Damage: &b<x>'
    - ''
    - '&7The biggest&5♂ &7sword in the world...'
    - ''
    - '&eStrength: &b<strength>'
  #Supports to call the random section
  #For example:
  #  nbt-keys:
  #    Unbreakable: <quality.5>
  nbt-keys:
    Unbreakable: 1
    HideFlags: 6
  enchantments:
    sweeping: <quality.5>
```
### 1. **strings section**:
* It can be called in the following places:
* Item display name
* Material
* Item lore
* Value of item NBT
* Item enchant value
* number section's start and bound
* section's fixed value
* In the **formula of calculation section**
* In the **script of javascript section**

Write <**string section** ID> where supported to call** all lines**

Write <**string section** ID.index value> where supported to call the **special row**

(**index value**: start from 0, **format**: [start value]-[end value] (without [ and ]) )

(if you call it in lore and return multiple lines of string, it will **automatically wrap**.)

### 2. **number section**:
It can be called in the following places:
* It can be called in the following places:
* Item display name
* Material
* Item lore
* Value of item NBT
* Item enchant value
* other number section's start and bound
* section's fixed value
* string section's sub string section's value
* In the **formula of calculation section**
* In the **script of javascript section**

Write <**number section** ID> in where supported to call

### 3. **calculation section**:
It can be called in the following places:
* It can be called in the following places:
* Item display name
* Material
* Item lore
* Value of item NBT
* Item enchant value
* number section's start and bound
* section's fixed value
* string section's sub string section's value
* In the other **formula of calculation section**
* In the **script of javascript section**

Write <**calculation section** ID> in where supported to call

### 4. **javascript section**:
It can be called in the following places:
* It can be called in the following places:
* Item display name
* Material
* Item lore
* Value of item NBT
* Item enchant value
* number section's start and bound
* section's fixed value
* string section's sub string section's value
* In the **formula of calculation section**
* In the other **script of javascript section**

Write <**javascript section** ID> in where supported to call