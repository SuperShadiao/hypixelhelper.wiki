# 关于这些api

这些是小沙雕亲手打滑 (划掉) 做的api工具, 方便使用
**注: 如果你家是移动网络且访问hypixelhelper.pages.dev出现connection reset错误, 尝试替换成xiaoshadiao.yqloss.net再试**

## Hypixel每日奖励领取

`https://hypixelhelper.pages.dev/xsdwk/claimhypdailyreward?action=get&rewardcode=奖励代码`

奖励代码是啥?? 就是...

![image](https://github.com/user-attachments/assets/6a7dd79b-f1b6-49ef-b75e-f1fe1b54dce0)

链接后面的333d1255就是奖励代码, 即https://hypixelhelper.pages.dev/xsdwk/claimhypdailyreward?action=get&rewardcode=333d1255

上面链接的返回示例

![image](https://github.com/user-attachments/assets/b567df78-4fa3-496d-86c8-f6054aebd951)

`{`
    `"msg": "成功啦",`
    `"rewardcode": "333d1255",`
    `"rawdata": {`
        `"rewards": [`
            `{`
                `"amount": 10,`
                `"rarity": "COMMON",`
                `"reward": "dust"`
            `},`
            `{`
                `"gameType": "PAINTBALL",`
                `"amount": 6000,`
                `"rarity": "COMMON",`
                `"reward": "coins"`
            `},`
            `{`
                `"gameType": "SKYWARS",`
                `"amount": 5000,`
                `"rarity": "COMMON",`
                `"reward": "tokens"`
            `}`
        `],`
        `"id": "333d1255",`
        `"skippable": true,`
        `"dailyStreak": {`
            `"value": 1,`
            `"score": 1,`
            `"highScore": 52,`
            `"keeps": true,`
            `"token": true`
        `},`
        `"ad": {`
            `"video": "yc7xiK4dnII",`
            `"duration": 30,`
            `"link": "https://store.hypixel.net/?utm_source=rewards-video&utm_medium=website&utm_content=yc7xiK4dnII&utm_campaign=Rewards",`
            `"buttonText": "Visit the Store"`
        `},`
        `"activeAd": 1,`
        `"playwire": false`
    `},`
    `"rewards": [`
        `"COMMON dust x10",`
        `"COMMON PAINTBALL coins x6000",`
        `"COMMON SKYWARS tokens x5000"`
    `],`
    `"auth": "eyJ0b2tlbiI6Inl0TFFMQ0psLTFFWjFSSXEwTENUZnRuQ0x0RmZuRzRPcTBhOCIsImNvb2tpZXMiOiJfY3NyZj1UZThaZEZueHRzSlhVZUlRZk1aRGZmOEs7IFBhdGg9LzsiLCJhY3RpdmVhZCI6MX0="`
`}`

主要查看下面的"rewards"数组数据和"auth"代码

接下来使用领取api

`https://hypixelhelper.pages.dev/xsdwk/claimhypdailyreward?action=claim&rewardcode=奖励代码&claimindex=奖励序号&auth=验证代码`

参数说明: 
> rewardcode就是上面的
> claimindex为奖励序号, 范围为0~2, 上面图片中返回的数组为

`["COMMON dust x10", "COMMON PAINTBALL coins x6000", "COMMON SKYWARS tokens x5000"]`

> auth就是上面提到的auth代码, 直接抄进去就行了

假如我要领取skywars硬币, 那么claimindex的值就为2, 其他的dust为0, PAINTBALL为1

那么凑合出来的链接应该是...

`https://hypixelhelper.pages.dev/xsdwk/claimhypdailyreward?action=claim&rewardcode=333d1255&claimindex=2&auth=eyJ0b2tlbiI6Inl0TFFMQ0psLTFFWjFSSXEwTENUZnRuQ0x0RmZuRzRPcTBhOCIsImNvb2tpZXMiOiJfY3NyZj1UZThaZEZueHRzSlhVZUlRZk1aRGZmOEs7IFBhdGg9LzsiLCJhY3RpdmVhZCI6MX0=`

直接访问之后

![image](https://github.com/user-attachments/assets/6cdb128e-dca4-458f-9be0-d1f021ccb146)
![image](https://github.com/user-attachments/assets/3d70da0e-3485-4bb5-a61b-650cf8594982)

okokokok!!
