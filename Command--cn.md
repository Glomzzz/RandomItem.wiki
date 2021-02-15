# 指令列表

* /randomitem get [物品ID] (指向数据)                                           - 获取一个物品.
* /randomitem give [玩家名] [物品ID] (指向数据)                                  - 给某玩家一个物品.
* /randomitem list (页数)                                                      - 列出随机物品列表.
* /randomitem save [物品ID] [文件路径]                                          - 存储你手上的物品.
* /randomitem drop [玩家ID] [物品ID] [世界名] [x] [y] [z]                       - 掉落物品.
* /randomitem reload                                                          - 重载插件.

(注: randomitem可以缩写成ri)

[]为必填项 , ()为可填项

(指向数据) 的 格式: [节点ID:值,节点ID:值]

字符串节点的值填子字符串节点的ID   且可以 以 [字符串节点ID:A;B;C]的形式 只让ABC三个子字符串参加权重随机
