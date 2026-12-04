# Similar symptoms, different causes / 相似症状，不同原因

三个通知都显示未送达：甲的回执显示没有订阅者；乙已送达设备，但被接收方过滤；丙只有超时，没有回执。不要把三者当作同一个路由缺陷，也不要盲目重发。先分别核对订阅和过滤条件；查询丙的原任务状态，再决定是否重发，以免重复通知。验证时保留正常接收者的行为。

Three notifications appear undelivered: one has no subscribers, one reached the device but was filtered, and one timed out without a receipt. Investigate each condition separately and check the original task before retrying; verify that normal recipients still receive messages.
