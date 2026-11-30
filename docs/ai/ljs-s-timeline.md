# ljs-s-timeline — AI 使用指南

> 配套类型声明：`index.d.ts` ｜ 版本以 package.json 为准 ｜ 在线版：https://ljs-y.github.io/ljs-vue3/ai/ljs-s-timeline.md

## 演示与效果

- 效果图：https://gitee.com/ljs-plug-in/nv3-s-timeline/raw/master/docs/demo.png （蛇形折返布局，SVG 连续连线 + 彩色正圆节点）
- 可运行演示源码：仓库根 `src/App.vue`（默认/权重/实心点三面板用法）：https://gitee.com/ljs-plug-in/nv3-s-timeline/blob/master/src/App.vue
- 本地跑演示：仓库根 `npm i && npm run dev`

## ⚠️ v3 破坏性变更（v2 → v3 迁移必读）

| v2 | v3 |
| --- | --- |
| `curveHeight`（px，最小 30） | 废弃 → `curveRatio`（容器宽百分比 4~15，默认 8） |
| `pointRadius`（'50%'/'4px'） | 废弃（点由 SVG 绘制，恒为正圆） |
| `lineEnd` / `lineEndLastShow` | 废弃（线为全局连续 path，画到最后一个点为止） |
| 自动行高 | `rowHeight` 固定行高（默认 160px，超出截取） |
| CSS 拼线（分段 border + 圆角） | SVG 线层（连续 path）+ 点层（正圆） |
| 每行固定项数 | 权重驱动：数据项 `LJS_S_weight`（默认 1），行容量 = rowNum 个权重单位 |

## 一句话定位

蛇形（S 形）时间轴 v3：数据按权重装箱折返排布，SVG 连续连线 + 正圆节点，节点样式可逐项定制，内容由作用域插槽自定义。

## 何时用 / 何时不用

**用**：流程步骤、里程碑、审批轨迹等「时间轴/步骤条」展示，需要蛇形折返布局节省纵向空间；需要变宽节点（权重）。
**不用**：需要交互（点击节点等，无任何事件）；数据频繁变动的实时场景（每次全量重排）；行高需要随内容自适应的场景（v3 行高固定）。

## 与同类的区别（选型理由）

- **vs 手写方案（flex / SVG 自绘蛇形）**：蛇形折返、奇数行反转、权重装箱、连续连线都已处理，现成组件拿来即用。
- **vs 通用时间轴组件（含 element-plus 时间线）**：专做 S 形折返布局（纵向省空间）；SVG 连线全程连续无接缝；节点正圆；支持逐项 `LJS_S_point_color` 与 `LJS_S_weight`。
- **vs 其他蛇形时间轴包**：本包是该品类 npm 下载量第一，样式可配面最全 + 完整类型声明。
- **决策口诀**：流程步骤/里程碑/审批轨迹要蛇形折返省纵向空间 → 本包；要点击/交互事件 → 不适用（无 emits）；要普通横向/纵向时间线 → 通用时间轴组件。

## 安装与引入

```bash
npm i ljs-s-timeline -S   # 运行时仅依赖 Vue3（工程依赖里的 ljs-tools 只是 demo 用）
```
```ts
import 'ljs-s-timeline/index.css'; // ⚠️ 必须手动引入
import Ts from 'ljs-s-timeline';
app.use(Ts);                            // 全局注册 <LjsTimelineS>
const LjsTimelineS = Ts.LjsTimelineS;   // 局部使用（named import 不可靠）
```

⚠️ 命名三处不一致：包名 `ljs-s-timeline`、源码目录 `ljs-timeline-s`、**组件注册名 `LjsTimelineS`**——模板里标签必须写 `<LjsTimelineS>`。

## API 语义速查

| 能力 | 用法 |
| --- | --- |
| 数据 | `:data="list"`（必填） |
| 行容量 | `:rowNum="4"`（权重单位数；全默认时即每行项数） |
| 固定行高 | `:rowHeight="160"`（px，超出截取；滚动插槽自行包 overflow 容器） |
| 节点样式 | `:pointHeight="20"` `:pointCenterHeight="12"` `pointColor`；单项覆盖用数据字段 `LJS_S_point_color` |
| 权重变宽 | 数据项 `LJS_S_weight: 2`（未配=1，超出 rowNum 钳制，非正数按 1） |
| 线样式 | `:lineSize="4"` `:lineColor="'#CCC'"` |
| 线流光 | `:flow="true"`（默认开） `:flowColor="'#409EFF'"`（高亮色，默认空=跟随线色） `:flowDuration="3"`（秒，= 光点走一行耗时，全程 = 值 × 行数，越大越慢）。单光点沿数据顺序方向扫过全程后循环；底线降为 40% 透明度衬托光点；单一子路径全程连续不分段；flow=false 时为纯实线（全透明度） |
| 弯角 | `:curveRatio="8"`（容器宽百分比，钳制 4~15） |
| 项偏移 | `:itemMarginLeft="'10px'"`（⚠️ 仅支持 ≥0；负数会把内容移出行边界、被 overflow:hidden 截掉，组件自动钳为 0） |
| 项右内边距 | `:itemPaddingRight="'20px'"`（默认 20px；H5 窄屏建议 8px 减少中文折行，负数钳为 0px） |
| H5 响应式 | `:responsive="true"`（默认开）：容器 <768px 自动降列（≥480 最多 3 列、<480 最多 2 列），弯角宽度自动提升下限避免竖长弧；宽容器/SSR/Node 不生效 |

### H5 窄屏适配（v3.0.1）

移动端浏览器场景**无需额外配置**——`responsive` 默认开，容器变窄时自动降列、弯角自动优化。想进一步减少中文折行可传 `itemPaddingRight="8px"`：

```vue
<LjsTimelineS :data="list" itemPaddingRight="8px">
  <template #default="{ row }">
    <div>{{ row.label }}</div>
    <div class="date">{{ row.date }}</div>
  </template>
</LjsTimelineS>
```

实现基于 ResizeObserver 监听容器宽度，SSR/Node 直导时无容器宽度、自动回退静态 rowNum/curveRatio（保持 Node 安全）。断点：≥768px 用原 rowNum；480~767px 最多 3 列；<480px 最多 2 列。关闭自适应传 `:responsive="false"`。


## 最小可运行示例

```vue
<template>
  <LjsTimelineS :data="list" :rowNum="4" :curveRatio="8">
    <template #default="{ row }">
      <!-- ⚠️ 行尾权重差额会补 { ljsTempTag: true } 占位对象 -->
      <div v-if="!row.ljsTempTag" class="node">
        <h4>{{ row.title }}</h4>
        <p>{{ row.desc }}</p>
      </div>
    </template>
  </LjsTimelineS>
</template>

<script setup>
import 'ljs-s-timeline/index.css';
import Ts from 'ljs-s-timeline';
const LjsTimelineS = Ts.LjsTimelineS;

const list = ref([
  { title: '立项', desc: '完成立项评审', LJS_S_point_color: '#409EFF' },
  { title: '评审', desc: '权重 2 的宽项', LJS_S_weight: 2 },
  { title: '开发', desc: '进入开发阶段' },
]);
</script>
```

## 典型错误对照（错 → 对）

| ❌ 错误 | ✅ 正确 | 原因 |
| --- | --- | --- |
| `<LjsTimelineS>` 找不到 / `import { LjsTimelineS }` 失败 | `const LjsTimelineS = Ts.LjsTimelineS` | 注册名与包名不同；named import 不可靠 |
| 插槽里直接取 `row.title` 不判空 | 先 `v-if="!row.ljsTempTag"` | 行尾权重差额会补占位对象进插槽 |
| 传 `curveHeight` / `pointRadius` / `lineEnd` / `lineEndLastShow` | 用 `curveRatio`；点圆角不可配；末尾线已无 | v3 已废弃这 4 个 props，传了不生效 |
| `:curveRatio="50"` | 4~15 | 超界被钳制（50 → 15） |
| 内容超高被截断就报 bug | 包 `overflow-y:auto` 容器或调大 `rowHeight` | v3 行高固定、超出截取是设计行为 |
| `:rowNum="'4px'"` / 以为是宽度 | `:rowNum="4"`（数字，权重容量） | 是数量不是尺寸 |
| `:lineSize="'4'"` 字符串 | 数字 `4` | 类型是 Number |
| 不传 data | 必传 | watch 访问 `data.length` 无判空 |
| H5 上每行还是 4 项挤成一团 | 确认 `responsive` 未被设为 false；容器宽度是否 ≥768px | 响应式只在容器 <768px 时降列，宽容器不降 |

## 版本兼容与已知坑

- Vue3 纯组件；样式需手动 import。
- SSR/Node 直导安全（UMD 产物内置 document 守卫；响应式 ResizeObserver 仅在浏览器 mounted 后挂载，SSR/Node 无容器宽度自动回退静态列数/弯角）；点层恒为正圆，线层 viewBox 自适应容器宽。
- 行高固定后弯角几何恒定（ry=rowHeight/2），不同行弧度一致。
- 线层 overflow visible（弯角贴边不裁）。线流光 = 单光点扫全程（pathLength=1 归一化，光点占比 0.12/行数钳 0.03~0.12，无彗星/渐变叠层），尊重 prefers-reduced-motion；环为静态圆环。
- 点与内容对齐语义：圆圈**左缘**对齐项内容左缘（圆心 = 项左缘 + pointHeight/2），标题类内容无需额外缩进。
