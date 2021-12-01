Welcome to the self-learning-flink wiki!

Flink version: 1.12.1

Trigger:
* CountTrigger: 数量触发器, 窗口中元素达到一定数量会触发
* ProcessingTimeTrigger: 处理时间触发器, 系统到达窗口最大时间时会触发
* ContinuousProcessingTimeTrigger: 处理时间间隔连续触发器, 系统到达窗口最大时间时会触发, 或者到达指定时间间隔会触发
* EventTimeTrigger: 事件时间触发器, 窗口最大时间小于水印时间立即触发, 或者到达窗口最大时间时会触发
* ContinuousEventTimeTrigger: 事件时间间隔连续触发器, 窗口最大时间小于水印时间立即触发, 或者到达指定时间间隔会触发
* DeltaTrigger: 变量触发器, 前后元素差值大于阈值会触发
* NeverTrigger: 永远不触发
* PurgingTrigger: 清除触发器, 任意触发器调用该触发器清除
* ProcessingTimeoutTrigger: 处理时间超时触发器, 如果内嵌触发器被触发或者超时都会触发


