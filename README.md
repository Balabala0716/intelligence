# Intelligence · 智审

一个纯静态、零依赖的前端小站：**登录页** + **个人主页**，不需要后端、不需要构建，直接丢到 GitHub Pages 就能跑。

在线地址：https://balabala0716.github.io/intelligence/

---

## 页面构成

| 页面 | 文件 | 说明 |
| --- | --- | --- |
| 登录 / 注册 / 找回密码 | `index.html` | 三个视图用 hash 路由切换：`#/login`、`#/register`、`#/forgot` |
| 个人主页 | `profile.html` | 头像、用户名、ID、个性签名、可换背景，以及审查历史等入口 |
| 仓库说明 | `README.md` | 就是本文件，不参与网站运行 |

## 两个页面怎么联动

登录成功后，登录页把用户名和手机号写进浏览器本地存储：

```js
localStorage.setItem('intelligence_user', JSON.stringify({ username, phone }));
```

个人主页启动时（以及从其他标签页切回来时）读取这个键，把标题换成登录时填的用户名，把 `ID ·` 后面换成登录时填的手机号：

```js
var raw = localStorage.getItem('intelligence_user');
var o = JSON.parse(raw);   // { username: '张三', phone: '13800000000' }
```

因此：

- **登录成功不会自动跳转**，用户自己访问 `profile.html` 时才显示自己的信息。
- 两个文件必须放在**同一仓库、同一域名下**（`*.github.io` 是同一个源）；分到不同仓库就读不到。
- 登录页写入的用户名优先级最高，个人主页里手动改的名字会在下次读取时被覆盖。
- **密码不落地**，只保存了用户名和手机号。

## 本地数据一览

所有数据都在浏览器 `localStorage`，换设备、换浏览器、清理浏览器数据都会丢失，不同步。

| 键名 | 写入方 | 内容 |
| --- | --- | --- |
| `intelligence_user` | 登录页 | `{ username, phone }` |
| `ph_name_v1` | 个人主页 | 手动修改过的用户名 |
| `ph_sign_v1` | 个人主页 | 个性签名 |
| `ph_bg_v1` | 个人主页 | 自定义背景图（data URL） |
| `ph_avatar_v1` | 个人主页 | 自定义头像（data URL） |
| `ph_folders_v1` | 个人主页 | 审查历史的文件夹与报告 |
| `ph_disabled_v1` | 个人主页 | 注销账号标记 |

## 部署到 GitHub Pages

1. 把 `index.html`、`profile.html` 上传到仓库根目录（`Add file → Upload files`）。
2. 仓库 `Settings → Pages`：Source 选 `Deploy from a branch`，Branch 选 `main`、目录选 `/ (root)`，保存。
3. 等 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/`。

更新文件后同样要等部署完成；若页面没变，用 `Ctrl + F5` 强制刷新或开无痕窗口，避免看到缓存。

## 本地预览

双击 `index.html` 即可。两个页面用相对路径互相引用，放到任何静态托管（Vercel、Netlify、nginx）都不用改代码。

## 想改内容看这里

| 想改什么 | 位置 |
| --- | --- |
| 站点名称 / 副标题 | `index.html` 里 `.brand` 下的 `<h1>` 和 `<p>` |
| 主题配色 | `index.html` 的 `:root` 变量（`--navy` / `--mid` / `--light` 等） |
| 登录成功提示语 | `index.html` 里登录提交处的 `alert(...)` |
| 登录信息存储键名 | 搜索 `intelligence_user`，两个文件要一起改 |
| 个人主页默认头像 / 用户名 | `profile.html` 里 `<svg id="avatarSvg">` 与 `<h1 class="uname">` |
| 个人主页功能入口 | `profile.html` 里 `#view-home` 下的 `.menu` 区域 |

## 已知限制

- 这是**纯前端演示**：没有真实账号体系，登录、注册、找回密码都不校验后端，验证码是本地生成的假码。
- 密码不加密也不保存，任何真实业务请勿直接照搬这套逻辑。
- 无痕模式下关闭窗口即清空数据。
- 兼容现代 Chrome / Edge / Safari / Firefox，不支持 IE。
