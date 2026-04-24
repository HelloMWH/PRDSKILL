# HTML 审查报告模板规范

PRD 审查报告必须生成为独立的 HTML 文件，遵循以下设计系统。

## 文件结构

```html
<!DOCTYPE html>
<html lang="zh">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>{项目名称}_审查报告_V{版本号}</title>
  <style>
    /* 设计系统 CSS — 见下方完整定义 */
  </style>
</head>
<body>
  <!-- 报告内容 -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
  <script>
    /* 图表交互逻辑 */
  </script>
</body>
</html>
```

## 设计系统 CSS

必须包含以下 CSS 变量和基础样式：

```css
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --bg-primary:    #ffffff;
  --bg-secondary:  #f5f4f0;
  --bg-tertiary:   #eeede8;
  --text-primary:  #1a1a18;
  --text-secondary:#5f5e5a;
  --text-hint:     #888780;
  --border:        rgba(0,0,0,0.12);
  --border-mid:    rgba(0,0,0,0.22);
  --radius-md:     8px;
  --radius-lg:     12px;
  --radius-xl:     16px;
  --font-sans:     -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --font-mono:     "SF Mono", "Fira Code", monospace;

  /* 语义色 */
  --color-info:    #378ADD;
  --color-success: #1D9E75;
  --color-warning: #BA7517;
  --color-danger:  #E24B4A;
  --bg-info:       #E6F1FB;
  --bg-success:    #E1F5EE;
  --bg-warning:    #FAEEDA;
  --bg-danger:     #FCEBEB;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg-primary:    #1c1c1a;
    --bg-secondary:  #252523;
    --bg-tertiary:   #2e2e2b;
    --text-primary:  #f0efe9;
    --text-secondary:#b4b2a9;
    --text-hint:     #888780;
    --border:        rgba(255,255,255,0.10);
    --border-mid:    rgba(255,255,255,0.18);
    --bg-info:       #0c3358;
    --bg-success:    #05342c;
    --bg-warning:    #412402;
    --bg-danger:     #501313;
  }
}

body {
  font-family: var(--font-sans);
  font-size: 16px;
  line-height: 1.7;
  color: var(--text-primary);
  background: var(--bg-primary);
  padding: 2rem;
  max-width: 860px;
  margin: 0 auto;
}

h1 { font-size: 22px; font-weight: 500; margin-bottom: 1.5rem; }
h2 { font-size: 18px; font-weight: 500; margin-bottom: 1rem; }
h3 { font-size: 16px; font-weight: 500; margin-bottom: 0.75rem; }
p { margin-bottom: 1rem; }

/* 蓝链样式 */
a {
  color: #378ADD;
  text-decoration: underline;
  text-decoration-color: rgba(55,138,221,0.4);
  text-underline-offset: 2px;
}
a:hover {
  text-decoration-color: #378ADD;
}
```

## 色板规范

| 色系 | 50 | 100 | 200 | 400 | 600 | 800 | 900 |
|------|-----|-----|-----|-----|-----|-----|-----|
| purple | #EEEDFE | #CECBF6 | #AFA9EC | #7F77DD | #534AB7 | #3C3489 | #26215C |
| teal | #E1F5EE | #9FE1CB | #5DCAA5 | #1D9E75 | #0F6E56 | #085041 | #04342C |
| coral | #FAECE7 | #F5C4B3 | #F0997B | #D85A30 | #993C1D | #712B13 | #4A1B0C |
| pink | #FBEAF0 | #F4C0D1 | #ED93B1 | #D4537E | #993556 | #72243E | #4B1528 |
| gray | #F1EFE8 | #D3D1C7 | #B4B2A9 | #888780 | #5F5E5A | #444441 | #2C2C2A |
| blue | #E6F1FB | #B5D4F4 | #85B7EB | #378ADD | #185FA5 | #0C447C | #042C53 |
| green | #EAF3DE | #C0DD97 | #97C459 | #639922 | #3B6D11 | #27500A | #173404 |
| amber | #FAEEDA | #FAC775 | #EF9F27 | #BA7517 | #854F0B | #633806 | #412402 |
| red | #FCEBEB | #F7C1C1 | #F09595 | #E24B4A | #A32D2D | #791F1F | #501313 |

**配色规则**：
- 同类数据使用同一色系
- 每个可视化最多使用 2-3 个色系
- 灰色用于中性/结构元素
- 蓝/绿/琥珀/红承载语义（信息/成功/警告/危险）

## UI 组件

### 指标卡片

```html
<div style="display:grid; grid-template-columns:repeat(auto-fit,minmax(140px,1fr)); gap:12px;">
  <div style="background:var(--bg-secondary); border-radius:var(--radius-md); padding:1rem; text-align:center;">
    <div style="font-size:12px; color:var(--text-secondary); margin-bottom:4px;">运营评分</div>
    <div style="font-size:24px; font-weight:500;">85</div>
  </div>
</div>
```

### 内容卡片

```html
<div style="background:var(--bg-primary); border:0.5px solid var(--border); border-radius:var(--radius-lg); padding:1rem 1.25rem; margin-bottom:1rem;">
  <!-- 内容 -->
</div>
```

### 洞察提示框

```html
<div style="background:var(--bg-secondary); border-radius:var(--radius-md); padding:0.875rem 1rem; font-size:13px; color:var(--text-secondary); line-height:1.6; margin-top:1.25rem;">
  关键洞察内容。
</div>
```

### 交付物清单（蓝链跳转）

交付物清单中的链接必须使用蓝链格式，支持点击跳转：

```html
<div style="margin-bottom: 1.5rem;">
  <h3 style="font-size: 16px; font-weight: 500; margin-bottom: 0.75rem;">交付物清单</h3>
  <div style="background: var(--bg-secondary); border-radius: var(--radius-md); padding: 1rem;">
    <div style="margin-bottom: 0.75rem; display: flex; align-items: center;">
      <span style="color: var(--text-secondary); font-size: 14px; min-width: 100px;">PRD 文档：</span>
      <a href="{prd_link}" style="color: #378ADD; text-decoration: underline; font-size: 14px; word-break: break-all;">{prd_name}</a>
      <span style="color: var(--text-hint); font-size: 12px; margin-left: 8px;">{推送状态}</span>
    </div>
    <div style="margin-bottom: 0.75rem; display: flex; align-items: center;">
      <span style="color: var(--text-secondary); font-size: 14px; min-width: 100px;">客服 FAQ：</span>
      <a href="{faq_link}" style="color: #378ADD; text-decoration: underline; font-size: 14px; word-break: break-all;">{faq_name}</a>
      <span style="color: var(--text-hint); font-size: 12px; margin-left: 8px;">{推送状态}</span>
    </div>
    <div style="display: flex; align-items: center;">
      <span style="color: var(--text-secondary); font-size: 14px; min-width: 100px;">市场宣推：</span>
      <a href="{marketing_link}" style="color: #378ADD; text-decoration: underline; font-size: 14px; word-break: break-all;">{marketing_name}</a>
      <span style="color: var(--text-hint); font-size: 12px; margin-left: 8px;">{推送状态}</span>
    </div>
  </div>
</div>
```

**链接格式说明**：
- **本地文件**：`file:///绝对路径/文件名.md`（点击后在本地编辑器/浏览器中打开）
- **推送后**：在线文档 URL（语雀/钉钉，点击后跳转到在线文档）
- **推送状态标注**：
  - 已推送：`<span style="color: var(--color-success);">已推送</span>`
  - 未推送：`<span style="color: var(--text-hint);">仅本地</span>`

### 原文引用卡片（问题建议详情）

每个问题建议必须包含原文引用卡片，展示完整的修改建议：

```html
<div style="background: var(--bg-secondary); border-radius: var(--radius-lg); padding: 1.25rem; margin-bottom: 1.25rem;">
  <!-- 问题标题 -->
  <div style="display: flex; align-items: center; margin-bottom: 1rem;">
    <span style="background: var(--bg-danger); color: var(--color-danger); font-size: 12px; padding: 2px 8px; border-radius: 4px; margin-right: 8px;">阻塞级</span>
    <span style="font-size: 15px; font-weight: 500; color: var(--text-primary);">{问题描述}</span>
  </div>
  
  <!-- 原文段落 -->
  <div style="margin-bottom: 1rem;">
    <div style="font-size: 12px; color: var(--text-hint); margin-bottom: 0.5rem; display: flex; align-items: center;">
      <span style="background: var(--bg-tertiary); padding: 2px 6px; border-radius: 3px; margin-right: 6px;">原文</span>
      PRD 中的原始描述
    </div>
    <div style="font-size: 14px; color: var(--text-primary); line-height: 1.7; padding: 1rem; background: var(--bg-primary); border-radius: var(--radius-md); border: 0.5px solid var(--border);">
      "{PRD 中原文段落}"
    </div>
  </div>
  
  <!-- 问题分析 -->
  <div style="margin-bottom: 1rem;">
    <div style="font-size: 12px; color: var(--color-danger); margin-bottom: 0.5rem; display: flex; align-items: center;">
      <span style="background: var(--bg-danger); padding: 2px 6px; border-radius: 3px; margin-right: 6px; color: var(--color-danger);">问题</span>
      为什么这是个问题
    </div>
    <div style="font-size: 14px; color: var(--text-secondary); line-height: 1.7;">
      {问题分析内容}
    </div>
  </div>
  
  <!-- 修改建议 -->
  <div style="margin-bottom: 1rem;">
    <div style="font-size: 12px; color: var(--color-success); margin-bottom: 0.5rem; display: flex; align-items: center;">
      <span style="background: var(--bg-success); padding: 2px 6px; border-radius: 3px; margin-right: 6px; color: var(--color-success);">建议</span>
      如何修改
    </div>
    <div style="font-size: 14px; color: var(--text-secondary); line-height: 1.7;">
      {修改建议内容}
    </div>
  </div>
  
  <!-- 修改后效果 -->
  <div>
    <div style="font-size: 12px; color: var(--color-info); margin-bottom: 0.5rem; display: flex; align-items: center;">
      <span style="background: var(--bg-info); padding: 2px 6px; border-radius: 3px; margin-right: 6px; color: var(--color-info);">效果</span>
      修改后的预期效果
    </div>
    <div style="font-size: 14px; color: var(--text-secondary); line-height: 1.7;">
      {修改后预期效果}
    </div>
  </div>
  
  <!-- 硬编码影响场景（仅技术评审的硬编码问题） -->
  <div style="margin-top: 1rem; padding-top: 1rem; border-top: 0.5px solid var(--border);">
    <div style="font-size: 12px; color: var(--color-warning); margin-bottom: 0.5rem; display: flex; align-items: center;">
      <span style="background: var(--bg-warning); padding: 2px 6px; border-radius: 3px; margin-right: 6px; color: var(--color-warning);">影响</span>
      未来什么场景会因此改代码
    </div>
    <div style="font-size: 14px; color: var(--text-secondary); line-height: 1.7;">
      {硬编码影响场景}
    </div>
  </div>
</div>
```

**问题级别标签颜色**：
- 阻塞级：`var(--bg-danger)` + `var(--color-danger)`（红色）
- 重要级：`var(--bg-warning)` + `var(--color-warning)`（琥珀色）
- 建议级：`var(--bg-info)` + `var(--color-info)`（蓝色）

## Chart.js 图表规范

### 评分雷达图（双视角评审）

```html
<div style="position:relative; width:100%; height:320px;">
  <canvas id="reviewChart"></canvas>
</div>

<script>
new Chart(document.getElementById('reviewChart'), {
  type: 'radar',
  data: {
    labels: ['需求覆盖度', '业务规则一致性', '指标可追踪性', '运营可操作性', '边界场景覆盖'],
    datasets: [
      {
        label: '杠精评分',
        data: [22, 18, 17, 16, 12],
        backgroundColor: 'rgba(55,138,221,0.2)',
        borderColor: '#378ADD',
        pointBackgroundColor: '#378ADD'
      },
      {
        label: '毒舌评分',
        data: [18, 17, 14, 13, 14],
        backgroundColor: 'rgba(227,75,74,0.2)',
        borderColor: '#E24B4A',
        pointBackgroundColor: '#E24B4A'
      }
    ]
  },
  options: {
    responsive: true,
    maintainAspectRatio: false,
    plugins: { legend: { display: false } },
    scales: {
      r: {
        min: 0,
        max: 25,
        ticks: { stepSize: 5, color: '#888780' },
        grid: { color: 'rgba(180,178,169,0.2)' },
        pointLabels: { color: '#5f5e5a', font: { size: 12 } }
      }
    }
  }
});
</script>
```

### 问题分类柱状图

```html
<div style="position:relative; width:100%; height:280px;">
  <canvas id="issueChart"></canvas>
</div>

<script>
new Chart(document.getElementById('issueChart'), {
  type: 'bar',
  data: {
    labels: ['阻塞级', '重要级', '建议级'],
    datasets: [{
      label: '问题数量',
      data: [2, 5, 8],
      backgroundColor: ['#E24B4A', '#BA7517', '#378ADD'],
      borderRadius: 4
    }]
  },
  options: {
    responsive: true,
    maintainAspectRatio: false,
    plugins: { legend: { display: false } },
    scales: {
      x: { grid: { display: false }, ticks: { color: '#888780' } },
      y: { grid: { color: 'rgba(180,178,169,0.2)' }, ticks: { color: '#888780' }, beginAtZero: true }
    }
  }
});
</script>
```

## 报告内容结构

### 必须包含的章节

1. **审查结论摘要**
   - 杠精评分（5 维度分数 + 总分）
   - 毒舌评分（6 维度分数 + 总分）
   - 综合评价（通过/需修改/阻塞）
   - 使用雷达图可视化评分

2. **关键建议（引用原文段落）**
   - 阻塞级问题列表（使用原文引用卡片）
   - 重要级问题列表（使用原文引用卡片）
   - 建议级优化点（使用原文引用卡片）
   - **每个问题必须包含**：
     - 原文引用（PRD 中原文段落）
     - 问题分析（为什么是问题）
     - 修改建议（具体建议）
     - 修改后效果（修改后预期效果）
     - 硬编码影响场景（仅技术评审的硬编码问题）

3. **客服 FAQ 概览**
   - 高频问题分类统计（图表）
   - 问题数量汇总
   - FAQ 文档链接（蓝链，可点击跳转）

4. **市场卖点提炼**
   - 核心 USP 摘要
   - 目标用户画像摘要
   - 市场材料链接（蓝链，可点击跳转）

5. **交付物清单（蓝链跳转）**
   - PRD 文档链接（本地 Markdown 或推送后的在线链接）
   - 客服 FAQ 链接（本地 Markdown 或推送后的在线链接）
   - 市场宣推材料链接（本地 Markdown 或推送后的在线链接）
   - 每个链接标注推送状态（已推送/仅本地）

### 表格样式

```html
<table style="width:100%; border-collapse:collapse; font-size:14px;">
  <thead>
    <tr style="background:var(--bg-secondary);">
      <th style="padding:10px 12px; text-align:left; border-bottom:0.5px solid var(--border-mid);">问题级别</th>
      <th style="padding:10px 12px; text-align:left; border-bottom:0.5px solid var(--border-mid);">问题描述</th>
      <th style="padding:10px 12px; text-align:left; border-bottom:0.5px solid var(--border-mid);">修改建议</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding:10px 12px; border-bottom:0.5px solid var(--border); color:#E24B4A;">阻塞级</td>
      <td style="padding:10px 12px; border-bottom:0.5px solid var(--border);">...</td>
      <td style="padding:10px 12px; border-bottom:0.5px solid var(--border);">...</td>
    </tr>
  </tbody>
</table>
```

## 排版规则

- **字体**：仅使用 400 和 500 两个 weight，禁止 600/700
- **大小**：最小 11px，正文 16px，标题 18-22px
- **间距**：垂直节奏 1rem/1.5rem/2rem，组件内间距 8px/12px/16px
- **边框**：默认 0.5px solid var(--border)，强调 0.5px solid var(--border-mid)
- **禁止**：渐变、阴影、模糊、发光效果

## 输出检查清单

生成 HTML 前必须验证：

- [ ] 完整的 DOCTYPE 和文档结构
- [ ] CSS 变量定义 + 深色模式适配
- [ ] 所有数值已取整（无浮点精度泄漏）
- [ ] Chart.js canvas 有外层 div 包裹并设置高度
- [ ] 自定义 HTML legend（禁用 Chart.js 默认 legend）
- [ ] 深色模式下文字可读
- [ ] **交付物清单使用蓝链格式，可点击跳转**
- [ ] **每个问题建议包含原文引用卡片**
- [ ] **链接标注推送状态（已推送/仅本地）**
- [ ] 文件保存路径：`/PRD/{项目名称}_审查报告_V{版本号}.html`

## 浏览器打开策略

HTML 文件生成后，必须立即打开浏览器预览：

**macOS**：
```bash
open "{HTML 文件绝对路径}"
```

**Windows**：
```bash
start "" "{HTML 文件绝对路径}"
```

**Linux**：
```bash
xdg-open "{HTML 文件绝对路径}"
```

如果浏览器打开失败，降级为 Markdown 格式输出审查报告，并在日志中记录错误原因。