# 项目最终状态（2026-11-28 归档）

**这个项目已停止维护。`v0.2.4` 是终版。**

---

## 1. 停止原因

你好，我是项目负责人本人。这个项目的初衷是为了喜欢用PDF和docx文档上课的老师提供一个能跟着页面走的批注功能。然而，我的起始点就偏了。经过我深思熟虑，我意识到整个项目只专注于WPS的联动，作为一款插件插件并不实用，且技术上实现流畅的联动也是不容易的。如果你也有相关需求，你当然可以开发分支项目，亦或是选择智教社区更受欢迎、更优质的PDF批注软件。
除了这个问题，更重要的是我，作为项目的总负责人，由于个人时间、精力不足及技术能力的局限性，难以支撑我很好的把这个项目做好。所以最终我决定不再开发和维护这个项目。


## 2. 终版是什么

| 项 | 值 |
| --- | --- |
| 版本 | `v0.2.4`（tag `v0.2.4`，commit `9cd5285`） |
| 安装包 | `WpsInkSync.icpx`，48,830 B |
| SHA256 | `c42bc40df88e80ee2b3ad0b97d3d12be2915a67d4de2bb0f768fb58ba58c1c79` |
| 仓库内同一份 | `WpsInkSync/icpx/WpsInkSync.icpx`（已校验一致） |
| 插件市场 | 索引 PR 已合并；条目保留，描述里标注「停止维护」 |
| 开发环境 | Windows 11、ICC CE（插件 SDK `1.8.0.8-g90c1bad8f3`）、WPS Office |
| 实测过的屏 | 本机 1920×1080 @120 dpi（125%）、希沃一体机 288 dpi |

## 3. 它能做什么 / 不能做什么

能做：

- WPS 里打开 **.docx/.doc 或 .pdf** 时，在 ICC 浮动工具栏加一排按钮：`跟随` / `上1` / `下1` / `上6` / `下6`；
  按一下让 WPS 滚 N 格，同时把画布上的批注笔迹按同样的屏幕物理像素平移。
- 只跟**插件自己发的滚动**：鼠标滚轮、手型拖动、拖滚动条一律不动笔迹。
- docx 用 WPS COM 读正文屏幕坐标，PDF 用 UIA 读滚动条数值；截图匹配只作为拿不到标尺的旧版 WPS 的兜底。
- 热键：`Ctrl+Alt+↑/↓` 1 格、`Ctrl+Alt+PgUp/PgDn` 6 格、`Ctrl+Alt+R` 归位、`Ctrl+Alt+F` 跟随开关、
  `Ctrl+Alt+K` 打样、`Ctrl+Alt+M` 标记、`Ctrl+Alt+D` 调试控件开关。

不能做 / 不保证：

- 不跟 Word、不跟 PPT 幻灯片放映、不跟浏览器里的 PDF。
- 只适配开发时的 ICC 与 WPS 版本。ICC 升级插件 API、或 WPS 改滚动实现后，可能直接失效。
- 没有多屏拼接、混合 DPI、远程桌面/虚拟机的系统性验证（虚拟机下曾观察到滚动行为差异）。

## 4. 性能基线（留档，便于以后对照）

v0.2.x 开发后期实测：

- docx：6 格 236–325 ms，单格 23–35 ms
- PDF：6 格 379–401 ms
- 希沃一体机 288 dpi：1 格 196–318 ms，6 格 635–740 ms

> README 里写的「docx 6 格约 830 ms」是 v0.1 阶段的旧数据，之后优化掉了大部分等待。

## 5. 想接手：代码从哪读起

```
WpsInkSync/
  WpsInkSyncPlugin.cs   ← 入口。工具栏项、设置页、热键、显示策略（约 970 行）
  WpsFollower.cs        ← 核心。PressAsync 主循环、三把尺子、逐拍结算与补差（约 1470 行）
  WpsScroll.cs          ← 发滚动（docx 走 COM 快通道 SendComFast）
  WpsDocPos.cs          ← docx 标尺：WPS COM 取正文屏幕坐标
  WpsPdfPos.cs          ← PDF 标尺：UIA 读滚动条
  WpsDispatch.cs        ← 在线程里找 WPS 的窗口/COM 对象
  WheelTrigger.cs       ← 区分"我们发的滚动"和"人手滚的"
  InkShift.cs           ← 墨迹平移
  manifest.json         ← 插件清单，Id 必须等于目录名 com.yg.wpsinksync
```

`tools/ScrollProbe/` 里的 `Capture.cs` 与 `Units.cs` 不以独立项目存在，而是被 csproj `Link` 进插件编译。

一条数据流：`WpsFollower.PressAsync(格数, 方向)` → 立尺子（COM / UIA / 截图兜底）→ 乐观平移墨迹 →
`WpsScroll.Send` → 逐拍结算实测位移 → `CorrectionDip` 补差。

**铁律**：测量侧一律屏幕**物理像素**，墨迹侧一律 **DIP**，换算只许走 `tools/ScrollProbe/Units.cs`。
破这条就会出现"在某些缩放比例下差一点点"的玄学 bug。

构建与部署：

```powershell
dotnet build WpsInkSync/WpsInkSync.csproj -c Release -v m
# 部署：先退出 ICC，再把下面 4 个文件拷进 <ICC 安装目录>\Plugins\com.yg.wpsinksync\
#   manifest.json  WpsInkSync.dll  WpsInkSync.deps.json  WpsInkSync.runtimeconfig.json
```

日志：`<ICC 安装目录>\PluginLogs\com.yg.wpsinksync\yyyy-MM-dd.log`（始终开着，是排查的唯一手段）。

## 6. 已经踩过的坑（别重复踩）

1. **插件窗口会继承 ICC 的全局 Window 样式**。ICC 的 Window 模板里有 36 DIP 标题条区域，插件 `new Window()` 建出来的窗口
   客户区是 72×196 DIP，内容却只被排成 72×160 DIP、从 y=36 开始，导致"看到的位置"和"点得中的位置"一起错位。
   解法：建窗时给一个空样式 `Style = new Style(typeof(Window))` 绕开隐式样式。
2. **`WS_EX_NOACTIVATE` 单打拦不住抢焦点**。必须在 `HwndSource` 钩子里拦 `WM_MOUSEACTIVATE(0x21)`、
   返回 `MA_NOACTIVATE(3)`，否则点一下插件按钮，前台就从 ICC 跳走，老师得再点回画布。
3. **分层窗按像素 alpha 命中，透明区域真的穿透**。这既是好消息（圆角卡片、按钮间隙不会挡笔），
   也意味着"看不到的地方也点不到"——布局算错就会凭空出现死区。
4. **docx ↔ PDF 切标签后 docx 侧滚动会僵死**。WPS 自身问题，重启 WPS 恢复，插件侧无法修。
5. **滚到页首/页尾偶发约 1.1 s 的等待**。WPS 到边界后滚动请求没有回执，靠超时兜底。
6. **截图兜底路径不能当主路**。截图匹配在 288 dpi 下误判率高，只留给拿不到 COM/UIA 标尺的旧版 WPS。
7. **本机直连 github.com 会超时，走 api.github.com 正常**（发包/查 release 时踩过）。
8. **Release 构建会自动重新打包 `WpsInkSync/icpx/WpsInkSync.icpx`**（csproj 里 `<CreateIcpx>true</CreateIcpx>`），
   所以仓库里那份与 Release 资产逐字节相同只是"上次构建时"的状态。改了代码再构建，它就会变；
   想保持与 `v0.2.4` 一致，构建后要 `git checkout -- WpsInkSync/icpx/WpsInkSync.icpx`。

## 7. 没做完的部分（如果以后有人重启这个项目）

2026-10-30 曾规划过一版"大改"，需求已冻结在 [req-2026-10-30-side-buttons.md](req-2026-10-30-side-buttons.md)，
但只做到可行性探针就停了。现状：

- 需求：屏幕左右两侧各一组翻页按钮（图标复用工具栏图标），外加整页重写设置页
  （总开关「启用插件」/ 工具栏按钮设置 / 两侧按钮设置 / 调试），并拆掉"关掉显示就停掉跟随"的旧耦合。
- 探针结论：三项**全部通过**——① 自建置顶小窗能稳定盖在 ICC 画布之上；② 真实点击命中按钮且 `激活次数=0`、前台不变；
  ③ 按物理像素贴边定位，请求值与 `GetWindowRect` 逐位一致。附带发现上面第 1、2、3 条坑。
- 还没验证的：触控笔点按是否同样不抢焦点、ICC 全屏白板/工具栏折叠/非前台时的层级稳定性、288 dpi 下贴边精度。
- 探针代码已随本次归档删除；需求文档第 12 节保留了完整实测结论，重启时可照着重写。

## 8. 使用者须知

- 想装：把 `WpsInkSync.icpx`（或 Release 里的 4 个文件）放进 ICC 的 `Plugins\com.yg.wpsinksync\`，重启 ICC。
- 想卸：删掉整个 `Plugins\com.yg.wpsinksync\` 目录即可，插件不写系统级注册表。
  可顺手删 `PluginLogs\com.yg.wpsinksync\`。
- 设置存在 `Plugins\com.yg.wpsinksync\settings.ini`（键名 `com.yg.wpsinksync.*`），删目录即恢复默认。
- 出问题先看日志；本项目已无人处理 issue，见谅。

## 9. 相关链接

- 仓库：<https://github.com/chuyue136/WPSfollow>
- Release：<https://github.com/chuyue136/WPSfollow/releases/tag/v0.2.4>
- 更新日志（含全部修复指纹与实测数据）：[../CHANGELOG.md](../CHANGELOG.md)
- 交接文档（开发期）：[handoff-2026-10-30.md](handoff-2026-10-30.md)
- 未完成需求与探针结论：[req-2026-10-30-side-buttons.md](req-2026-10-30-side-buttons.md)
