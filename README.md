# plugin-coolma-wujie-react18-xyflow

Coolma 的 Wujie 微应用：节点图编辑器。**React 18 + React Flow 官方版（`@xyflow/react` 13）**，
不套 Vue 外壳，直连上游能力。

## 为什么有这一版

`plugin-coolma-hel-vue3-xyflow` 走 HEL 通道，依赖 `@xyflow/vue`；而官方主推、示例最全、
更新最快的是 React 版。节点图这类交互重的视图，能力差距最终会体现成二次开发量，所以：

- **本包是主版本**，后续新能力（对齐吸附、分组、`NodeToolbar`、`EdgeLabelRenderer`、
  自动布局、AI 增量）优先在这里实现；
- HEL 版保留为轻量通道（宿主内直接装 HEL 视图、不用 iframe），只跟随必要能力，不追平。
- 通道选择按仓库既有口径：React 走 wujie，Vue3 走 HEL。换框架不等于换通道。

两版**数据格式完全一致**（`{ schemaVersion: 1, nodes, edges }`），JSON 可以互导；
`src/flow/snap.ts`、`group.ts`、`merge.ts` 与 HEL 版是同一套算法，同图同手感。

## 已实现

- 4 类节点（开始/任务/条件/结束，按 kind 决定有没有进/出口），自定义节点组件
- 拖拽建边（React Flow 原生，手柄到手柄）、框选、缩放、MiniMap、Controls
- **对齐吸附**：拖动时贴其它节点的边/中线出参考线（阈值 6px，一条轴只出一条线），没贴到落 16px 网格；工具栏可关
- **分组容器**：选中 ≥2 个节点编组，容器可拖动 + `NodeResizer` 缩放；解组把孩子还原成绝对坐标；删容器不连带删孩子
- 撤销/重做（整图快照栈，含 `parentId/width/height`）
- 属性面板（改名、改类型）、JSON 导入/导出、清空、适应视图
- **追加导入**：导入时把草稿并到现有图右侧，id 撞了改名并重映射边，重复连线丢弃（与 HEL 版 `mergeDoc` 同规则）
- 草稿落插件自有 IndexedDB（库名 `coolma-xy-react`，与宿主同源但不跟别的微应用串库）
- 移动端：≤760px 属性面板移到下方，画布仍可拖拽

## 跑起来

```bash
pnpm --filter @melt-js/plugin-coolma-wujie-react18-xyflow dev        # http://localhost:5200 独立演示
pnpm --filter @melt-js/plugin-coolma-wujie-react18-xyflow build
pnpm --filter @melt-js/plugin-coolma-wujie-react18-xyflow check:dist # 相对基址 / 无本机地址 / 无外链
pnpm --filter @melt-js/plugin-coolma-wujie-react18-xyflow test:unit  # 32 条
pnpm --filter @melt-js/plugin-coolma-wujie-react18-xyflow test:browser  # 7 条，跑 dist
pnpm --filter @melt-js/plugin-coolma-wujie-react18-xyflow test:host    # 2 条，真 wujie 沙箱
```

云主机没有 Playwright 对应版本的浏览器时，用系统 chromium：
`PLAYWRIGHT_CHROMIUM_EXECUTABLE=/usr/local/bin/chromium`。

## 发布（GitHub Pages）

```bash
pnpm --filter @melt-js/plugin-coolma-wujie-react18-xyflow build
node scripts/prepare-pages.mjs
node scripts/publish-pages.mjs --repo melt-js/plugin-coolma-wujie-react18-xyflow
node scripts/check-online.mjs
```

线上地址：https://melt-js.github.io/plugin-coolma-wujie-react18-xyflow/index.html
宿主侧用 `VITE_COOLMA_WUJIE_REACT18_XYFLOW_URL` 指过去（见 `desktop-vue3/frontend/.env.production`）。

## 和 Coolma 的边界

- `iframe` 装载 + `displayMode: fullscreen` + `entryMode: takeover`，与 Excalidraw / tldraw 插件同构；
  宿主登记在 `desktop-vue3/frontend/src/components/builtins/microAppViews.ts`。
- 宿主的 `genericMicroAppBridge` 只有只读 IPC，**没有文件保存通道**：导出走浏览器下载，导入走文件选择框。
- 这一版**没接** AI 草稿与笔记/标签引用（那两条需要宿主能力通道，HEL 版有 `ai:chat` / `notes:list`）。
  要接的时候在 `src/platform/` 下按 `$wujie.props` 协议走，别把能力硬编码进画布。

## 已知缺口

- 没有自动布局（dagre/elk），复杂图靠手摆
- 边不能编辑标签、不能 reconnect（React Flow 支持，UI 还没做）
- 独立演示页没有「宿主能力缺失」的模拟开关（`?bare=1` 那套），因为目前没用宿主能力
