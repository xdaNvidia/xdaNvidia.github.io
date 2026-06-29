# public-site —— 我的公开分享站（GitHub Pages）

一个纯静态站点：把 HTML 分享页放进来，推到 GitHub，就能用一个公开链接分享给所有人。**无需服务器、免费、带版本历史。**

```
public-site/
├─ index.html                  # 落地页（分享列表）
├─ web-speedrun.html           # 示例分享：网页速通
├─ dexterous-hand-toolbox.html # 示例分享：工具箱
├─ .nojekyll                   # 让 GitHub Pages 原样发布静态文件
└─ README.md
```

---

## 一次性发布（推荐用 GitHub CLI，全程不碰明文 token）

> ⚠️ 不要把 token 写进任何命令或 remote 地址——那会让它明文留在磁盘上。下面用浏览器登录，安全。

```bash
# 0) 在你自己的 Mac 终端进入本文件夹，初始化仓库
cd "/Users/xda/Documents/Claude/Projects/Code Architect/public-site"
rm -rf .git                       # 清掉占位用的不完整 .git（若存在），从干净状态开始
git init -b main
git add -A
git commit -m "Initial site: landing page + shares"

# 1) 装 GitHub CLI（装过可跳过）
brew install gh

# 2) 浏览器登录（弹出网页授权，不用粘贴 token）
gh auth login          # 选 GitHub.com → HTTPS → Login with a web browser

# 3) 建仓库并推上去（仓库名用 你的用户名.github.io，URL 最干净）
gh repo create <你的用户名>.github.io --public --source=. --remote=origin --push
```

### 开启 Pages
推完后到仓库网页：**Settings → Pages → Source 选 "Deploy from a branch" → 分支 main、目录 /(root) → Save。**
等一两分钟，你的站点就在：

```
https://<你的用户名>.github.io/
```

各分享页的链接就是 `https://<你的用户名>.github.io/web-speedrun.html` 这种，直接发给任何人都能打开。

---

## 不想用 gh？两种替代

**A. 网页上传（零命令行）**：在 github.com 新建一个 public 仓库 → "Add file → Upload files" → 把本文件夹里的文件拖进去 → Commit → 再按上面开启 Pages。

**B. 普通 git 推送**：先在 github.com 建空仓库，然后
```bash
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```
首次推送 git 会弹出登录（密码处填一个 PAT）。token 由系统钥匙串保存，**不会写进仓库文件**——这点和把 token 拼进 URL 有本质区别。

---

## 以后加一条新分享

1. 把新的 `.html` 文件放进本文件夹。
2. 打开 `index.html`，复制一个 `<a class="card">…</a>` 卡片块，改 `href`、标题、描述。
3. 提交并推送：
   ```bash
   git add -A && git commit -m "add: 新分享标题" && git push
   ```
几十秒后线上自动更新。这就是它替代「PPT 当附件发来发去」的地方——链接永远是同一个，内容随时更新，还能回溯历史版本。
