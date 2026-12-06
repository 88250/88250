### 我和妻子的开源生活

我和我的妻子 [Vanessa](https://github.com/Vanessa219) 从 2009 年开始编写开源软件，其中我们一直在维护的 Solo 项目到现在已经有 10 年了。我们的创作领域主要围绕博客和社区系统开展，我们一直在努力实现 [B3log 构思 - 分布式社区网络](https://ld246.com/article/1546941897596)。

2018 年初，我和 Vanessa 从公司离职，正式开始了“全职做开源、自由职业者”的创业生涯。我们建立了一家公司，主要产品是 Sym 社区系统，它的[社区版](https://github.com/88250/symphony)是完全开源的，个人可基于其开源协议免费使用。另外，我们也运营着一个超过 5 万用户的社区[链滴](https://ld246.com)，作为 B3log 分布式社区网络的社区端节点。

最近我们开启了新项目[思源笔记](https://github.com/siyuan-note/siyuan)，这是一款本地离线优先的个人知识管理系统，支持细粒度块级引用和 Markdown 所见即所得，欢迎大家来试用和反馈。

对我和 Vanessa 来说，开源已经不仅仅只是一种爱好，更是一种生活方式，我们对这条“开源生活”之路的未来充满了信心。希望在这条路上我们能通过开源软件帮助到其他人，同时其他人也能帮助到我们。

开源连接你我，开源构建未来，让我们一起走进开源的世界！

### 我在 GitHub 上的统计

<a title="Hits" target="_blank" href="https://github.com/88250/88250"><img src="https://hits.b3log.org/88250/88250.svg"></a>

[![Github Stats](https://github-readme-stats.vercel.app/api?username=88250&theme=tokyonight&show_icons=true)](https://github.com/88250)

<!--events start -->

### 我在链滴的近期动态

每天自动刷新，最近更新时间：`2026-12-07 00:51:50`

📝 帖子 &nbsp; 💬 评论 &nbsp; 🗣 回帖 &nbsp; 🌙 清月 &nbsp; 👨‍💻 用户 &nbsp; 🏷️ 标签 &nbsp; ⭐️ 关注 &nbsp; 👍 赞同 &nbsp; 💗 感谢 &nbsp; 💰 打赏 &nbsp; 🗃 收藏

* 💗📝 [思源的 pdf 阅读器文字错位的](https://ld246.com/article/1796476898071)

  > [图片] 同一份 pdf 在思源打开文子和在 wps 打开显示效果不一样，有点错误，影响阅读 系统：Windows 11 家庭版 中文版 思源版本：v3.8.12
* 💬 [思源的 pdf 阅读器文字错位的](https://ld246.com/article/1796476898071/comment/1796567091442#comments)

  > 感谢提供 PDF。我们在第 28 页复现了文字错位和重叠，思源当前的 dev 版本也受影响。 已定位到 PDF.js 在处理这份 PDF 的仿宋字体时丢失了原始字宽。上游最新发布版和在线演示版都能复现。我们已提交原文件链接、第 28 页截图和原因分析。 [链接] 等 PDF.js 上游修复后，我们会跟进，将修复纳入思源 ..
* 💬 [文件名大小写引发同步失败](https://ld246.com/article/1796471549702/comment/1796538235911#comments)

  > 是的，就是这张，谢谢！调用栈里能看到 siyuan-property-manager 插件。方便的话，麻烦暂时只停用这个插件，再按之前的步骤试一次，看看点击智能体输入框时还会不会弹出缺块提示。
* 💬 [文件名大小写引发同步失败](https://ld246.com/article/1796471549702/comment/1796537311330#comments)

  > 感谢补充复现步骤和截图。截图已经确认，缺块提示来自 /api/block/getBlockInfo。目前怀疑是点击智能体输入框时，输入框里的临时段落被当成文档块查询，这也能解释为什么提示里的 ID 会变。 麻烦在「网络」里点开刚才报错的 getBlockInfo 请求，切到「启动器（Initiator）」标签，再贴一下 ..
* 💬 [在使用 tips 插件时出现错误](https://ld246.com/article/1795577276650/comment/1796526146980#comments)

  > 感谢反馈和录屏，已确认这是思源内置提示块的回车处理问题。在唯一的空白正文段落中按回车时，编辑器会尝试重复插入同一个段落，触发 block ID already exists。 修复已合入开发分支。修复后按回车会保留提示块，并将光标移到下方的新段落。已验证保存、撤销和重做。[链接]
* 💗💬 [在使用 tips 插件时出现错误](https://ld246.com/article/1795577276650/comment/1796523961501#comments)

  > @88250
* 💗📝 [在使用 tips 插件时出现错误](https://ld246.com/article/1795577276650)

  > [图片] [链接]
* 💬 [思源的 pdf 阅读器文字错位的](https://ld246.com/article/1796476898071/comment/1796520168168#comments)

  > 麻烦提供这份 pdf 以便我们能够分析问题 [链接]


<!--events end -->
