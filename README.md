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

一个单页伦理辨析站点：一边是失去女儿的母亲，一边是命悬一线的嫌疑人，医生的救治判断该依据什么。

## 页面结构

| 区块 | 内容 |
| --- | --- |
| 情境设定 | 丧亲的母亲、急诊台上的嫌疑人、医生手里的抢救决定 |
| 01 滑坡边界与权力分工 | 救治标准按身份滑动会朝所有方向滑动；判定坏人不属于医院的职权 |
| 02 程序正义与生命伦理 | 未经法庭审判不得认定有罪；生命神圣论要求医护人员全力抢救 |
| 03 角色边界与共情立场 | 医院是医院、法院是法院；但不能要求丧亲的母亲当场冷静 |
| 综合权衡 | 救治依据、定罪依据、伦理底线、情感空间四条落点 |
| 投票与投稿 | 每条观点可表态；投票与观点可通过 Issue 提交入库 |

## 互动是怎么打通的

页面是纯静态站点，没有后端。

- 投票先写进浏览器 localStorage，只在本机可见；
- 每条观点下的「提交到 GitHub」会带好标题与正文，打开仓库的 Issue 新建页；
- 「提交新观点」走 Issue 表单模板，字段包含主张、论证、来源与不人身攻击确认；
- 入库的 Issue 由站长人工整理后收录进页面。

## 本地预览

直接双击 `index.html`，或：

```bash
python -m http.server 8080
```

## 部署

GitHub Pages，`main` 分支根目录发布，含 `.nojekyll`，无需构建。
*（内容由AI生成，仅供参考）*
