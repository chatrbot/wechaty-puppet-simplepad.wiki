## 使用示例
> 这里是基本的Wechaty使用示例,具体操作和项目结构可以根据自己项目来修改
- Start
  - [创建机器人](https://github.com/chatrbot/wechaty-puppet-simplepad/wiki/Wechaty-API%E4%BD%BF%E7%94%A8%E7%A4%BA%E4%BE%8B#%E5%88%9B%E5%BB%BA%E6%9C%BA%E5%99%A8%E4%BA%BA)
  - [启动机器人和注册回调事件]()
- Message
- Contact
- FriendShip
- Tag

### 创建机器人
```typescript
import { Wechaty } from "wechaty"
import { PuppetSimplePad } from "wechaty-puppet-simplepad"

const puppet = new PuppetSimplePad({ token })
const bot = new Wechaty({ puppet })
```

### 启动机器人和注册回调事件
- 这里获取扫码图片看起来繁琐其实只是[获取图片]->[解析内容]->[根据内容生成二维码]这几步  
- 二维码获取只有在第一次登录的时候需要,之后如果账户没有退出(手机上退出其他平台)下次启动会自动登录,无需扫码  
  
如果觉得麻烦可以  
- 直接把获得的二维码图片写入本地文件
```typescript
fs.writeFile('/tmp/qr.png', buffer, (err) => {
  if (err) {
    console.error('write qrcode file err', err)
  }
})
```
- 使用管理后台登录帐号
#### Referenc
- [WechatyEvent](https://wechaty.js.org/docs/api/wechaty/#wechatyeventname)    
- [WechatyEventFunction](https://wechaty.js.org/docs/api/wechaty/#wechatyeventfunction)  
```typescript
import { FriendshipType, ScanStatus } from "wechaty-puppet"
import { program } from "commander"
import QrcodeTerminal from "qrcode-terminal"
import QrCode from "qrcode-reader"
import Jimp from "jimp"

const puppet = new PuppetSimplePad({ token })
const bot = new Wechaty({ puppet })

bot.on("scan", async (qrcode: string, status: ScanStatus) => {
    /**
     * 由于服务端设计的不同,SimplePad和其他Puppet实现在获取二维码的数据上有所不同
     * 其他Puppet实现可能获取到的是"二维码解析"后的数据内容,SimplePad获取到的是一
     * 个二维码图片,所以需要先解析一次二维码,然后再把内容重新生成一个二维码输出到终端
     */
    if (status === ScanStatus.Waiting && qrcode) {
        const buffer = Buffer.from(qrcode, "base64")
        await Jimp.read(buffer, function (err, image) {
            if (err) {
                console.error("jimp err", err)
                return
            }
            const qr = new QrCode()
            qr.callback = function (err: any, result: any) {
                if (err) {
                    console.error("call back err", err)
                    return
                }
                QrcodeTerminal.generate(result.result, { small: true })
            }
            qr.decode(image.bitmap)
        })
    } else {
        console.info("Bot Demo", `onScan: ${ScanStatus[status]}(${status})`)
    }
})

bot.on("login", async (user: Contact) => {
    console.info(`${user.name()} login!`)
})

bot.on("message", async (msg: Message) => {
    console.log("接收到消息", msg.text())
})

bot.start()
```