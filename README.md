# kNightFloat.era

kNightFloat.era is a new era demonstrating how I think.

## What's `kNightFloat`?

Generally speaking, I have 2 main repos' types.

1. 代码:
   1. `EtherXXX`: 基础库, 取`以太`作典故, 每个库都是地基, 用以`聚沙成塔`
   2. `BabelXXX`: 功能库, 取`巴别塔`作典故, 用`Ether`为地基来做的面向实用的库
   3. to be continued...
2. 文档:
   1. to be continued...

## Name ? 名从何来

天下学问, 惟**夜航船**中最难对付。"澹台明灭, 尧舜大禹"。然吾不知"夜航船"之英译, 仅能眼前肤浅一翻译: `NightFloat`。

After I entered my PHD career, a group mate called `刘宇飞` taught me some programming rules. One of them stuck in my mind is that a const variable should begin with the character `k`. Obviously, the org would be a long-run project which shouldn't be killed up half-way. Thus I put a `k` before `NightFloat` to remind me of such belief.

巧合的是, `Knight`是骑士的意思。在我初中里读过今何在写的《悟空传》, 他有另一本书《若星汉天空》则鲜有人知。里面的骑士 "康德" 是一个亡灵骑士, 一直与内心的欲念做斗争--我坚信这也是我落笔时, 世上无数人内心的写照。

When it comes to `Float`, the word `Flow` is also OK. However, this is a `GPGPU`'s era. `Float32` is much faster than `Float64` on NVIDIA's GPU (BTW, I use Intel B580). The word `Float` can be referred to data type in programming.

我是一个学流体出身的人, 第一个教我流体力学的老师和我们吟诗作对:

> 曲水流觞, 横槊赋诗。取诸怀抱, 悟言一室之内; 因寄所托, 放浪形骸之外。

学流体的老师多少都很有个性, 这是他们能成事儿的原因; 也是他们脱离一些东西的原因。但无论如何, 我也是一个选择学习流体的人--既如此, 应该从`克努森数`那个并不真实的尺度开始, 重新用**夜航船**构筑我心中的帝国。

Let's come to an era of `kNightFloat`.

## 技术栈 & Docs

`刘宇飞`师兄手里有三板斧: `C++26`, `LaTeX`, `Jupyter`。他玩软硬件跟玩玩具似的, 那是我一辈子学不来的轻松。

我能力较弱, 更多的精力在思考没用的东西。也对许多新事物感兴趣: 因此我给自己选择的技术栈如下:

- 以`Julia`语言构建基本生态圈
- 以`Python`语言构建外围生态圈(尤其是人工智能相关, `pytorch`生态太好了, 没必要死磕`Flux.jl`)
- 必要时选用`C`语言构建二进制可执行文件与动态链接库, 非必要不使用

当然必要的`Docs`也是有必要的, 我选取的编写方式如下:

- 以`Typst`编写绝大部分文档(无特化情况下, 均采用`Typst`)
- 以`Markdown`编写需要在社交媒体上传播的文档
- 以`LaTeX`编写绝对严肃的文档, 非必要不使用

有时候, 我也需要使用白板来呈现我的思维过程: 尽管`tikz`很自由, 但终究是`不便之物`。

## More Questions...

...to be continued.