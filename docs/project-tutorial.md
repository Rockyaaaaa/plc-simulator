# PLC Simulator 项目教程

## 1. 项目概览

PLC Simulator Online 是一个基于浏览器的开源 PLC（Programmable Logic Controller）梯形图模拟器。它旨在帮助学习者和工程师在没有物理硬件的前提下练习、验证 PLC 程式。核心能力包括：

- 使用可视化拖拽的方式构建梯形图
- 管理并监控变量状态
- 运行扫描周期模拟，观察逻辑执行结果
- 支持撤销/重做以及本地持久化保存
- 通过 Firebase 共享项目、统计使用情况
- PWA 支持，能够离线运行

## 2. 快速开始

### 2.1 环境要求

- Node.js（建议 v16+）
- Yarn

### 2.2 安装与运行

```bash
# 安装依赖
yarn install

# 启动开发服务器（http://localhost:3000）
yarn start

# 构建生产包
yarn build
```

### 2.3 常见脚本

| 脚本          | 说明                         |
|---------------|------------------------------|
| `yarn start`  | 启动开发服务器               |
| `yarn build`  | 打包生产环境构建             |
| `yarn test`   | 运行测试（如项目定义了测试） |

## 3. 技术栈一览

| 关注点        | 技术/库                                | 用途说明                                   |
|---------------|-----------------------------------------|--------------------------------------------|
| 前端框架      | React 18 + TypeScript                   | 构建单页应用                                |
| 状态管理      | Redux、Immer、redux-persist、localforage | 管理梯形图数据、提供撤销/重做、持久化存储   |
| UI            | styled-components、MUI                  | 页面样式与组件库                            |
| 拖拽          | react-dnd（HTML5 backend）              | 梯形图元素的拖放交互                        |
| 后端服务      | Firebase（Auth、Firestore、Analytics）  | 登录、共享项目、数据统计                    |
| PWA           | 自定义 Service Worker                   | 离线缓存、版本更新                          |

## 4. 代码结构

```
src/
  App.tsx                     # 应用入口
  CustomDragLayer.tsx         # DnD 自定义拖拽渲染
  components/                 # UI 模块（菜单、图纸、变量等）
  consts/                     # 常量定义（块、变量类型等）
  helpers/                    # 梯形图操作与模拟逻辑
  interface.ts                # TypeScript 类型定义
  service-worker.ts           # PWA Service Worker
  serviceWorkerRegistration.ts
  store/                      # Redux Store、Reducer、Action 类型
  svg/                        # 梯形图元素 SVG 图像
```

### 4.1 组件层（`src/components`）

- `Simulator.tsx`: 页面主骨架，组合菜单、工具箱、图纸区域、右侧属性面板、底部状态等。
- `actions/`: 顶部快捷操作（运行、暂停、撤销/重做、保存/分享）。
- `diagram/`: 梯形图渲染，包括单个元件、连接、辅助提示等。
- `menu/`: 顶部菜单（加载样例、导入/导出、分享链接、设置等）。
- `toolbox/`: 左侧工具箱，列出可拖入的梯形图元件。
- `variables/`: 变量列表与编辑表单。
- `properties/`: 右侧属性面板，显示当前选中元件/变量的可配置项。

### 4.2 状态管理（`src/store`）

- `store.ts`：创建 Redux store，配置 `persistReducer`、启用 Immer 的补丁功能，负责从 Firestore 加载共享项目。
- `simulator.ts`：核心 reducer，包含所有梯形图操作逻辑。结合 Immer 的 `produce`，对数据进行不可变更新。通过记录 patches/inversePatches 来实现最多 100 步的撤销/重做。
- `const.ts`：定义初始示例 Diagram、迁移脚本（配合 `redux-persist`）。
- `types.ts`：约定所有 action 常量。

### 4.3 辅助逻辑（`src/helpers`）

- `addBranch.ts`, `addRung.ts`, `deleteObject.ts` 等：维护梯形图的结构树。
- `addVariable.ts`, `deleteVariable.ts`, `assignParameter.ts`：变量相关操作。
- `cycleScan.ts`：核心模拟函数，按 Ladder 规则执行扫描周期，更新变量值。
- `firebase.ts`：封装 Firebase 初始化，配置 Firestore、Auth、Analytics。

### 4.4 数据模型（`src/interface.ts`）

定义全局 store 的数据形状，包括：
- `runglist`: Ladder 各梯级的顺序
- `rungs`: 每个梯级下的元件列表与支路
- `elements`: 梯形图元件属性，如类型、参数、配置状态
- `variables`: 变量名称、类型、当前值与子变量引用
- `temp`: 界面临时状态（选中项、模拟开关、撤销/重做按钮状态）
- `misc`: UI 其他配置（当前显示的 Tab 等）

## 5. 工作流程与关键机制

### 5.1 梯形图构造

1. 工具箱拖拽元素到图纸区域（`DROP_BLOCK` action）。
2. Reducer 更新 `rungs` 与 `elements` 结构，使用 Immer 生成补丁。
3. `undoableActions` 列表中的操作会被记录到撤销/重做栈。

### 5.2 变量管理

- 变量存放在 `store.variables` 中，使用 UUID 索引。
- 复杂变量（如结构体）通过 `subVars` 引用子变量。
- 更名时会同步更新所有子变量的 `name`，保持层级关系一致。

### 5.3 扫描周期（Simulation Cycle）

- 触发 `CYCLE_SCAN` action 时，reducer 调用 `helpers/cycleScan.ts`。
- 按照 `runglist` 顺序遍历元件，执行对应的逻辑，实时更新变量状态。
- 模拟结束后，界面会反映最新值（例如变量列表显示开关状态）。

### 5.4 持久化与分享

- 本地状态通过 `redux-persist` + `localforage` 保存到 IndexedDB。
- 访问共享链接（`https://app.domain/<shareUuid>`）时，`store.ts` 中的 `loadDiagram()` 会读取 Firestore 中的公开项目并加载到本地。
- `PersistGate` 会在加载完成前显示 Loading 组件，之后才渲染主界面。

### 5.5 PWA 支持

- `serviceWorkerRegistration.ts` 中注册自定义 Service Worker，实现离线缓存与更新提示。
- 构建产物默认具备离线运行能力，用户可将其安装到桌面。

## 6. 功能扩展示例

### 6.1 新增梯形图元件

1. **定义元件常量**：在 `src/consts` 中定义新类型及默认配置。
2. **绘制 SVG**：在 `src/svg` 中添加对应元件外观。
3. **补充拖拽项**：更新 `src/components/toolbox`，让元件出现在工具箱内。
4. **实现行为**：在 `helpers` 中编写元件对变量的影响（必要时扩展 `cycleScan`）。
5. **编排属性面板**：在 `src/components/properties` 中增加配置 UI。

### 6.2 增强模拟逻辑

- 修改 `helpers/cycleScan.ts`，根据元件类型实现新的逻辑分支。
- 如果需要跨梯级共享状态，可考虑在 `temp` 或 `misc` 中存储模拟上下文。

## 7. 调试与开发建议

- **Redux DevTools**：项目默认启用了 `window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__`，方便调试状态变化。
- **错误边界**：`App.tsx` 使用 `ErrorBoundary` 包裹主界面，异常会显示友好的恢复提示，可在开发阶段主动触发测试。
- **自定义拖拽层**：`CustomDragLayer.tsx` 提供拖动时的跟随效果，可调试元素外观及位置。
- **Firebase 配置**：在本地开发时可使用自己的 Firebase 项目，修改 `src/helpers/firebase.ts` 中的配置。

## 8. 常用参考点

- **入门**：先阅读 `Simulator.tsx` 与 `store/simulator.ts`，理解界面结构和状态流。
- **数据结构**：查看 `src/interface.ts` 获取所有关键类型定义。
- **操作示例**：在 `helpers` 中查找具体的增删改函数，熟悉 Ladder 数据模型的处理方式。
- **共享/导入导出**：研究 `src/components/menu` 下的菜单项与 Firestore 读写流程。

---

通过以上内容，你应该能快速掌握项目的运行方式与代码结构。如果希望深入特定功能（例如新增指令、扩展变量类型、优化模拟逻辑），建议从对应的辅助函数和组件入手，结合 Redux action 的流转顺序进行调试。祝你开发顺利！
