1. QDateTime类
> 在Qt5中，可以使用QDateTime类来获得系统时间。通过QdateTime::currentDateTime()来获取本地系统的时间和日期信号。可以通过date()和 time()来返回datetime 中的日期和时间部分，代码如下:

> Qlable * datalable = new Qlabel();

> QdateTime * datetime = new QdateTime(QdateTime::currentDateTime());

> datalabel->setText(datetime->date().toString());

> datalabel->show();

1. Qtimer类
* 新建一个定时器
> QTimer * time_clock = new QTimer(parent);
* 连接这个定时器的信号和槽，利用定时器的timeout()
> connect(time_clock,SIGNAL(timeout()),this,SLOT(slottimedone()));

即定时时间一到就会发送timeout()信号，从而触发slottimedone()槽去完成某件事情。
* 开启定时器，并设定定时周期
> 定时器定时有两种方式，start(int time)和setSingleShot(true)。其中，start(int time)表示每隔“time”秒就会重启定时器，可以重复触发定时，利用stop()将定时器关掉；而setSingleShot(ture)则是仅启动定时器一次。工程中常用的是前者，例如:

> time_clock->start(2000);