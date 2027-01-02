<div align="center">

# 集贤古籍工程

### 集天下贤士，校古今典籍

让浩如烟海的中国古籍，在众人合力下变成一套**可读、可校、可传**的电子版大典。

<br>

> **94 个仓库 · 93 部书 · 二十四史 3,171 卷 / 64,797 页 · 全部成品逾 13.7 万页**

</div>

---

## 书影

六部代表作扉页，竖排右起、棕色版框、书口鱼尾、钤印句读。图片随访客主题自动切换明暗。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/book-shadow-dark.png">
  <img alt="史记、汉书、后汉书、三国志、晋书、明史六部代表作扉页并排书影" src="images/book-shadow.png" width="100%">
</picture>

<details>
<summary>成品总目录（93 部书）</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/catalog-dark.png">
  <img alt="集贤古籍工程成品总目录：8 类 92 部书、13.7 万页，含道藏 10 部与佛藏 9 部" src="images/catalog.png" width="100%">
</picture>

全部书目、卷数与页数见下方各分类表；每部书的排版细节、验收成绩单与重编方法见其仓库 README。

</details>

---

## 我们做什么

古籍电子化，多数停在「能读」：横排、简体、白底黑字——内容在，书没了。

集贤古籍工程做的是**成品级竖排电子版**：不是扫描影印，而是每个字重新录入、重新断句、重新排版，尽可能还原古籍的阅读形态。

- 竖排右起，筒子页双半叶装帧
- 棕色版框与书口，书名章题合并于鱼尾下
- 正文每列 21 字，句读圆圈零宽悬挂
- 独立全书总目，页码从成品书口回查
- 经传分层（如春秋三传、素问经注、水经注经注），层级分明

技术栈为 XeLaTeX + xeCJK + flowfram，核心版式沉淀为 `zhvt-classic` 模板，**全部成品共用一套体例**。每条体例、每道工序都写成可复现的脚本与母本，后来者照着做即可。

## 缘起

「集贤」取自唐代**集贤殿书院**——朝廷聚天下贤士校雠典籍、搜辑遗书、辨章学术之所。千余年后，我们把这件事搬到 GitHub：不再限于一馆一阁，任何爱好者都能认领一部书、校一段文字、修一叶版式。

单靠一两人，一辈子也排不完一部《四库》。但如果把标点、校勘、LaTeX 排版、验收拆成可复制的工序，让更多人各认领一本、照样板施工，这个工程就能一点一点长成真正的资源库——这正是「集贤」二字的本意。

---

## 二十四史（24 部）

| # | 书名 | 卷数 | 页数 | 仓库 |
|--:|---|--:|--:|---|
| 1 | 史记 | 130 | 1,691 | [shiji-zhvt](https://github.com/jixian-guji/shiji-zhvt) |
| 2 | 汉书 | 120 | 2,166 | [hanshu-zhvt](https://github.com/jixian-guji/hanshu-zhvt) |
| 3 | 后汉书 | 120 | 2,342 | [houhanshu-zhvt](https://github.com/jixian-guji/houhanshu-zhvt) |
| 4 | 三国志 | 65 | 1,099 | [sanguozhi-zhvt](https://github.com/jixian-guji/sanguozhi-zhvt) |
| 5 | 晋书 | 130 | 3,236 | [jinshu-zhvt](https://github.com/jixian-guji/jinshu-zhvt) |
| 6 | 宋书 | 100 | 2,227 | [songshu-zhvt](https://github.com/jixian-guji/songshu-zhvt) |
| 7 | 南齐书 | 59 | 864 | [nanqishu-zhvt](https://github.com/jixian-guji/nanqishu-zhvt) |
| 8 | 梁书 | 56 | 794 | [liangshu-zhvt](https://github.com/jixian-guji/liangshu-zhvt) |
| 9 | 陈书 | 36 | 442 | [chenshu-zhvt](https://github.com/jixian-guji/chenshu-zhvt) |
| 10 | 魏书 | 130 | 2,701 | [weishu-zhvt](https://github.com/jixian-guji/weishu-zhvt) |
| 11 | 北齐书 | 50 | 571 | [beiqishu-zhvt](https://github.com/jixian-guji/beiqishu-zhvt) |
| 12 | 周书 | 50 | 715 | [zhoushu-zhvt](https://github.com/jixian-guji/zhoushu-zhvt) |
| 13 | 隋书 | 85 | 1,893 | [suishu-zhvt](https://github.com/jixian-guji/suishu-zhvt) |
| 14 | 南史 | 80 | 1,896 | [nanshi-zhvt](https://github.com/jixian-guji/nanshi-zhvt) |
| 15 | 北史 | 100 | 2,947 | [beishi-zhvt](https://github.com/jixian-guji/beishi-zhvt) |
| 16 | 旧唐书 | 200 | 5,405 | [jiutangshu-zhvt](https://github.com/jixian-guji/jiutangshu-zhvt) |
| 17 | 新唐书 | 225 | 4,625 | [xintangshu-zhvt](https://github.com/jixian-guji/xintangshu-zhvt) |
| 18 | 旧五代史 | 150 | 1,675 | [jiuwudaishi-zhvt](https://github.com/jixian-guji/jiuwudaishi-zhvt) |
| 19 | 新五代史 | 74 | 813 | [xinwudaishi-zhvt](https://github.com/jixian-guji/xinwudaishi-zhvt) |
| 20 | 宋史 | 496 | 12,433 | [songshi-zhvt](https://github.com/jixian-guji/songshi-zhvt) |
| 21 | 辽史 | 116 | 973 | [liaoshi-zhvt](https://github.com/jixian-guji/liaoshi-zhvt) |
| 22 | 金史 | 135 | 2,558 | [jinshi-zhvt](https://github.com/jixian-guji/jinshi-zhvt) |
| 23 | 元史 | 132 | 3,273 | [yuanshi-zhvt](https://github.com/jixian-guji/yuanshi-zhvt) |
| 24 | 明史 | 332 | 7,458 | [mingshi-zhvt](https://github.com/jixian-guji/mingshi-zhvt) |
| | **小计** | **3,171** | **64,797** | |

> 页数为成品 PDF 物理页实测值。个别仓库描述中的页数为「半叶」口径（约为物理页两倍），本表已统一。

## 编年与纪事（8 部）

| 书名 | 规模 | 页数 | 仓库 |
|---|--:|--:|---|
| 资治通鉴 | 294 卷 · 7 纪 | 7,177 | [zizhitongjian-zhvt](https://github.com/jixian-guji/zizhitongjian-zhvt) |
| 资治通鉴前编 | — | 109 | [zizhitongjian-qianbian-zhvt](https://github.com/jixian-guji/zizhitongjian-qianbian-zhvt) |
| 资治通鉴后编 | 184 卷 | 1,004 | [zizhitongjian-houbian-zhvt](https://github.com/jixian-guji/zizhitongjian-houbian-zhvt) |
| 资治通鉴外纪 | — | 375 | [zizhitongjian-waiji-zhvt](https://github.com/jixian-guji/zizhitongjian-waiji-zhvt) |
| 续资治通鉴 | 2 纪 | 6,274 | [xuzizhitongjian-zhvt](https://github.com/jixian-guji/xuzizhitongjian-zhvt) |
| 续资治通鉴长编 | 520 卷 | 18,315 | [xuzizhitongjian-changbian-zhvt](https://github.com/jixian-guji/xuzizhitongjian-changbian-zhvt) |
| 续资治通鉴长编拾补 | 60 卷 | 2,246 | [xuzizhitongjian-changbianshubu-zhvt](https://github.com/jixian-guji/xuzizhitongjian-changbianshubu-zhvt) |
| 通鉴纪事本末 | 42 卷 · 纪事本末体 | 4,316 | [tongjianjishibenmo-zhvt](https://github.com/jixian-guji/tongjianjishibenmo-zhvt) |
| 清史稿 | 529 卷 · 10 册 + 总目 | — | [qingshigao-zhvt](https://github.com/jixian-guji/qingshigao-zhvt) |

## 诸子百家与地理（20 部）

| 书名 | 规模 | 页数 | 仓库 |
|---|--:|--:|---|
| 水经注 | 40 卷 · 2 册 + 总目 + 全本 · 三层分层 | 757 | [shuijingzhu-zhvt](https://github.com/jixian-guji/shuijingzhu-zhvt) |
| 读史方舆纪要 | 130 卷 · 26 册 + 总目 | 7,515 | [dushifangyujiyao-zhvt](https://github.com/jixian-guji/dushifangyujiyao-zhvt) |
| 徐霞客游记 | 46 篇 · 4 册 + 总目 + 全本 | 1,373 | [xuxiake-zhvt](https://github.com/jixian-guji/xuxiake-zhvt) |
| 孟子 | 七篇十四卷 | 103 | [mengzi-zhvt](https://github.com/jixian-guji/mengzi-zhvt) |
| 四书 | 论语 / 孝经 / 中庸 + 大学三版 | 130 | [sishu-zhvt](https://github.com/jixian-guji/sishu-zhvt) |
| 庄子 | 33 篇 | 178 | [zhuangzi-zhvt](https://github.com/jixian-guji/zhuangzi-zhvt) |
| 列子 | 8 卷 | 85 | [liezzi-zhvt](https://github.com/jixian-guji/liezzi-zhvt) |
| 韩非子 | 20 卷 55 篇 | 301 | [hanfeizi-zhvt](https://github.com/jixian-guji/hanfeizi-zhvt) |
| 荀子 | 32 篇 | 200 | [xunzi-zhvt](https://github.com/jixian-guji/xunzi-zhvt) |
| 墨子 | 15 卷 59 篇 | 226 | [mozi-zhvt](https://github.com/jixian-guji/mozi-zhvt) |
| 管子 | 24 卷 86 篇 | 366 | [guanzi-zhvt](https://github.com/jixian-guji/guanzi-zhvt) |
| 吕氏春秋 | 26 卷 138 篇 | 302 | [lvshichunqiu-zhvt](https://github.com/jixian-guji/lvshichunqiu-zhvt) |
| 淮南子 | 21 卷 | 340 | [huainanzi-zhvt](https://github.com/jixian-guji/huainanzi-zhvt) |
| 盐铁论 | 60 篇 | 146 | [yantielun-zhvt](https://github.com/jixian-guji/yantielun-zhvt) |
| 晏子春秋 | 8 卷 215 章 | 124 | [yanzi-zhvt](https://github.com/jixian-guji/yanzi-zhvt) |
| 抱朴子 | 内篇 20 卷 + 附录 | 235 | [baopuzi-zhvt](https://github.com/jixian-guji/baopuzi-zhvt) |
| 孙子 | 13 篇 | 22 | [sunzi-zhvt](https://github.com/jixian-guji/sunzi-zhvt) |
| 吴子 | 6 篇 | 18 | [wuzi-zhvt](https://github.com/jixian-guji/wuzi-zhvt) |
| 六韬 | 6 卷 60 篇 | 62 | [liutao-zhvt](https://github.com/jixian-guji/liutao-zhvt) |
| 山海经 | 18 卷 | 109 | [shanhaijing-zhvt](https://github.com/jixian-guji/shanhaijing-zhvt) |

## 经部（2 部）

| 书名 | 规模 | 页数 | 仓库 |
|---|--:|--:|---|
| 春秋三传 | 左氏 / 公羊 / 谷梁 · 经传分层 | 1,261 | [chunqiu-zhvt](https://github.com/jixian-guji/chunqiu-zhvt) |
| 黄帝内经素问 | 81 篇 · 经注分层 | 960 | [suwen-zhvt](https://github.com/jixian-guji/suwen-zhvt) |

## 集部与笔记小说（16 部）

| 书名 | 规模 | 页数 | 仓库 |
|---|--:|--:|---|
| 古文观止 | 十二卷 · 2 册 + 总目 | 341 | [guwenzhi-zhvt](https://github.com/jixian-guji/guwenzhi-zhvt) |
| 战国策 | 十二卷 · 2 册 + 总目 | 341 | [zhanguoce-zhvt](https://github.com/jixian-guji/zhanguoce-zhvt) |
| 梦溪笔谈 | 26 卷 + 补 + 续 | 284 | [mengxibitan-zhvt](https://github.com/jixian-guji/mengxibitan-zhvt) |
| 唐诗纪事 | 81 卷 | 1,082 | [tangshijishi-zhvt](https://github.com/jixian-guji/tangshijishi-zhvt) |
| 搜神记 | — | 155 | [soushenji-zhvt](https://github.com/jixian-guji/soushenji-zhvt) |
| 陶庵梦忆 | — | 169 | [taoanmengyi-zhvt](https://github.com/jixian-guji/taoanmengyi-zhvt) |
| 北梦琐言 | — | 235 | [beimengsuoyan-zhvt](https://github.com/jixian-guji/beimengsuoyan-zhvt) |
| 剧谈录 | 2 卷 | 80 | [jutanhui-zhvt](https://github.com/jixian-guji/jutanhui-zhvt) |
| 苕溪渔隐丛话 | — | 965 | [tiaoxiyuyin-zhvt](https://github.com/jixian-guji/tiaoxiyuyin-zhvt) |
| 万历野获编 | — | 1,405 | [wanliyehuobian-zhvt](https://github.com/jixian-guji/wanliyehuobian-zhvt) |
| 商君書 | 26 篇 · 约 1.98 万字 | 56 | [shangjushu-zhvt](https://github.com/jixian-guji/shangjushu-zhvt) |
| 公孫龍子 | 6 篇 · 约 3,152 字 | 12 | [gongzilongzi-zhvt](https://github.com/jixian-guji/gongzilongzi-zhvt) |
| 道德經 | 81 章 · 约 5,454 字 | 30 | [daodejing-zhvt](https://github.com/jixian-guji/daodejing-zhvt) |
| 潛夫論 | 10 卷 36 篇 · 约 4.52 万字 | 128 | [qianfuzhuan-zhvt](https://github.com/jixian-guji/qianfuzhuan-zhvt) |
| 慎子 | 8 篇 · 约 6,204 字 | 20 | [shenzi-zhvt](https://github.com/jixian-guji/shenzi-zhvt) |
| 昭明文選 | 48 类 · 463 章题 + 总目 | 1,002 | [wenxuan-zhvt](https://github.com/jixian-guji/wenxuan-zhvt) |

## 道藏（10 部）

| 书名 | 规模 | 页数 | 仓库 |
|---|--:|--:|---|
| 雲笈七籤 | 四册 · 道教类书 | 2,424 | [yunjiqiqian-zhvt](https://github.com/jixian-guji/yunjiqiqian-zhvt) |
| 沖虛至德真經解 | 20 卷 20 篇 | 248 | [chongxuzhidezhenjingjie-zhvt](https://github.com/jixian-guji/chongxuzhidezhenjingjie-zhvt) |
| 南華真經 | 33 篇 | 181 | [nanhuazhenjing-zhvt](https://github.com/jixian-guji/nanhuazhenjing-zhvt) |
| 周易參同契 | 目录 3 条 | 20 | [zhouyicantongqi-zhvt](https://github.com/jixian-guji/zhouyicantongqi-zhvt) |
| 悟真篇 | 目录 34 条 · 篇目独占半叶 | 49 | [wuzhenpian-zhvt](https://github.com/jixian-guji/wuzhenpian-zhvt) |
| 抱朴子外篇 | 50 卷 2 篇 | 238 | [baopuziwaipian-zhvt](https://github.com/jixian-guji/baopuziwaipian-zhvt) |
| 文子纘義 | 目录 25 条 | 185 | [wenzizuanyi-zhvt](https://github.com/jixian-guji/wenzizuanyi-zhvt) |
| 碧苑壇經 | 目录 29 条 | 126 | [biyuantanjing-zhvt](https://github.com/jixian-guji/biyuantanjing-zhvt) |
| 神仙傳 | 目录 95 条 · 每传独占半叶 | 115 | [shenxianzhuan-zhvt](https://github.com/jixian-guji/shenxianzhuan-zhvt) |
| 黃帝陰符經注 | 3 卷 5 章 | 20 | [huangdiyinfujingzhu-zhvt](https://github.com/jixian-guji/huangdiyinfujingzhu-zhvt) |
> 道藏与佛藏共 19 部每仓均含**繁体正本**与**简体快照**两套成品，页数为繁体正本正文页实测值（另各有独立封面总目）；书口章题统一用完整书名。

## 佛藏（9 部）

| 书名 | 规模 | 页数 | 仓库 |
|---|--:|--:|---|
| 五燈會元 | 20 卷 · 藏外全本 | 1,828 | [wudenghuiyuan-zhvt](https://github.com/jixian-guji/wudenghuiyuan-zhvt) |
| 指月錄 | 32 卷 · 续藏经本 | 1,306 | [zhiyuelu-zhvt](https://github.com/jixian-guji/zhiyuelu-zhvt) |
| 景德傳燈錄 | 30 卷 · CBETA 本 | 1,042 | [jingdechuandenglu-zhvt](https://github.com/jixian-guji/jingdechuandenglu-zhvt) |
| 高僧傳 | 14 卷 · CBETA 本 | 356 | [gaosengzhuan-zhvt](https://github.com/jixian-guji/gaosengzhuan-zhvt) |
| 續高僧傳 | 30 卷 · CBETA 本 | 959 | [xugaosengzhuan-zhvt](https://github.com/jixian-guji/xugaosengzhuan-zhvt) |
| 宋高僧傳 | 30 卷 · CBETA 本 | 667 | [songgaosengzhuan-zhvt](https://github.com/jixian-guji/songgaosengzhuan-zhvt) |
| 大明高僧傳 | 8 卷 · CBETA 本 | 118 | [daminggaosengzhuan-zhvt](https://github.com/jixian-guji/daminggaosengzhuan-zhvt) |
| 海東高僧傳 | 2 卷 · CBETA 本 | 31 | [haidonggaosengzhuan-zhvt](https://github.com/jixian-guji/haidonggaosengzhuan-zhvt) |
| 大方廣佛華嚴經 | 60 卷 · 晋译本 | 1,458 | [dafangguangfohuayanjing-zhvt](https://github.com/jixian-guji/dafangguangfohuayanjing-zhvt) |
> 道藏与佛藏共 19 部每仓均含**繁体正本**与**简体快照**两套成品，页数为繁体正本正文页实测值（另各有独立封面总目）；书口章题统一用完整书名。


## 注音别册（2 部）

上述成品统一为竖排无拼音体例；下列为**横排注音别册**——横读左起、逐字标注拼音、每分句居中，属同一工程下的另一条产品线。

| 书名 | 规模 | 页数 | 仓库 |
|---|--:|--:|---|
| 诗经 | 305 篇 · 六卷 · 逐字注音 | 506 | [shijing-zhvt](https://github.com/jixian-guji/shijing-zhvt) |
| 楚辞 | 65 篇 · 17 之什 · 逐字注音 | 425 | [chuci-zhvt](https://github.com/jixian-guji/chuci-zhvt) |

> 另有列女传（lienvzhuan-zhvt）为私有仓库，不在此公开列出。

---

## 如何参与

1. **认领一本书**：在本组织 Issues 按模板开一条「认领」issue——书名、底本来源与授权状态、计划体例、规模估计；维护者确认后开工，避免撞车。
2. **自备底本**：古籍原文属公有领域，但**现代整理本**（标点、分段、校勘成果）有著作权。请确认所用底本可合法使用；底本 `.txt` 不入库。
3. **照样板排版**：fork 任一仓库，改生成器，跑通「底本 → tex → xelatex×2 → 目录回查 → 装配 → 验收」全链路。
4. **提交 PR**：附成品 PDF、母本、脚本、复现说明与验收结果，逐项自查零丢字、零空白页、页码一致、字体内嵌。

验收口径为**像素级比对**：成品与参考版同页 150dpi 渲染后逐像素求差，差异像素为零才算等价复现。

## 版权与字体

- 古籍原文属公有领域；仓库 `.tex` 所录文字以公版原文为底，句读由本项目独立整理，未复制现代点校出版物的文本与标点。
- 排版源码与成品 PDF 以 **CC BY-NC-SA 4.0** 授权发布。
- `zhvt-classic.cls` 等模板版权归原作者，按其自有声明授权（个人学习研究免费，经营使用需联系原作者）。
- 字体不随仓库分发：源明体 GenRyuMin2TW（开源可下载）、黑体 / 仿宋（Windows 系统字体）、方正小篆体（商业，需自行合法获取）。**成品 PDF 已内嵌字体，阅读零依赖。**
- 底本 `.txt` 一律不入库。

---

<div align="center">

**集天下贤士，校古今典籍。**

GitHub · [jixian-guji](https://github.com/jixian-guji)

</div>
