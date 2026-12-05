# 员工奖金 (Staff Bonus)

记录员工每年额外奖金发放情况的网页小工具（PWA），手机、iPad、电脑都能用。

数据默认存在打开它的那台设备的浏览器里。也可以在「设置 → 用 Google 登录同步」登录，之后数据存在 Firebase（Cloud Firestore）里，多台设备看到同一份；第一次登录时可把本机数据一键上传。GitHub 上只有程序本身。

### 云端同步（Firebase）
- `index.html` 里的 `FIREBASE_CONFIG` 是 staff-bonus 这个 Firebase 项目的网页配置（公开信息，不是密码）。为 `null` 时设置里显示「云端同步还没设置好」。
- 数据位置：`users/<你的 uid>/records/<记录 id>`，每条是 `{ id, data, deleted, rev }`。
- Firebase 控制台需要：Authentication 开启 Google 登录；Authentication → 设置 → 授权网域里有 `jasonnyc2025-coder.github.io`；Firestore 规则只允许本人读写：

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/records/{rec} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

（规则里可以再加一条只允许你自己的邮箱，见 Firebase 控制台里的规则；邮箱不要写进这个公开仓库。）

## 功能
- **奖金**：按公司分块，每人每年一笔：金额、状态（已发 / 待发 / 不发）、发放日期、备注
  - 顶部汇总：合计、已发、待发、不发 / 未填
  - 银行账号默认只显示后 4 位，可显示完整号码、一键复制
  - 发放日期可能写错时标 ⚠
  - ＋ 年份：加往前一年、新的一年或任意年份
- **工资**：每人每年一个月薪（1 月起），没填的年份沿用前一年（灰色）；显示涨了多少、每月合计、全年（月薪×12+奖金）；奖金页显示「≈ N 个月工资」
- **历年对比**：切换「奖金 / 月薪 / 年薪」，每人一行各年并排，奖金和年薪带总额，每家公司带合计
- **Excel**：直接导入现有的按公司分块的表（「2024年额外奖金」「发放日期」表头，不发写 x；工资用「2024年月薪」表头，可以在另一个分页），导出同样格式（额外奖金、工资两个分页）
- 右上角 👁 一键遮住金额和账号
- **密码锁**（设置里开启）：4 位密码，存成加盐的 PBKDF2 哈希（记录 `cfg:lock`），随数据同步，所有用同一 Google 账号登录的设备用同一个密码；打开 App 和离开超过 1 分钟后要输入；每台设备可单独开 Face ID（WebAuthn）解锁；忘记密码 = 重新用 Google 登录后设新密码

## 使用
- 地址：https://staff-bonus.web.app/ （Firebase Hosting，独立网址）
- 手机浏览器打开后「添加到主屏幕」当 App 用
- 只用本机时：换设备或清除浏览器数据会丢失，请定期「设置 → 导出 Excel」备份

## 发布
推到 `main` 后，GitHub Actions（`.github/workflows/firebase-hosting.yml`）自动发布到 Firebase Hosting；需要仓库机密 `FIREBASE_SERVICE_ACCOUNT`（staff-bonus 项目里有「Firebase Hosting Admin」角色的服务账号 JSON 密钥）。

修改后把 `sw.js` 里的 `CACHE` 版本号加 1，同时改 `index.html` 里的 `APP_VERSION`（页面底部和设置里会显示，用来确认手机上是不是新版本）。
