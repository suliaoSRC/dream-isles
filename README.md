# 梦里有别 · 分层像素重制版

[在线游玩](https://suliaosrc.github.io/dream-isles/)

下载 `index.html`，双击即可离线玩。需要支持 Canvas 2D 和 JavaScript 的现代浏览器。页面内含场景、字体和声音程序，游戏期间无外部请求。浏览器按站点分别保存进度，旧版同一网址的进度继续有效。

首页可拖动鲸背书阁或切换预览，点景名进关。十二景均可直接选，原八景完成有回顾，十二景集齐后有总览。点击两幅画面中的任一处不同，消失后的空位也能点。拖动环绕，滚轮或双指缩放，Shift 加拖动或双指平移。试试正、右、背、左四个观察方向。连续三次提示会给出区域、转向、短暂标出目标。点进度可回顾已发现物件。

方向键转动，R 复位，H 提示，B 切换双屏和单幅，M 切换声音。赏景中可拆层、调光、重演、自动环绕、净屏及保存 PNG。重玩会清空本景的寻找进度。

## 技术与源码

本版沿用用户提供的 WhalePost 的 sprite stacking 技术，适配其 stack.js、sky.js、云层和像素字体。十二座场景重新以 Python 建造，按高度打包成 PNG 切片。浏览器解码表面体素，用矩阵变换、投影覆盖表、深度缓冲和对象编号完成合成及拾取。双屏共享底景、环境与时钟。保留旧版关卡文案、差异编号、存档兼容和 Web Audio 配乐。无需 Three.js 或 WebGL。

发布仓库的 index.html 已内嵌全部运行资源及许可。完整开发包包含 src、art、checks、build.py 和差异核对表。进入开发包目录，安装 Python 3.11+ 及 numpy、Pillow、scipy、playwright，运行 `python -m playwright install chromium`，随后执行 `python build.py`。重新生成场景用 `python src/draw.py`，单独生成某一关可在末尾加关卡数字。执行 `python checks/verify.py` 和 `python checks/gestures.py` 进行验收。`python checks/view.py 1` 生成第一景四向对照并刷新对应素材。
