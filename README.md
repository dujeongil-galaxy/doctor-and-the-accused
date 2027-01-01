# doctor-and-the-accused

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

一个单页伦理辨析站点。情境是：一位母亲刚刚失去女儿，被卷入这起事件的嫌疑人此刻命悬一线躺在急诊台上，医生该怎么选。页面不去回答"坏人该不该救"这个被偷换过的题目，只收录能把问题拉回清楚位置的论证。

## 页面结构

| 区块 | 页面标题 | 对应观点 |
| --- | --- | --- |
| 情境设定 | 丧亲的母亲、急诊台上的嫌疑人、医生的抢救决定 | — |
| 01 | 救治标准一旦按身份滑动，就会朝所有方向滑动 | 观点一 滑坡边界 / 观点二 权力分工 |
| 02 | 未经法庭审判，不能被定义为有罪 | 观点三 程序正义 / 观点四 生命伦理 |
| 03 | 职责没有错，但情绪也不该被要求当场压平 | 观点五 角色边界的补充 / 观点六 共情立场 |
| 收束 | 把几条观点合在一起，位置大致是这样 | 四条落点：救治依据、定罪依据、伦理底线、情感空间 |
| 投稿 | 把你的论证提交入库 | — |

## 六条观点

| 编号与标签 | 页面小标题 |
| --- | --- |
| 观点一 · 滑坡边界 | 今天可以因「坏」而停手，明天就可以因「贵」而插队 |
| 观点二 · 权力分工 | 判定一个人是坏人，不是医院和医生的职权 |
| 观点三 · 程序正义 | 在判决之前，他仍然是享有人权的人 |
| 观点四 · 生命伦理 | 生命神圣论：医护应竭尽全力抢救生命 |
| 观点五 · 角色边界的补充 | 医院是医院，法院是法院；人可以分善恶 |
| 观点六 · 共情立场 | 不能要求这位母亲保持冷静 |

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
- 从一档换到另一档时，原来那档的计数自动回退一格，不会重复累加。

**提交（进仓库）**

- 每条观点下的「提交到 GitHub」按固定格式拼好 Issue 新建页：标签 `vote`，标题形如 `[投票] 观点三 · 程序正义 · 赞同`；正文自动写入观点编号、观点主张、当前选择、页面地址与提交时间，末尾留出补充理由的位置。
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

## 页面内置的 SEO 信息

都在 `index.html` 头部写好了，日常不用动：

| 项 | 内容 |
| --- | --- |
| 标题与描述 | 标题即情境问题本身；description 交代页面在辨析什么、收录什么 |
| canonical | 指向本站 Pages 地址，避免镜像页被重复收录 |
| Open Graph / Twitter Card | 分享时的标题、描述与卡片类型 |
| Article JSON-LD | 结构化数据，声明为文章类型页面 |
| robots meta | `index, follow, max-image-preview:large` |
| theme-color / favicon | 深色主题色与站点图标 |
| `sitemap.xml` / `robots.txt` | 单条 URL 的站点地图；允许全站抓取并给出地图位置 |

## 维护约定

- 新增一条观点：先在 `index.html` 加观点卡片并挂上对应投票按钮，再到 `vote.yml` 的「针对哪条观点」下拉补同名选项，两处编号与名称必须一致。
- 改动观点措辞：同步改 `vote.yml` 选项，否则新表单与历史 Issue 对不上。
- 每次上线记进 `CHANGELOG.md`。
- 换域名或改仓库名：`index.html` 里的 `PAGE_URL`、`sitemap.xml`、`robots.txt` 的 Sitemap 行、`.github/ISSUE_TEMPLATE/config.yml` 的联系入口要一起改，漏一处就会留下指向旧地址的链接。

## 友链

同一账号下的其他项目（有 GitHub Pages 的挂网页，没网页的挂仓库页），按建站时间从旧到新排列。

### 教程 · 工具 · 理财

- [投资理财五个公式笔记](https://github.com/dujeongil-galaxy/investment-formulas/blob/main/formulas.md)
- [Git 与 GitHub 中文教程](https://github.com/dujeongil-galaxy/git-github-tutorial)
- [Visa / Mastercard 多币种余额账本](https://dujeongil-galaxy.github.io/visa-mastercard-balance-ledger/)
- [Android 每日打卡提醒](https://github.com/dujeongil-galaxy/android-daily-checkin-reminder)
- [计算机网络入门教程](https://dujeongil-galaxy.github.io/computer-network-beginner-guide/)
- [Windows 安装原理](https://dujeongil-galaxy.github.io/windows-install-principle/)
- [hosts 文件科普](https://dujeongil-galaxy.github.io/hosts-file-explained/)

### 安全 · 维权 · 应急

- [隧道火灾怎么逃生](https://dujeongil-galaxy.github.io/tunnel-fire-escape/)
- [隧道 · 九十秒](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/)
- [12321 投诉骚扰电话指南](https://dujeongil-galaxy.github.io/12321-complaint-guide/)
- [南京 2·23 高层火灾复盘](https://dujeongil-galaxy.github.io/nanjing-223-highrise-fire/)
- [车主年检维权指南](https://dujeongil-galaxy.github.io/baoli-nianjian-weiquan/)
- [手机被盗应急指南](https://dujeongil-galaxy.github.io/phone-stolen-emergency-guide/)
- [职业学校学生权益保护指南](https://dujeongil-galaxy.github.io/vocational-student-rights/)

### 社会事件 · 公共议题

- [莆田系医院名单查询](https://dujeongil-galaxy.github.io/putian-hospital-list/)
- [螃蟹有痛觉吗？](https://dujeongil-galaxy.github.io/crab-pain/)
- [两起恶性事件记录](https://dujeongil-galaxy.github.io/jp-attacks/)
- [戒网瘾学校之后](https://dujeongil-galaxy.github.io/internet-addiction-camps/)
- [师生冲突对比](https://dujeongil-galaxy.github.io/teacher-student-conflict-cases/)
- [家庭教育 · Switch 退货话题讨论](https://dujeongil-galaxy.github.io/parenting-switch-refund-debate/)
- [家庭教育 · 女儿勇敢自信话题](https://dujeongil-galaxy.github.io/daughter-brave-over-docile/)
- [吉首校园正当防卫案](https://dujeongil-galaxy.github.io/jishou-defense-case/)
- [家庭教育 · 懂事孩子吃亏话题](https://dujeongil-galaxy.github.io/docile-kid-loses-out/)
- [深圳“网约车拒绝逆行”争议： 交警核查后的后续](https://dujeongil-galaxy.github.io/shenzhen-wrong-way-case/)
- [宗教治国与女性地位](https://dujeongil-galaxy.github.io/theocracy-and-women/)
- [HPV疫苗：家长签字拒绝后学校仍施压](https://dujeongil-galaxy.github.io/hpv-vaccine-school-pressure/)
- [05后女生的隐私与消费观](https://dujeongil-galaxy.github.io/privacy-and-consumption/)

### 数据 · 观察 · 随笔

- [车载 ETC 与 NOA 收费对比](https://dujeongil-galaxy.github.io/etc-fee-comparison/)
- [双休购 ShuangxiuGo](https://dujeongil-galaxy.github.io/shuangxiugou/)
- [婚恋数据溯源核查](https://dujeongil-galaxy.github.io/dating-data-factcheck/)
- [哈韩的一个理由](https://dujeongil-galaxy.github.io/why-i-like-korea/)
- [成都地铁 16 年](https://dujeongil-galaxy.github.io/chengdu-metro-16-years/)
- [当 手写中文提醒 遇上 跨服IP争议](https://dujeongil-galaxy.github.io/cross-border-etiquette-report/)

### 站点入口

- [站点首页](https://dujeongil-galaxy.github.io/) —— 同一账号下所有项目的入口

## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
