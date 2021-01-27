Graphics View坐标基于笛卡儿坐标系，一个图元的场景具有X坐标和Y坐标。当使用没有变换的视图观察场景时，场景中的一个单元对应屏幕上的一个像素。

三个Graphics View基本类有各自不同的坐标系，场景坐标、视图坐标和图元坐标。Graphics View提供了三个坐标系统之间的转换函数。在绘制图形时，GraphicsView的场景坐标对应QPainter的逻辑坐标、视图坐标和设备坐标。

**1．场景坐标**

场景坐标是所有图元的基础坐标系统。场景坐标系统描述了顶层的图元，每个图元都有场景坐标和相应的包容框。场景坐标的原点在场景中心，坐标原点是X轴正方向向右，Y轴正方向向下。QGraphicsScene类的坐标系以中心（0，0）为原点。

**2．视图坐标**

视图坐标是窗口部件的坐标。视图坐标的单位是像素。QGraphicsView视图的左上角是（0,0)，X轴正方向向右，Y轴正方向向下。所有的鼠标事件最开始都是使用视图坐标。

QGraphicsView类继承自QWidget类，因此它与其他的QWidget类一样，以窗口的左上角作为自己坐标系的原点。

**3．图元坐标**

图元使用自己的本地坐标，这个坐标系统通常以图元中心为原点，这也是所有变换的原点。图元坐标方向是X轴正方向向右，Y轴正方向向下。创建图元后，只需注意图元坐标就可以了，QGraphicsScene和 QGraphicsView 会完成所有的变换。

QGraphicsItem类的坐标系，若在调用QGraphicsItem类的paint()函数重绘图元时，则以此坐标系为基准。


根据需要，Qt提供了这三个坐标系之间的互相转换函数，以及图元与图元之间的转换函数，若需从QGraphicsItem 坐标系中的某一点坐标转换到场景中的坐标，则可调用QGraphicsItem的 mapToScene()函数进行映射。而QGraphicsItem的mapToParent()函数则可将QGraphicsItem 坐标系中的某点坐标映射至它的上一级坐标系中，有可能是场景坐标，也有可能是另一个OGraphicsItem坐标。

* QGraphicsView::mapToScene()  视图到场景
* QGraphicsView::mapFromScene()  场景到视图
* QGraphicsItem::mapFromScene()  场景到图元
* QGraphicsItem::mapToScene() 图元到场景
* QGraphicsItem::mapToParent() 子图元到父图元 
* QGraphicsItem::mapFromParent() 父图元到子图元
* QGraphicsItem::mapToItem() 本图元到其他图元
* QGraphicsItem::mapFromItem() 其他图元到本图元