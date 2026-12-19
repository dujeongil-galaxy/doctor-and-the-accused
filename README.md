---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 77840c0d10b9120e4d10f3d78a18c28a_6efc1ea7fbbe11f1b7a2525400f8a581
    ReservedCode1: uSQuwRNlKlPQyjBj9w/yJYV08GptV4y9DnRYlsfQeu4tbjkiBMIZp5OBlk3NoxUe22fgsannSNHAruR7kZPvpzBG7ISUhNPqBrDDfY4rYc6JUwfJnkIco8I2S53LYW6+3nIHwhiKAYxI8O+CBQJvPLqdR2j4F33NFyS1O068nYRTNQz1nnG+hlvnWMQ=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 77840c0d10b9120e4d10f3d78a18c28a_6efc1ea7fbbe11f1b7a2525400f8a581
    ReservedCode2: uSQuwRNlKlPQyjBj9w/yJYV08GptV4y9DnRYlsfQeu4tbjkiBMIZp5OBlk3NoxUe22fgsannSNHAruR7kZPvpzBG7ISUhNPqBrDDfY4rYc6JUwfJnkIco8I2S53LYW6+3nIHwhiKAYxI8O+CBQJvPLqdR2j4F33NFyS1O068nYRTNQz1nnG+hlvnWMQ=
---

# doctor-and-the-accused

一个单页伦理辨析站点。情境是：一位母亲刚刚失去女儿，被卷入这起事件的嫌疑人此刻命悬一线躺在急诊台上，医生该怎么选。页面不去回答"坏人该不该救"这个被偷换过的题目，只收录能把问题拉回清楚位置的论证。

## 页面结构

| 区块 | 主题 | 观点 |
| --- | --- | --- |
| 情境设定 | 丧亲的母亲、急诊台上的嫌疑人、医生的抢救决定 | — |
| 01 滑坡边界与权力分工 | 救治标准按身份滑动，会朝所有方向滑动 | 观点一、观点二 |
| 02 程序正义与生命伦理 | 未经法庭审判不得认定有罪 | 观点三、观点四 |
| 03 角色边界与共情立场 | 医院是医院、法院是法院，但母亲不必当场冷静 | 观点五、观点六 |
| 综合权衡 | 四条落点收束全文 | — |
| 投票与投稿 | 表态与投稿入口 | — |

## 六条观点各自的内核

| 编号 | 立场 | 主张内核 |
| --- | --- | --- |
| 观点一 | 滑坡边界 | 今天可以因"坏"停手，明天就可以因"贵"插队；真正可执行、可监督的标准只有病情与规范 |
| 观点二 | 权力分工 | 判定一个人是坏人不是医院和医生的职权，那是法院的工作 |
| 观点三 | 程序正义 | 未经法庭审判不能被定义为有罪，在判决之前他仍享有人权 |
| 观点四 | 生命伦理 | 生命神圣论要求医护人员竭尽全力抢救，与个人恩怨无关 |
| 观点五 | 角色边界的补充 | 岗位内按公开规范行事，岗位之外个人仍可分善恶、留裁量 |
| 观点六 | 共情立场 | 不能要求刚失去孩子的母亲当场保持冷静，情绪与职责分属不同层面 |

## 综合权衡的四条落点

- 救治依据：病情与医疗规范，不是身份、财富、名气或旁人的道德印象。
- 定罪依据：证据与法庭审判；医院不承担"判定坏人"的职权。
- 伦理底线：生命救治优先于个人恩怨，职业角色按规范行事。
- 情感空间：母亲的崩溃是真实痛苦，不该被要求当场压抑，也不该被用来反推医生应放弃抢救。

## 互动是怎么打通的

页面是纯静态站点，没有后端，交互只发生在浏览器本机与 GitHub Issue 两处。

**表态（留在本机）**

- 每条观点下三档：赞同 / 保留 / 反对；再次点击同一档即为取消，计数随之回退。
- 结果写入 `localStorage`，键为 `doctor-vote-counts-v1`（计数）与 `doctor-vote-mine-v1`（我的选择），只在本机可见，换浏览器或清缓存即丢。

**提交（进仓库）**

- 每条观点下的「提交到 GitHub」按固定格式拼好 Issue 新建页：标签 `vote`，标题形如 `[投票] 观点三 · 程序正义 · 赞同`，正文带理由栏。
- 「提交新观点」走 Issue 表单模板，字段为主张（必填）、论证（必填）、依据来源（可选），以及"不含人身攻击、不把未经审判的人直接认定为罪犯"的确认项（必选）。
- 仓库开启了空白 Issue，保证上面预填的链接能直接落到表单。
- 入库的 Issue 由站长人工审阅后整理进页面，不做自动抓取。

## 收录标准

只收有论证、有立场的表达。辱骂、扣帽子、人身攻击、无依据的事实指控不收录；把未经审判的人直接当成罪犯的表述同样不收录。

## 文件结构

| 路径 | 作用 |
| --- | --- |
| `index.html` | 页面内容、样式与脚本；观点卡片、投票、Issue 跳转都在这里 |
| `README.md` / `CHANGELOG.md` | 说明与更新记录 |
| `robots.txt` / `sitemap.xml` | 抓取规则与站点地图 |
| `favicon.svg` | 站点图标 |
| `.nojekyll` | 关闭 Jekyll 处理 |
| `.github/ISSUE_TEMPLATE/vote.yml` | 投票表单：观点下拉、态度下拉、理由 |
| `.github/ISSUE_TEMPLATE/new-viewpoint.yml` | 投稿表单：主张、论证、来源、确认项 |
| `.github/ISSUE_TEMPLATE/config.yml` | 允许空白 Issue，并提供回页面的联系入口 |

## 本地预览

直接双击 `index.html`，或：

```bash
python -m http.server 8080
```

## 部署

GitHub Pages，`main` 分支根目录发布，含 `.nojekyll`，没有构建步骤：改完文件提交推送即生效。

## 维护约定

- 新增一条观点：先在 `index.html` 加观点卡片并挂上对应投票按钮，再到 `vote.yml` 的「针对哪条观点」下拉补同名选项，两处编号与名称必须一致。
- 改动观点措辞：同步改 `vote.yml` 选项，否则新表单与历史 Issue 对不上。
- 每次上线记进 `CHANGELOG.md`。

## 关于文件头部的 AIGC 标识

`README.md`、`CHANGELOG.md` 等文件开头有一段 YAML 形式的 `AIGC` 块，是内容的 AI 生成显式标识，不是正文，也不参与页面渲染。

| 字段 | 含义 |
| --- | --- |
| `Label` | 标识类型，`1` 表示 AI 生成合成内容 |
| `ContentProducer` / `ProduceID` | 制作方编号与这条内容的唯一编号 |
| `ContentPropagator` / `PropagateID` | 传播方编号与传播编号 |
| `ReservedCode1` / `ReservedCode2` | 平台预留的校验码 |

保留即可，不要手写或改写其中的编号；正文改动不需要动它。

*（内容由AI生成，仅供参考）*
