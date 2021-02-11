## config.yml
```
#don't change this!!!!!!!!!
version: 210
options:
  debug: false
command:
  name: 'randomitem'
  aliases:
    - 'ri'
  permission: 'randomitem.admin'

```
## message.yml
```
prefix: '&d[&9RandomItem&d] '
item:
  save: '{prefix}&e保存了 &b{item} &5&lX1&e!'
  get: '{prefix}&e你得到了 &a{item} &5&lX{amount}&e!'
no-permission: '{prefix}&c你没有权限做这个!'
only-player: '{prefix}&c此命令只能玩家使用!'
valid:
  x-y-z: '{prefix}&c请检查您的X Y Z 坐标 必须为数字!'
  world: '{prefix}&c世界 &b{world} &c不存在!'
  item: '{prefix}&c物品 &b{item} &c不存在!'
  player: '{prefix}&c玩家 &b{player} &c不存在!'
  save: '{prefix}&c保存物品 &b{item} &c失败!'
  id: '{prefix}&cID &b{section-id} &c不存在! 已跳过!'
reload:
  default: '{prefix}&e插件已重载!'
  config: '{prefix}&e配置文件 &d&lconfig.yml &e更新了,已自动加载!'
  message: '{prefix}&e配置文件 &d&lmessage.yml &e更新了,已自动加载!'
  items: '{prefix}&e配置文件夹 &d&lItems/ &e下的文件更新了,已自动加载! &7(这个只会在文件加入/删除时自动加载 其它情况下请自行重载!)'
  global-sections: '{prefix}&e配置文件夹 &d&lGlobalSections/ &e下的文件更新了,已自动加载! &7(这个只会在文件加入/删除时自动加载 其它情况下请自行重载!)'
commands:
  - '&d&l&m================================================'
  - '&b/randomitem get [物品ID] (指向数据)                       &3- &e获取一个&e物品&e.'
  - '&b/randomitem give [玩家名] [物品ID] (指向数据)             &3- &e给某玩家&e一个物品&e.'
  - '&b/randomitem save [物品ID] [文件路径]                     &3- &e存储你手上的&e物品&e.'
  - '&b/randomitem drop [玩家ID] [物品ID] [世界名] [x] [y] [z]  &3- &e掉落物品&e.'
  - '&b/randomitem reload                                     &3- &e重载插件&e.'
  - '&d[]为必填项 , ()为可填项'
  - '&d(指向数据) 的 格式: &a[节点ID:值,节点ID:值…………]'
  - '&7字符串节点的值填子字符串节点的ID'
  - '&7且可以 以 &a[字符串节点ID:值;值;值]的形式 只让这三个值参加权重随机'
  - '&d&l&m================================================'
```
## GlobalSections/Basic.yml
```
#节点ID
品质:
  #节点类型
  type: strings
  #分字符串节点声明处
  strings:
    #分字符串节点ID (不重复就行,指向数据要用到)
    粗糙:
      #权重
      weight: 45
      values:
        - 'STICK'
        - '&8粗糙的'
        - '&e品质: &8粗糙'
        - '&f_______&b<-&8品质属性&b->&f_______'
        - ' &d攻击力: &810 '
        - '0'
    普通:
      weight: 35
      values:
        - 'WOOD_SWORD'
        - '&7普通的'
        - '&e品质: &7普通'
        - '&f_______&b<-&7品质属性&b->&f_______'
        - ' &d攻击力: &720 '
        - '0'
    良好:
      weight: 10
      values:
        - 'STONE_SWORD'
        - '&3良好的'
        - '&e品质: &e良好'
        - '&f_______&b<-&e品质属性&b->&f_______'
        - ' &d攻击力: &330 '
        - '0'
    优秀:
      weight: 6
      values:
        - 'IRON_SWORD'
        - '&a优秀的'
        - '&e品质: &a优秀'
        - '&f_______&b<-&a品质属性&b->&f_______'
        - ' &d攻击力: &a50 '
        - '1'
    史诗:
      weight: 3
      values:
        - 'GOLD_SWORD'
        - '&5史诗的'
        - '&e品质: &5史诗'
        - '&f_______&b<-&5品质属性&b->&f_______'
        - ' &d攻击力: &570 '
        - '2'
    传说:
      weight: 1
      values:
        - 'DIAMOND_SWORD'
        - '&6传说的'
        - '&e品质: &6传说'
        - '&f_______&b<-&6品质属性&b->&f_______'
        - ' &d攻击力: &6100 '
        - '3'
#节点ID
强度:
  #节点类型
  type: number
  #约到几位小数 (没有此节点就默认为整数(0) 但还是会保留1位)
  fixed: 0
  #随机数字的最小值
  start: '1'
  #随机数字的最大值
  bound: '20'
```
## Items/ExampleItem.yml
```
#物品ID
ExampleItem:
  #物品展示名 支持调用节点
  display: '<品质.1>&9村好剑♂'
  #物品材质 支持调用节点
  #例子:
  #material: '<品质.0>_SWORD'
  #注意这个调用节点的前提是 必须存在这个材质 不然会报错
  material: '<品质.0>'
  #物品描述 支持调用节点
  lores:
    - '<品质.2-4>'
    - '&f_______&b<-&8基础属性&b->&f_______'
    - '&6攻击力: &b<x>'
    - ''
    - '&7村里最好的剑...'
    - ''
    - '&e强度: &b<强度>'
  #物品NBT节点 支持值调用节点
  #例子:
  #nbt-keys:
  #  RPG_SYSTEM_ATTRIBUTE_Physical_Damage_Value: '<强度>*10'
  nbt-keys:
    Unbreakable: 1
    HideFlags: 6
  #物品附魔节点 支持值调用节点
  #例子:
  #enchantments:
  #  SWEEPING_EDGE: '<Example>'
  enchantments:
    SWEEPING_EDGE: <品质.5>
  #个体节点声明处
  randoms:
    #节点ID
    Example:
      #节点类型
      type: number
      #随机数字的最小值
      start: '10'
      #随机数字的最大值
      bound: '20'
    x:
      type: compute
      #最大值
      max: 100
      #约到几位小数 (没有此节点就默认为整数(0) 但还是会保留1位)
      fixed: 2
      formula: '(1+(<品质.5>/2)) * <Example> * <强度> / 20'
```
