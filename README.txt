冬枝啾啾姜 · 液态玻璃个人主页  ——  独立网站包
================================================

一、这个包里有什么
  index.html          主页（单文件，样式/脚本/歌词全部内嵌）
  assets/bg-girl.webp 首屏雪夜少女背景
  assets/avatar.jpg   头像
  assets/c1–c6.jpg    专辑墙封面
  assets/audio/       22 首 AAC 音频（a01–a22.m4a，约 43MB）

  总共 31 个文件、约 40MB。页面不依赖任何外部服务，歌词、频谱、
  播放器逻辑都在 index.html 里面，断网也能正常显示和播放。


二、本地看
  必须在“本地服务器”下打开，直接双击 index.html 会被浏览器的
  跨域策略拦住音频和封面。macOS 终端进到本文件夹后执行：

      python3 -m http.server 8787

  再访问 http://127.0.0.1:8787/index.html
  （Windows 用 python -m http.server 8787，同理）


三、放到网上（推荐，别人也能访问）
  这是一套纯静态文件，任何静态托管都行，推荐 GitHub Pages：

  1. 新建一个仓库，把本文件夹里的内容全部上传到仓库根目录
     （index.html 必须在根目录，assets 文件夹和它同级）
  2. 仓库 Settings → Pages → Source 选 Deploy from a branch
     → 分支 main、目录 / (root) → Save
  3. 等一两分钟，访问 https://<你的用户名>.github.io/<仓库名>/

  其它等价方案：Netlify（把文件夹拖进 app.netlify.com 即发布）、
  Vercel、Cloudflare Pages、自己的服务器/NAS 放进网站根目录。


四、几件小事
  · 首屏头像、右侧名片头像都是 assets/avatar.jpg，想换直接替换同名文件
  · 想加歌：把音频转成 .m4a 放进 assets/audio，再在 index.html 的
    TRACKS / AUDIOS 两个数组末尾各加一行，歌词加在 LYRICS 里
  · 音频用了 64kbps AAC，40MB 里绝大部分是它；想更小可以用工具再压
  · 页脚版权是“© 2026 冬枝啾啾姜”，站点名在 <title> 和导航栏 brand 处
