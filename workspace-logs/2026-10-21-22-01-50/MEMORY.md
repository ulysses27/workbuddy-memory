# MEMORY.md — 项目长期约定

## Remotion 运行规则（WorkBuddy 环境）
> 2026-10-21 确立，做 Remotion 视频项目时默认遵守。

### 基础运行
- 渲染前台执行，不用后台任务。
- WebGL/Three.js 本地渲染优先 `--gl=angle`。
- SVG / MusicXML 等结构化素材直接解析文件，不要仅为取几何坐标启动浏览器。

### 环境兼容性排查
- 出现 `bundle.js ENOENT` / `The bundler completed without emitting bundle.js`：先查 Bundle 是否生成 JS，再排查 WorkBuddy 注入的 `NODE_OPTIONS` 是否冲突——勿直接归因为沙箱权限。
- 确认 `NODE_OPTIONS` 与 Remotion 构建冲突时，仅对本次命令临时清除（不改全局环境变量）。
- Chrome Headless Shell 缺失/版本不符/下载失败：按 Remotion 官方方式单独处理，勿与 Bundle 故障混淆。
- 环境问题与动画代码问题分开判断；勿为环境问题盲目重构动画、重装依赖或反复无效 workaround。

### 备用渲染方案
- WorkBuddy 内仍无法渲染时：停止重复排查，提供当前 OS 可直接在本机终端执行的完整命令（项目路径 + Composition + 输出路径 + 必要参数）。
- 手动渲染完成后，再读产物做 QA、修改与后续制作。
