QTime的currentTime()函数用于获取当前的系统时间；QTime的toString()函数用于将获取的当前时间转换成字符串类型。为便于显示，toString()函数的参数需指定转换后的显示格式。
* H/h:小时(若使用H，24小时制；若使用h，只有指定AM/PM时，才会使用12小时制，其他情况，24小时制)
* m:分钟
* s:秒
* AP/A:显示AM或PM
* Ap/a:显示am或pm

例如：
> hh:mm:ss A ---->22:30:08 PM 

> H:mm:s a ---->10:30:8 pm

QTime的toString()函数也可直接利用Qt::DateFormat作为参数指定时间显示的格式，如Qt::TextDate、Qt::ISODate、Qt::LocalDate等