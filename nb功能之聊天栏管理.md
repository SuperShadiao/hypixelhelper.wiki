# 如何打开?
先输入/hhm指令, 按下图点击即可

![{B9839A8B-6851-4803-8B3A-6CF03F237C60}](https://github.com/SuperShadiao/hypixelhelper/assets/61408108/b9acb5ff-e92d-49d4-b8c3-cb44798ec062)

然后你将看到这个

![{DB82DE49-1067-4415-AC93-9287921FE216}](https://github.com/SuperShadiao/hypixelhelper/assets/61408108/9f91590a-1618-476a-9491-306286258964)

这个就是聊天栏消息管理设置界面

# 这是什么?
相当于一个触发器, 可以管理你的聊天栏

具体介绍一下功能:

输入框 - 问句/触发词: 你要输入关键词

输入框 - 答句: 你要输入你要发送的消息

当然, 两者你都可以使用[变量](https://github.com/SuperShadiao/hypixelhelper/wiki/%E5%A5%BD%E7%8E%A9%E7%9A%84%E5%8A%9F%E8%83%BD#%E5%8F%98%E9%87%8F%E6%9C%89%E4%BB%80%E4%B9%88%E7%94%A8), 他们会被自动转为相应的内容


使用正则: 字面意思, 你输入的问句/关键词会被转化为正则表达式来进行匹配聊天栏文本

是否发送消息: 你输入的答句是否会被发送

问句删颜色代码匹配: 聊天栏文本进入匹配时会先被删除颜色代码处理, 例如聊天栏产生了消息: "§a你好, §7世界", 则传入时会被变成"你好, 世界"

问句删首尾空匹配: 聊天栏文本进入匹配时会先被删除首尾空处理, 例如聊天栏产生了消息: "     >>> [MVP++] 5i_XiaoShadiao进入了大厅！ <<<   ", 则传入时会被变成">>> [MVP++] 5i_XiaoShadiao进入了大厅！ <<<"

过滤器: 当开启时, 若与聊天栏文本相匹配, 则该聊天栏文本不会出现在你的聊天栏上


# 怎么用?

![{5E99C5B5-504C-4c4e-9DCB-198EE50C835F}](https://github.com/SuperShadiao/hypixelhelper/assets/61408108/80049377-076f-49cc-acc2-eabb40a02a0a)

点击+按钮可以创建一个新的匹配方案, 点击<和>按钮可以翻页, 点击-按钮将会删除当前显示的方案

实例演示: 

![{0D5797F1-23C9-46de-A077-0CEE4D3D38A2}](https://github.com/SuperShadiao/hypixelhelper/assets/61408108/753bc6ce-3a8e-42bc-ab86-05aedd68a26b)

问句: "* 你好", 答句: "/ac 哎呀, 你好哟"
开启删首尾空和删颜色代码, 和发送消息


![{F3C97111-46E9-4c5f-84A0-4675F85082C1}](https://github.com/SuperShadiao/hypixelhelper/assets/61408108/0887b5ec-88c8-4d76-ac4e-771bb8a07326)

很好啊, 成功发送出答句





