# 变更说明

- 仓库：`SSYin-yg/muxmultitool-win-build`（源码补丁链，上游 `Jogai/MuxMultiTool`）
- 版本：`MuxMultiTool_0.3.0_x64-setup.exe`
- 最新构建：GitHub Actions `workflow_dispatch` run `52563760035`，`main @ 9dcbb98`
- 交付文件：`MuxMultiTool_0.3.0_x64-setup.exe`（64,188,298 字节）
- SHA256：`e77fc26f519e492cbdb97b8dc32205753fadfc62780de6abcc90bf9a19bba759`
- 状态：安装包已构建并交付试用，尚未发布 GitHub Release

## 一、本次改动总览

### 1. 存档可靠性与失败反馈
- 保存改为原子写入，仅在写入成功后才记录源文件 stamp；写失败不会误标「已保存」，本地编辑状态保留
- 读取到损坏 JSON 或未知版本时，将原文件改名保留为 `*.bad` 后新建空白项目，不覆盖/丢失原始数据
- 载入时校验片段时间：非有限时间、负起点、`end <= start` 的片段自动丢弃
- 按源文件名哈希定位存档，冲突时改用空闲文件名，不覆盖他人项目
- 区分「项目加载失败 / 项目保存失败」提示，提供「重试」与「新建空白项目」；源文件缺失、变更显示醒目警告条；状态区使用 `aria-live`

### 2. 导出入口与导出选项
- 右上角「导出」按钮：位于切片页头栏右侧，横竖屏布局共用，`shrink-0` + `flex-wrap` 适配窄屏，不遮挡路径、状态与工具栏
- 所有导出配置移入「导出设置」二级弹窗（`CutExportDialog`），逐项独立可选：
  - 导出范围：保留片段 / 移除片段，并显示片段数量与总时长
  - 筛选条件：沿用当前筛选条件；关闭则导出完整源文件
  - 文件格式：多个独立文件 / 合并为一个文件，并提示容器扩展名
  - 命名字段：`{n}` / `{start}` / `{end}` 点击插入到文件名光标处
  - 文件名与文件夹选择、切片方式（关键帧 / 普通 / 智能）、方案预览
- 导出后端仍为 `PlanCut` / `SubmitJob`，导出能力未增减；**未对任务进行缓存处理**，AI 分析与导出每次重算，不缓存、不复用历史结果

### 3. 导出流程修复
- 问题：上一版页头导出按钮 `:disabled="!canSubmit"` 依赖 `PlanCut` 方案结果；大文件或 UNC 共享盘上 `PlanCut` 探测与关键帧读取耗时较长（后端超时上限 600 秒），方案未返回或校验报错时按钮整体禁用，无法打开设置弹窗、也无法修改输出文件名，形成死锁
- 修复：
  - 页头「导出」按钮只依赖 `fileId`，有文件即可打开设置弹窗
  - 弹窗内提交按钮仅依赖 `canExport(exportState, output) && !submitting`，由后端 `SubmitJob → cut_spec` 做权威校验
  - 提交失败在弹窗内显示具体错误（如目标文件已存在），修改后可再次提交
  - 提交成功自动关闭弹窗，主界面显示「切片已加入队列」与「在任务中查看进度」链接，结果文件在「任务」页查看

### 4. 横竖屏独立布局与方向适配
- 横屏：保持原有宽幅堆叠显示与边距不变
- 竖屏：按剪映风格 NLE 布局重排——左侧预览舞台（走带条固定其底部）、右侧紧凑编辑工具栏/AI 剪辑/片段表、底部全宽时间线；四周留安全距离（`p-3 / sm:p-4`、`gap-3`、圆角边框），弹窗距视口边缘留 `2rem`
- `PlayerView` 新增 `editorLayout`、`editor-middle` 插槽与 `orientationChange` 事件，舞台 `object-contain` 居中，不裁切、不拉伸
- 竖屏判定以流报告 `width/height` 为主，并增加视频元数据 `orientationChange` 兜底；切换文件或视频方向时重置并正确生效
- 窄屏/矮窗下竖屏布局自动改为预览在上、工具栏与片段表在下（侧栏限高可滚动），时间线高度 `clamp(9rem, 22dvh, 15rem)`，避免控件遮挡与按钮挤压

### 5. 预览播放故障修复
- 问题：竖屏视频打开后黑屏并报 `networkError/manifestLoadError`，与文件大小（3G 以内）无关
- 根因：流报告未返回时先按横屏布局挂载播放器并启动后端 HLS 预览会话，识别为竖屏后切到 NLE 布局；旧组件卸载时异步 `StopPreview` 误杀新布局复用的同一会话，导致 `index.m3u8` 返回 404
- 修复：横屏播放器等流报告加载完成后再挂载；`usePreviewSession` 按 `mediaId` 引用计数并延迟 500ms 停止；`PlayerView` 对 `manifestLoadError` 自动重启预览最多 2 次

### 6. 界面自适应
- 壳层网格、文件树侧栏、时间轴、设置面板、cut 页双栏补齐 `min-w-0` 与溢出处理
- 不同窗口尺寸与分辨率下避免错位、遮挡、裁切、溢出；片段表支持横向滚动

## 二、修改范围

### 新增补丁（按 `build-win.yml` 应用顺序）
| 补丁 | 说明 |
| --- | --- |
| `project-store-resilience.patch` | 存档原子写、损坏 `*.bad` 保留、校验与哈希冲突处理 |
| `project-save-feedback.patch` | 加载/保存错误区分、重试与新建空白项目 |
| `ui-responsive-layout.patch` | 壳层与面板 `min-w-0` 自适应 |
| `player-orientation-layouts.patch` | 播放器横竖屏独立布局 |
| `cut-page-feedback-layout.patch` | 状态横幅、重试按钮、表格横向滚动 |
| `cut-page-portrait-nle.patch` | 竖屏 NLE 布局与 `editorLayout` 舞台 |
| `cut-export-options-header.patch` | 导出按钮置顶右上与分项导出配置 |
| `preview-session-race.patch` | HLS 预览会话竞态与自动恢复 |
| `cut-preview-left-export-dialog.patch` | 竖屏预览左置、导出二级弹窗、四周安全边距 |
| `export-flow-orientation-fix.patch` | 导出入口与方案解耦、方向识别兜底、窄屏适配 |

### 涉及源码与配置
- `web/src/pages/cut.vue`：横竖屏两套布局、导出入口与提交链路、方向识别、状态反馈
- `web/src/features/cut/components/CutExportDialog.vue`：导出设置二级弹窗与错误展示
- `web/src/features/cut/components/CutSettings.vue`：导出选项分项控件
- `web/src/features/player/components/PlayerView.vue`：`editorLayout`、方向事件、错误自动恢复
- `web/src/features/player/composables/usePreviewSession.ts`：会话引用计数与延迟停止
- `web/src/features/cut/composables/useCutProject.ts`、`useCutPlan.ts`、`web/src/core/components/ShellLayout.vue` 等：存档、方案与自适应
- `web/locales/en.json`、`zh-CN.json`：中英文案
- `.github/workflows/build-win.yml`：按顺序 `git apply` 全部 19 个构建阶段补丁

### 补丁基线约定
新增补丁均相对「前序补丁全部应用后」的基线生成增量 `git diff`，在干净上游检出上按序 `git apply` 全链验证通过。

## 三、验证要点

### 已完成的构建验证
- 19 个构建阶段补丁在干净上游 `git apply` 全链通过
- 中英文案 JSON 格式与键一致性校验通过
- GitHub Actions run `52563760035` 构建成功，安装包 PE 头有效，SHA256 已核对
- 构建过程中曾出现 `usePreviewSession` 引用未导出方法、以及 `PlayerView` 重复 `defineEmits` 两处编译错误，均已修复并重新构建成功

### 建议的实测清单
1. 覆盖安装后打开竖屏视频：预览在左、比例正常、走带条与时间线不遮挡；切换横屏视频应恢复原横屏布局；缩窄/压低窗口时控件不挤压、不贴边
2. 打开竖屏视频确认不再出现 `networkError/manifestLoadError` 黑屏
3. 不添加任何片段直接点右上角「导出」：弹窗应立即可打开；添加片段（或关闭「沿用当前筛选条件」导出完整源文件）后即可提交
4. 将输出文件名设为已存在文件：弹窗内应显示具体错误；修改文件名后再次提交，成功后主界面出现任务链接，在「任务」页可看到完成状态与生成的结果文件
5. 存档测试：正常保存/重新打开、损坏项目文件改名 `*.bad` 保留、源文件缺失或变更警告、保存失败重试

## 四、注意事项
- **未对任务进行缓存处理**：AI 分析、导出等任务每次执行都重新计算，不缓存、不复用历史结果。
- 安装包未签名，首次运行可能出现 Windows SmartScreen 提示，请选择「更多信息 → 仍要运行」。
- 本次仅提交变更说明文档；GitHub Release 待用户确认「可以发行」后再按本说明起草发布。
