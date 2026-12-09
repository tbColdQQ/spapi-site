# sop-simple 官网（静态站）

给亚马逊 SP-API 开发者档案用的静态站点。纯 HTML + CSS，**没有构建步骤、没有外链字体/CDN、没有 JavaScript**，直接丢到 GitHub Pages 就能用。

```
spapi-site/
├── index.html     首页：公司身份、系统能力、安全说明、联系方式
├── privacy.html   隐私政策（含数据类别表、保留期、删除方式）
├── styles.css     全站样式
└── README.md      本文件（不要上传，或上传也无所谓）
```

## 一、上传前必须改的内容

公司名和系统名**已经填好**了：

| 位置 | 当前值 |
|---|---|
| 公司法定全称 | `Shanghai Chenguangzhi E-Commerce Co., Ltd.`<br>（页面公司区块另有一行中文：上海辰光智电子商务有限公司） |
| 公司简称（页头/页脚） | `Chenguangzhi` |
| 系统名 | `sop-simple` |

剩下 1 项需要你补：

| 查找 | 替换成 |
|---|---|
| `https://CHANGE-ME.github.io/spapi-site/` | 你的最终站点地址（`index.html` 第 9 行的 canonical） |

联系邮箱已填 `jackniu182@outlook.com`；注册地址已填 `Room 101-J, Building 6, No. 2222 Huancheng Road, Juyuan New Area, Jiading District, Shanghai, China`（中文：上海市嘉定区菊园新区环城路2222号6幢101室J）。

另外这一处务必按实际情况改，**不能随便写**：

- 「数据与安全」和隐私政策里的技术控制（加密、日志保留 12 个月、密钥 90 天轮换等）→ 改成你实际做到的，做不到的删掉。这部分是审核时唯一可能被追问的内容

> 如果只是自己公司内部用（私有开发者），内容真实性比包装重要得多。写清楚"只访问我们自己账户的数据、不对外销售"比写一堆营销话术更有用。

## 二、部署到 GitHub Pages

### 1. 建仓库

登录 GitHub → 右上角 `+` → **New repository**

- Repository name：`spapi-site`
- 可见性：**Public**（免费账户的 Pages 只支持 public 仓库）
- 不要勾 "Add a README file"
- Create repository

### 2. 上传三个文件

网页方式（最简单）：仓库页 → **Add file** → **Upload files** → 把 `index.html`、`privacy.html`、`styles.css` 拖进去 → **Commit changes**。

⚠️ 三个文件必须在**仓库根目录**，不要放进子文件夹，否则要额外配路径。

命令行方式（推荐，以后好更新）：

```powershell
cd E:\Documents\deepseek\spapi-site
git init
git add index.html privacy.html styles.css
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<你的用户名>/spapi-site.git
git push -u origin main
```

### 3. 打开 Pages

仓库 → **Settings** → 左侧 **Pages**

- **Source**：`Deploy from a branch`
- **Branch**：`main`，目录 `/ (root)`
- **Save**

等 1–2 分钟刷新，顶部会出现：

```
Your site is live at https://<你的用户名>.github.io/spapi-site/
```

### 4. 自检

用**无痕窗口**打开（避免缓存干扰），确认：

- [ ] 地址栏是 `https://`，没有证书警告
- [ ] 首页能直接看到公司名、系统名
- [ ] 点「Privacy policy」能进 privacy.html，返回链接正常
- [ ] 手机上打开排版正常（导航会收起，属正常设计）
- [ ] 两个邮箱链接点开能拉起邮件客户端

### 5.（可选，但建议）绑定自己的域名

`xxx.github.io` 完全能用，但自有域名能让"网站体现你登记的公司身份"这一条更扎实，而且以后转公共开发者不用重做。

1. 买域名（阿里云/腾讯云/Cloudflare/Namecheap 都行，`.com` 一年几十块）
2. Settings → Pages → **Custom domain** 填 `seller.你的域名.com` → Save
   （会自动在仓库生成 `CNAME` 文件，别删）
3. 到域名商加 DNS 记录：

   | 类型 | 主机记录 | 值 |
   |---|---|---|
   | CNAME | `seller` | `<你的用户名>.github.io` |

4. 等 DNS 生效（几分钟到几小时），回到 Pages 页面勾上 **Enforce HTTPS**

国内注册商买域名需要实名认证；托管在 GitHub 上**不需要 ICP 备案**。

### 6. 填进开发者档案

Seller Central → **Apps and Services** → **Develop Apps** → **View profile** → **Contact Information** → Organization website 填你最终的地址。

改档案后如果正在审核中，建议在 case 里补一句说明（网站地址已更新），避免审核员看到旧地址打不开。

## 三、日常更新

改完文件后：

```powershell
git add -A
git commit -m "Update security section"
git push
```

1 分钟内自动生效（CDN 缓存最多等 10 分钟）。不需要重新配置 Pages。

## 四、说明

- 站内所有内容都是**可验证的陈述**，没有"#1""最佳"这类宣传语，也没有暗示与亚马逊官方合作；页脚有商标声明。这样即使以后升级成公共开发者，网站这部分也不用返工。
- 隐私政策末尾写明本站不设 Cookie、不加载任何第三方资源 —— 这是真的（全站零外链），所以不需要 Cookie 同意弹窗。
