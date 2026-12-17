# 小寻隐私政策网站

这是一个纯静态中文隐私政策网站，无需构建、无需数据库，也不需要后端。

## 文件

- `index.html`：网站首页，引用 `styles.css` 和 `assets/xiaoxun-icon.png`
- `styles.css`：页面样式，包含桌面端、手机端和打印样式
- `assets/xiaoxun-icon.png`：小寻应用图标
- `robots.txt`：允许搜索引擎收录
- `xiaoxun-privacy-policy.html`：单文件版本，CSS 和图标已内嵌，适合只支持上传一个 HTML 文件的平台

## 本地预览

在 `privacy-site` 目录执行：

```bash
python -m http.server 8855
```

然后访问：

```text
http://127.0.0.1:8855/
```

当前已启动本地预览：

```text
http://127.0.0.1:8855/
```

> `127.0.0.1` 只能在本机访问，不能作为华为应用市场的隐私政策链接。

## 发布到公网

把整个 `privacy-site` 目录上传到任意支持 HTTPS 的静态网站托管服务，确保根目录有 `index.html`。

可选方式：

1. **GitHub Pages**：新建仓库，上传目录内全部文件，在仓库 Settings → Pages 中开启 Pages。
2. **Netlify / Cloudflare Pages**：新建静态站点，上传或连接该目录，开启 HTTPS。
3. **华为云 OBS 静态网站托管**：开启静态网站托管并配置自定义域名和 HTTPS。
4. **自己的服务器**：把目录放到网站根目录或 `https://你的域名/privacy/` 对应目录。

发布后应得到类似下面的公网地址：

```text
https://你的域名/privacy/
```

把这个公网地址填入华为应用市场 / AppGallery Connect 的“隐私政策链接”字段。

## 上架前检查

- 公网地址能直接打开，不需要登录；
- 页面显示“隐私政策”、生效日期、开发者和联系方式；
- 链接使用 HTTPS；
- 华为应用市场后台填写的隐私政策链接与公网地址一致；
- Android 和 HarmonyOS 两个平台如果分开提交，请使用同一份最新政策和对应平台的权限说明。
