# CC-DVCD · 中餐烹饪视频密集描述数据集

*Chinese Cooking Dense Video Captioning Dataset*

CC-DVCD 面向中餐烹饪视频的事件定位、中文密集描述和结构化菜谱生成。每个标注条目将一段视频的起止时间与一条中文操作描述对应起来，能够沿原视频时间轴查看食材处理、调味、烹煮和装盘等步骤。

本页开放浏览 **3 道菜、25 条事件标注**。公开样例从研究用素材中选取，时间段和描述经画面对照整理，用于展示数据格式。**完整研究数据需申请访问。**

## 样例一览

| 视频 | 时长 | 示例事件 | 样例内容 |
| --- | ---: | ---: | --- |
| 黄豆焖鸡爪 | 8 分 04 秒 | 9 | 修剪鸡爪、焯水、炒至上色、加入黄豆和收汁 |
| 螃蟹炒年糕 | 3 分 32 秒 | 9 | 清理毛蟹、切面裹粉、煎炒和加入年糕焖煮 |
| 西兰花蒸蛋虾仁 | 4 分 03 秒 | 7 | 切洗西兰花、摆盘、放入鸡蛋和虾仁并上锅蒸制 |

### 看一个时间轴

下表为「西兰花蒸蛋虾仁」的全部 7 条公开标注。点击时间段可跳转至公开视频的对应位置。时长和时间戳采用整数秒。

| 视频时间（秒） | 中文描述 |
| --- | --- |
| [39–79](https://www.youtube.com/watch?v=5sIY7Fx_wVs&t=39s) | 将西兰花切成小朵，再把较大的花梗剪小。 |
| [87–119](https://www.youtube.com/watch?v=5sIY7Fx_wVs&t=87s) | 将西兰花放入水中揉洗，再换清水冲洗。 |
| [121–132](https://www.youtube.com/watch?v=5sIY7Fx_wVs&t=121s) | 将西兰花小朵沿盘边摆成一圈。 |
| [133–147](https://www.youtube.com/watch?v=5sIY7Fx_wVs&t=133s) | 在盘中央倒入调味料，撒入胡椒粉，用勺子搅匀。 |
| [149–166](https://www.youtube.com/watch?v=5sIY7Fx_wVs&t=149s) | 在西兰花围成的圆圈内逐个打入鸡蛋。 |
| [167–181](https://www.youtube.com/watch?v=5sIY7Fx_wVs&t=167s) | 将剥好的虾仁分开放在鸡蛋之间。 |
| [190–200](https://www.youtube.com/watch?v=5sIY7Fx_wVs&t=190s) | 将装好食材的盘子放入蒸锅，蒸至鸡蛋凝固、虾仁变色。 |

## 标注格式

查看 [3 条公开样例的完整 JSON](examples.json)。顶层键为公开样例编号，每条记录包含以下字段。

| 字段 | 含义 |
| --- | --- |
| `title` | 菜名 |
| `duration` | 本地标注所用视频的时长，向上取整到秒 |
| `timestamps` | 每个事件的 `[开始秒, 结束秒]`，按视频顺序排列 |
| `sentences` | 逐事件中文描述，与 `timestamps` 按位置一一对应 |
| `source_url` | 核对后的原视频链接。为 `null` 时，公开材料只提供该样例的时间段和描述 |

样例材料包含事件时间戳和中文描述。原视频由来源平台及其权利人提供。

## 申请完整数据

如需用于学术研究或复现论文实验，请联系数据负责人卢振鹏（[2086658409@qq.com](mailto:2086658409@qq.com?subject=CC-DVCD%20数据访问申请)），邮件主题请注明 **CC-DVCD 数据访问申请**。正文请简述：

1. 申请人姓名、单位及可联系的邮箱。
2. 研究项目与预期用途。
3. 所需材料，例如事件标注、视频来源索引或训练、验证和测试划分。

课题组将根据申请确认可提供的材料、访问方式和使用范围。请按获准范围使用，并在研究成果中注明数据来源。完整研究材料的再分发需事先获得许可。

## Associated work

于重重、卢振鹏、陈贺飞、赵霞、吴静珠。《中餐烹饪视频的大语言模型增强多模态密集描述与菜谱生成方法》。

CC-DVCD pairs temporal segments with Chinese descriptions of cooking actions. This repository provides three illustrative examples with 25 event captions. For academic access to the full dataset, email Lu Zhenpeng at [2086658409@qq.com](mailto:2086658409@qq.com?subject=CC-DVCD%20Dataset%20Access%20Request) with your affiliation, research purpose, and a list of the materials you need.
