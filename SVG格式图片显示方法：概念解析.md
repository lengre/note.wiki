Qt的XML模块支持两种XML解析方法，DOM和SAX。其中，DOM方法将XML文件表示为一棵树，便于随机访问其中的节点，但消耗内存相对多一些。而SAX是一种事件驱动的XML API，速度快，但不便于随机访问任意节点。因此，通常根据实际应用选用合适的解析方法。这里只介绍DOM使用方法。

文档对象模型(Document Object Model，DOM)是W3C开发的独立于平台和语言的接口，它可以使程序和脚本能够动态地存取和更新XML文档的内容、结构和风格。

DOM在内存中将XML文件表示为一棵树，用户通过API可以随意地访问树的任意节点内容。在Qt中，XML文档自身用QDomDocument表示，所有的节点类都从QDomNode继承。

下面通过实现一个读取SVG文件中的部分绘图元素绘制其图形的例子，介绍DOM的应用。SVG文件是利用XML表示的矢量图形文件，每种图形都用XML标签表示。例如，在sVG中画折线的标签如下:

> <polyline fill="none" stroke="#88888" storke-width="2" points="100,200,100,100"/

其中,
* polyline:表示绘制折线
* fill:属性表示填充
* stroke:表示画笔颜色
* stroke-width:表示画笔宽度
* points:表示折线的点

Graphics View (图形视图)框架结构取代了之前版本中的QCanvas模块，它提供基于图元的模型/视图编程，类似于QtInterView的模型/视图结构，只是这里的数据是图形。