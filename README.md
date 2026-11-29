# 圣诞心愿工坊

手机优先的电子圣诞贺卡网站。用户可以切换背景氛围、添加并调整装饰、填写祝福文字，然后直接进入由黑场渐亮的完整贺卡，观看圣诞树发光、飘雪并播放免费圣诞音乐。

## 在线地址

https://kenian525.github.io/christmas-card/

## 本地预览

Windows 下双击 `start-preview.cmd`，会自动打开：

```text
http://127.0.0.1:4180/
```

也可以在此目录运行：

```bash
node serve.js
```

直接双击 `index.html` 时，编辑、预览、音乐和分享均可工作，但部分浏览器会因本地文件安全限制阻止 PNG 导出。建议使用上面的本地服务器或正式部署地址。

## 当前功能

- 三种背景氛围：暖纸晨光、松林暮色、莓果夜色。
- 11 个圣诞装饰，每一种都可以重复添加多个实例，并可独立拖动、缩放、旋转和删除。
- 文字和装饰都可放在贺卡任意位置，包括卡片底部与边缘。
- 选中文字或装饰后，旋转、缩放和删除操作点会直接出现在对象旁边。
- 单段卡面祝福文字实时编辑，文字可像装饰一样拖动、缩放和旋转。
- 卡面中文使用“莲生灵光体”2.2.14，英文继续使用手写字体。
- 卡面文字无额外文字底框。
- 文字支持居中/左对齐，以及深红、松绿、暖金三种颜色。
- 文字图层固定在全部装饰之上。
- 编辑内容自动保存在当前浏览器。
- 点击预览后直接显示完整贺卡，由全屏黑场渐亮到卡片和树光。
- 预览时会自动启用树光和雪花，并播放 Pixabay 免费曲目 `Uplifting Christmas`。
- 保存为 900 × 1200 PNG。
- 将完整贺卡配置编码到 URL，可在新设备还原相同贺卡。
- 支持 `prefers-reduced-motion`。

## 分享说明

点击“分享贺卡”会优先调用系统分享面板，否则复制带配置参数的链接。要发给别人，需要先把整个 `christmas-card` 文件夹部署到任意静态网站平台，例如：

- Vercel
- Netlify
- Cloudflare Pages
- GitHub Pages
- 自己的静态 Web 服务器

部署时不需要构建命令，直接发布当前目录即可。

## 素材与音乐

- `assets/backgrounds/tree-card.jpg`：压缩后的贺卡背景，约 108KB。
- `assets/backgrounds/tree-mask.png`：用于圣诞树发光效果的透明遮罩。
- `assets/elements/`：11 个透明装饰，原始 14MB 素材已压缩至约 2.3MB。
- `assets/fonts/LianshengLingguangti-2.2.14-Variable.woff2`：莲生灵光体 2.2.14 可变字体，采用 Arphic Public License，可用于个人和商业项目。字体介绍来源：[猫啃网](https://www.maoken.com/freefonts/31627.html)。
- `assets/fonts/Liansheng-licenses/`：莲生灵光体随附的完整授权与上游声明。
- `assets/audio/uplifting-christmas.mp3`：Loka_music 创作的 *Uplifting Christmas*，采用 Pixabay Content License；来源与授权说明见 `assets/audio/README.md`。

## 文件结构

```text
christmas-card/
├─ index.html
├─ styles.css
├─ app.js
├─ serve.js
├─ start-preview.cmd
└─ assets/
   ├─ backgrounds/
   │  ├─ tree-card.jpg
   │  └─ tree-mask.png
   ├─ fonts/
   │  ├─ LianshengLingguangti-2.2.14-Variable.woff2
   │  ├─ liansheng-full.css
   │  ├─ MODIFICATIONS-Liansheng.txt
   │  └─ Liansheng-licenses/
   └─ elements/
      └─ 11 个 PNG 装饰
```
