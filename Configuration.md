# Configs
## config.yml
```
#don't change this!!!!!!!!!
version: 210
options:
  debug: true
command:
  name: 'randomitem'
  aliases:
    - 'ri'
  permission: 'randomitem.admin'

```

## message.yml
```
prefix: '&d[&bRandomItem&d] '
item:
  save: '{prefix}&eSaved &b{item} &5&lX1 &esuccessfully!'
  get: '{prefix}&eYou got &a{item} &5&lX{amount}&e!'
no-permission: '{prefix}&cYou don t have the permission to do this!'
only-player: '{prefix}&cThis command can only be used by players!'
valid:
  x-y-z: '{prefix}&cPlease check that the X, Y, Z coordinates you entered must be numeric!'
  world: '{prefix}&cThe world &b{world} &cdoesn t exist!'
  item: '{prefix}&cThe item &b{item} &cdoesn t exist!'
  player: '{prefix}&cThe player &b{player} &cdoesn t exist!'
  save: '{prefix}&cThe &b{item} &ccan t be saved!'
  id: '{prefix}&cID &b{section-id} &cdoesn t exist! Skip!'
reload:
  default: '{prefix}&eReloaded successfully!'
  config: '{prefix}&eFile &d&lconfig.yml &eupdated,And it has been loaded automatically!'
  message: '{prefix}&eFile &d&lmessage.yml &eupdated,And it has been loaded automatically!'
  items: '{prefix}&eThe files in the folder &d&lItems/ &eupdated,And it has been loaded automatically! &7(This will only be loaded automatically when the file is added / deleted. In other cases, please reload it yourself!)'
  global-sections: '{prefix}&eThe files in the folder &d&lGlobalSections/ &eupdated,And it has been loaded automatically! &7(This will only be loaded automatically when the file is added / deleted. In other cases, please reload it yourself!)'
commands:
  - '&d&l&m================================================'
  - '&b/randomitem get [ItemID] (Point Data) &3- &eget a &eitem&e.'
  - '&b/randomitem give [PlayerName] [ItemID] (Point Data) &3- &egive somebody a &eitem&e.'
  - '&b/randomitem save [ItemID] [Path] &3- &esave the &eitem&e that in your hand.'
  - '&b/randomitem drop [PlayerName] [ItemID] [WorldName] [x] [y] [z]  &3- &eDrop item in somewhere&e.'
  - '&b/randomitem reload       &3- &ereload the plugin&e.'
  - '&d[]is a required , () is optional'
  - '&d(Point Data)’s format: &a[Random Section ID:Value,Random Section ID:Value]'
  - '&7The value of the string section is filled with the ID of its substring section'
  - '&7You can also use the format of &a[String Section ID:A,B,C]&7 to let only the three substrings A,B,C participate in the random weighting.'
  - '&d&l&m================================================'

```

## GlobalSections\Basic.yml
```
quality:
  type: strings
  strings:
    Rough:
      weight: 45
      values:
        - 'STICK'
        - '&8Rough'
        - '&eQuality: &8Rough'
        - '&f_______&b<-&8Quality Attribute&b->&f_______'
        - ' &dDamage: &810 '
        - '0'
    Normal:
      weight: 35
      values:
        - 'WOOD_SWORD'
        - '&7Normal'
        - '&eQuality: &7Normal'
        - '&f_______&b<-&7Quality Attribute&b->&f_______'
        - ' &dDamage: &720 '
        - '0'
    Fine:
      weight: 10
      values:
        - 'STONE_SWORD'
        - '&3Fine'
        - '&eQuality: &eFine'
        - '&f_______&b<-&eQuality Attribute&b->&f_______'
        - ' &dDamage: &330 '
        - '0'
    Excellent:
      weight: 6
      values:
        - 'IRON_SWORD'
        - '&aExcellent'
        - '&eQuality: &aExcellent'
        - '&f_______&b<-&aQuality Attribute&b->&f_______'
        - ' &dDamage: &a50 '
        - '1'
    Epic:
      weight: 3
      values:
        - 'GOLD_SWORD'
        - '&5Epic'
        - '&eQuality: &5Epic'
        - '&f_______&b<-&5Quality Attribute&b->&f_______'
        - ' &dDamage: &570 '
        - '2'
    Legendary:
      weight: 1
      values:
        - 'DIAMOND_SWORD'
        - '&6Legendary'
        - '&eQuality: &6Legendary'
        - '&f_______&b<-&6Quality Attribute&b->&f_______'
        - ' &dDamage: &6100 '
        - '3'
strength:
  type: number
  #About how many decimal places, '0' means integer.
  fixed: 0
  start: '1'
  bound: '20'
```

## Items\ExampleItem.yml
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
    SWEEPING_EDGE: <quality.5>
  randoms:
    Example:
      type: number
      start: '10'
      bound: '20'
    x:
      type: compute
      max: 100
      fixed: 2
      formula: '(1+(<quality.5>/2)) * <Example> * <strength> / 20'
```