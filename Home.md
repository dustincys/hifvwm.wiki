# hifvwm的设计哲学

> We create history by our observation, rather than history creating us.   
> -- Stephen William Hawking


日常工作中常常遇见这样的场景：

- “正在处理任务1，这时候突然来了一件优先级更高的任务2（突发情况，比如老板有一个
紧急会议需要做报表等），这时候我们处理任务2，当任务2完成之后返回任务1时，电脑
桌面已经一团糟无法恢复”

- “处理任务1，电脑打开了十几个甚至几十个窗口，需要切换窗口时找不到了”

以上这种现象是受初期电脑硬件性能低的影响，基本打开十几个窗口处理一个任务，所以
在现有的操作系统的界面上缺少多任务的设计。

事实说明一维线性一行（比如windows的任务栏）任务管理无法胜任多任务的人机交互场景
。hifvwm面向任务的基本哲学是将每个任务栏作为任务（桌面），放在二维任务栏中（多
个二维桌面组合）形成一个任务区。
这样实现“任务间快速检索切换”，“打开上百个窗口也不会蒙圈”。

---

## 智能操作

<iframe src="//player.bilibili.com/player.html?aid=30852322&cid=53868047&page=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true"> </iframe>

