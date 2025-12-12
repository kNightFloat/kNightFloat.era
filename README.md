# kNightFloat.era

kNightFloat.era is a new era demonstrating how I think.

<center>
<img src="appendix/NightFloat.jpg" width=60%>
<br>
代码 - 知识 - 工程 - 诗歌 - 文档 - 圣骑士 - 夜航船 - 浮点 - 设备
</center>

## Name? 名从何来

天下学问, 惟[夜航船](https://zh.wikipedia.org/wiki/%E5%A4%9C%E8%88%AA%E8%88%B9)中最难对付。"澹台明灭, 尧舜大禹"。然吾不知"夜航船"之英译, 仅能眼前肤浅一翻译: `NightFloat`。

After I entered my PHD career, a group mate called `刘宇飞` taught me some programming rules. One of them stuck in my mind is that a const variable should begin with the character `k`. Obviously, the org would be a long-run project which shouldn't be killed up half-way. Thus I put a `k` before `NightFloat` to remind me of such belief.

巧合的是, `Knight`是骑士的意思。在我初中里读过[今何在](https://zh.wikipedia.org/wiki/%E4%BB%8A%E4%BD%95%E5%9C%A8)写的《悟空传》, 他有另一本书《若星汉天空》则鲜有人知。里面的骑士 "康德" 是一个亡灵骑士, 一直与内心的欲念做斗争--我坚信这也是我落笔时, 世上无数人内心的写照。

When it comes to `Float`, the word `Flow` is also OK. However, this is a `GPGPU`'s era. `Float32` is much faster than `Float64` on NVIDIA's GPU (BTW, I use [Intel B580](https://en.wikipedia.org/wiki/Intel_Arc)). The word `Float` can be referred to data type in programming.

我是一个学流体出身的人, 第一个教我流体力学的老师和我们吟诗作对:

> 曲水流觞, 横槊赋诗。取诸怀抱, 悟言一室之内; 因寄所托, 放浪形骸之外。

学流体的老师多少都很有个性, 这是他们能成事儿的原因; 也是他们脱离一些东西的原因。但无论如何, 我也是一个选择学习流体的人--既如此, 应该从[克努森数](https://en.wikipedia.org/wiki/Knudsen_number)那个假想的真实的尺度开始, 重新用**夜航船**构筑我心中的帝国。

Let's come to an era of `kNightFloat`.

## What's `kNightFloat`? 内涵几何

Generally speaking, I have 2 main repos' types.

1. 代码 / 代码文档:
   1. `EtherXXX`: *理论基础库*, 取[以太](https://en.wikipedia.org/wiki/Aether_(classical_element))作典故, 每个库都是地基, 是偏**理论**的**稳定**库, 可能库底层会有相互依赖, 故名之
   2. `BabelXXX`: *功能应用库*, 取[巴别塔](https://en.wikipedia.org/wiki/Tower_of_Babel)作典故, 拼接`Ether`为地基来做的面向实际应用的库, 偏工程**应用**的库, `聚沙成塔`--`聚 Ether 作 Babel`, 故名之
   3. `IcarusXXX`: *测试开拓库*, 取[伊卡洛斯](https://en.wikipedia.org/wiki/Icarus)作典故, 因为是大胆想法的测试库, 随时有风险并遭遇废弃, 与`Icarus`精神一致, 同时该`repo`会配以变动频繁的文档, 是**实验性**的库, 随时可能向`EtherXXX`或`BabelXXX`库转换, 故名之
   4. `NymphsXXX`: *知识代码库*, 取[宁芙](https://en.wikipedia.org/wiki/Nymph)作典故, 因宁芙出没于自然, 且幻化出许多景观风貌, 取其用意作知识型代码仓库, 故名之
2. 诗词 / 文章评论:
   1. `QuYuanXXX`: *逻辑杂文库*, 取[屈原](https://en.wikipedia.org/wiki/Qu_Yuan)作典故, 该库存放社会观察与社会评论, 以共产党员的身份+唯物主义辩证法的思考观察世间百态, 故名之
   2. `GhostPoetryXXX`: *散装诗词库*, 取[李贺](https://en.wikipedia.org/wiki/Li_He)作典故, 因为李贺诗文神鬼, 又有"诗袋"作典故, 该库存放各类诗歌以及诗歌背后的故事。故名之
   3. `PhoenixXXX`: *故事文章库*, 取[孔子](https://en.wikipedia.org/wiki/Confucius)作典故, "楚狂接舆, 唱曰: 凤兮凤兮, 何德之衰?", 另`phoenix`有凤凰之意, 在[逆转裁判](https://en.wikipedia.org/wiki/Ace_Attorney)中也是主角[成步堂龙一](https://en.wikipedia.org/wiki/Phoenix_Wright)的英文名, 有多多重含义, 也隐喻该库具有, 故名之
   4. `YuKouXXX`: *文理幻想库*, 取[列御寇](https://en.wikipedia.org/wiki/Lie_Yukou)作典故, "列子御风而行", 横跨文理, 行世间之非常事——故名之

## 技术栈 & Docs

我向往的技术站, 其实手里只消有三板斧: `C++26`, `LaTeX`, `Jupyter+Python`。有不少人玩软硬件跟玩玩具似的, 那是我一辈子学不来的轻松。

我能力较弱, 更多的精力在思考没用的东西。也对许多新事物感兴趣: 因此我给自己选择的技术栈如下:

- 以`Julia`语言构建基本生态圈
- 以`Python`语言构建外围生态圈(尤其是人工智能相关, [pytorch](https://pytorch.org/)生态太好了, 没必要死磕[Flux.jl](https://github.com/FluxML/Flux.jl)`)
- 必要时选用`C`语言构建二进制可执行文件与动态链接库, 非必要不使用

当然必要的`Docs`也是有必要的, 我选取的编写方式如下:

- 以`Typst`编写绝大部分文档(无特化情况下, 均采用`Typst`)
- 以`Markdown`编写需要在社交媒体上传播的文档
- 以`LaTeX`编写绝对严肃的文档, 非必要不使用

有时候, 我也需要使用白板来呈现我的思维过程: 尽管`tikz`很自由, 但终究是`不便之物`。因此我选取如下技术栈:

- 以[`Xournal++`](https://xournalpp.github.io/)为主, 作为手写草稿纸
- 以[`RNote`](https://github.com/flxzt/rnote)为辅, 作为手写白板

## More Questions & 施工中

...to be continued.