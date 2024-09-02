# 以下文章为正文的补充，按照顺序阅读即可

## [1. 关于评论区地毯式炸链现象的一些测试及初步猜想](https://github.com/cenglin123/SteganographierGUI/wiki/%E5%85%B3%E4%BA%8E%E8%AF%84%E8%AE%BA%E5%8C%BA%E5%9C%B0%E6%AF%AF%E5%BC%8F%E7%82%B8%E9%93%BE%E7%8E%B0%E8%B1%A1%E7%9A%84%E4%B8%80%E4%BA%9B%E6%B5%8B%E8%AF%95%E5%8F%8A%E5%88%9D%E6%AD%A5%E7%8C%9C%E6%83%B3)

<h3 class="post-title-line-primary">摘要：</h3><p>本文对一个<a href="https://cangku.moe/archives/210844" target="_blank" rel="noreferrer noopener">仓库投稿</a>下方评论区分享链接地毯式炸链现象进行了初步研究，通过三轮控制变量的对照试验，采集了共24个样本。试验证实了百度网盘存在非程序正义审核的现象，强行判定加密文件违规。测试表明，隐写文件相比传统加密手段展现出了更强的抗审查优势，在人工复核环节有机会被放过。</p><p>文章还讨论了此投稿评论区可能存在不断举报分享链接的机器人账号，导致地毯式炸链。针对大体积资源分享，本文建议采用单元式分散分享方式，并通过模仿正常文件特征码分布来优化隐写文件的混淆效果，进一步降低隐写文件被判定为可疑的概率。经过改进，隐写文件的存活率甚至优于普通正常文件。</p><p>本文初步揭示了百度网盘审核机制的特点，为后秒传时代的资源分享提供了新的思路，对传火补档工作应该具有一定的指导意义。</p>

## [2. 网盘资源分享的几种安全级别、审核与举报原理、分享建议](https://github.com/cenglin123/SteganographierGUI/wiki/%E7%BD%91%E7%9B%98%E8%B5%84%E6%BA%90%E5%88%86%E4%BA%AB%E7%9A%84%E5%87%A0%E7%A7%8D%E5%AE%89%E5%85%A8%E7%BA%A7%E5%88%AB%E3%80%81%E5%AE%A1%E6%A0%B8%E4%B8%8E%E4%B8%BE%E6%8A%A5%E5%8E%9F%E7%90%86%E3%80%81%E5%88%86%E4%BA%AB%E5%BB%BA%E8%AE%AE)

<h3 class="post-title-line-primary">摘要：</h3><p><span style="font-size:16px;">根据近期对网盘分享的种种策略的<a href="https://cangku.moe/archives/211857" target="_blank" rel="noreferrer noopener">测试</a>，以及</span><a href="https://cangku.moe/archives/211944" target="_blank" rel="noreferrer noopener"><span style="font-size:16px;">传火呼吁</span></a><span style="font-size:16px;">，本人尝试整理总结了网盘分享的不同安全级别，以及百度网盘的审核、举报相关的细节说明，然后给出了<strong>根据风险级别选择分享安全级别</strong>的建议，希望能对大家有所帮助。</span></p>

## [3. 如何应对资源倒卖者（倒狗）的举报 - 百度云篇](https://github.com/cenglin123/SteganographierGUI/wiki/%E5%A6%82%E4%BD%95%E5%BA%94%E5%AF%B9%E8%B5%84%E6%BA%90%E5%80%92%E5%8D%96%E8%80%85%EF%BC%88%E5%80%92%E7%8B%97%EF%BC%89%E7%9A%84%E4%B8%BE%E6%8A%A5-%E2%80%90-%E7%99%BE%E5%BA%A6%E4%BA%91%E7%AF%87)

<h3 class="post-title-line-primary">摘要</h3><p>在前述 <a href="https://github.com/cenglin123/IPFS-tutorial" target="_blank" rel="noreferrer noopener"><strong>IPFS 文章</strong></a><sup>[1] </sup>中，我们讨论分析了分享炸链的主要原因是资源倒卖者的举报。</p><p>本文尝试进一步探讨了资源倒卖者（俗称"倒狗"） 在百度云平台上举报的行为逻辑和技术路线，以及其应对方法。通过对倒卖者行为模式的长期观察和一系列对照试验，本文揭示了倒卖者可能采用的技术路线，包括自动化爬虫和人工操作相结合的方法。试验发现，隐写技术结合特定的申诉策略可有效对抗倒卖者的举报。此外，本文提出了基于文字识别和逻辑推理的新型反爬验证码方案，以增加倒卖者的操作成本。研究结果表明，采用隐写文件、实施提取码反爬处理、适时申诉保住分享链接的情况下换源等综合策略，可以在保护资源分享的同时，有效降低被炸链的风险。</p><p>本文可以为在线资源分享社区安全分享以及应对恶意举报问题提供一些理论基础和实际建议。</p>