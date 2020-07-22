UIKit Layout
======

# Autolayout

Auto layout 是一种基于 constraints (内部基于 `layoutSubviews`)的，用来实现界面布局的，尤其是用于自适应布局的技术。布局的关键就是确定 size 和 position。

自动布局解决复杂UI的场景大体如下：

* 设备尺寸不同 （这方面确实比Android好很多，但是编写一款优秀的UI自适应的App真的不局限于机型的尺寸，接下来的场景你就明白，iOS和Android的UI布局复杂度要求其实差不多）
* iPadOS的多任务分屏时的布局。（分屏比例用户可以随意定哦，因此如果局限于设备屏幕大小来设计布局就太有局限了）
* 设备 Portrait 和 Landscape模式切换
* 字体大小调节
* 国际化支持
* 动态内容布局（为了美观，view的布局位置变化，view的数目也可能会变）

目前UI框架主流为UIKit、SwiftUI(其余访问RN、Week、Flutter不予讨论)。

在UIKit中UIView是基础，所有的界面元素都基于UIView。原则上只要我们设定的 constraints 能确定view的position和size就可以完成布局，但是还有一些关键的概念影响这自动布局比如intrinsic content size 和 priorities

主要有一下priorities：

* Constraint priorities
* Content hugging priorities (值越高越难被拉伸)
* Compression resistance priorities (值越高越难被压缩)

**在考虑 content hugging 和 compression resistance 时，想象成弹簧或者汽车减震器等可能有助于理解**

# Render loop

1. Update constraints: `updateConstraints()`,`setNeedsUpdateConstraints()`,`updateConstraintsIfNeeded()`
2. Layout: `layoutSubviews()`,`setNeedsLayout()`,`layoutIfNeeded()`
3. Display: `draw(_:)`,`setNeedsDisplay()`

<!--
* Manual layout
  * override `layoutSubviews`
* Autoresizing (the oldest way)
  * autoresizingMask (struts and spring)

Autoresizing是默认的布局方式，如果我们用代码的方式创建用autolayout的view，我们应该主动将autoresizing 禁止。而最新的基于`.storyboard`和`.xib`的view都用的是`autolayout`。
-->