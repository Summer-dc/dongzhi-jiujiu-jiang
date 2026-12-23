冬枝啾啾姜 · 个人主页（液态玻璃主题）
========================================

一、这个包里有什么
  index.html                    主页（样式、脚本、歌词都内嵌在这一个文件里）
  assets/bg-girl.webp           首屏雪夜背景（桌面）
  assets/bg-girl-mobile.webp    首屏背景（手机）
  assets/avatar.jpg             头像 / favicon
  assets/c1–c6.jpg              旧版封面（页面已改用 assets/covers/，可自行删除）
  assets/covers/c01–c23.jpg     23 首歌的封面
  assets/audio/a01–a23.m4a      23 首音频（约 42MB）
  assets/vendor/fontawesome/    本地 Font Awesome（图标不再依赖 CDN）
  assets/og-cover.jpg           1200×630 分享图（og:image / twitter:image）
  assets/album/2026/moment-*.jpg  相册里的九张照片（2026）
  assets/album/manifest.json    相册清单（真实照片；有上传照片时演示封面自动隐藏）
  robots.txt / sitemap.xml      搜索引擎配置

  页面主要资源都在本地：字体走系统字体，图标走本地 Font Awesome。
  音频优先从 assets/audio/ 读取，只有本地加载失败时才尝试 jsDelivr 备用线路。

二、本地看
  必须在“本地服务器”下打开，直接双击 index.html 会被浏览器的跨域策略拦住音频。
  macOS / Linux 终端进入本文件夹后执行：

      python3 -m http.server 8787

  再访问 http://127.0.0.1:8787/index.html
  （Windows 用 python -m http.server 8787，同理）

三、放到网上（推荐 GitHub Pages）
  1. 把本文件夹里的内容全部上传到仓库根目录
     （index.html 在根目录，assets 文件夹和它同级）
  2. 仓库 Settings → Pages → Source 选 Deploy from a branch
     → 分支 main、目录 / (root) → Save
  3. 等一两分钟，访问 https://<你的用户名>.github.io/<仓库名>/

  维护 index.html 时别忘了 assets/vendor/ 也要在仓库里，否则图标会回退到 CDN。
  其它等价方案：Netlify、Vercel、Cloudflare Pages、自己的服务器 / NAS。

四、维护说明
  · 加歌：
      1. 音频转成 .m4a 放进 assets/audio/，文件名按顺序 aNN.m4a（NN 两位数）
      2. 在 index.html 的 TRACKS 数组末尾加一行 {t:'歌名', a:'歌手'}
      3. 在 LYRICS 数组末尾加一组歌词；没有歌词就放一个空数组 []
      4. 把封面放到 assets/covers/cNN.jpg
    audioName() 会按序号自动拼出文件名（a01.m4a、a23.m4a…）。
    曲目、封面、歌词、统计数字都靠同一份数组，数量要一致。
  · 相册管理员模式：
      打开 https://<你的域名>/?admin=1 ，才会出现“相册连接 / 上传照片”。
      点“相册连接”，填写一个只授权本仓库、Contents 读写、带过期时间的
      GitHub Fine-grained Token。Token 只保存在当前标签页的会话里，关闭即清除。
      照片会在本机压缩后逐张提交到 assets/album/，并写入 manifest.json。
      manifest 里的 src 必须写成 assets/album/...（相对仓库根目录）才能显示。
      现在相册已有九张真实照片（2026 年）；只要清单里有照片，页面里的
      “演示封面”就不会再出现。GitHub Pages 通常 1 分钟左右更新。
  · 站内搜索覆盖六个板块的正文、23 首歌曲和 3 条动态。
    搜索索引在每次打开搜索框时重建；相册内部还有独立的照片搜索。
  · 标题、描述、canonical、og:image 等都在 index.html 的 <head> 里。
    换了域名或仓库地址，记得同步修改这些绝对 URL 和 sitemap.xml。
  · 页脚版权写的是“© 2026 冬枝啾啾姜”，站点名在 <title> 和导航栏 brand 处。

五、版权说明
  本站为非官方个人粉丝向站点，与相关艺人及其团队无关。
  音乐、封面与歌词版权归原权利方所有，仅供个人学习与欣赏。
  如权利人认为内容不当，请联系 tianfeiggy@gmail.com，会尽快处理。
  不要把 GitHub Token 写进代码、截图或公开聊天里。
