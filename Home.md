# 代码结构：  
1. 单用户由于设计问题，所以其实并没有面向对象。同时有大量的全局变量，这是错误的写法。在[多用户](https://github.com/yjqiang/bili2.0)分支中已经大大改善。  
1. bilibili.py是底层的网络请求，里面有aiohttp和requests的初级调用(get\post)，返回值为json或者text等。  
1. connect.py与bilicilent.py共同组成了弹幕监控组件，加入connect的目的是更好的处理掉线、用户切换直播分区等带来的重连问题。  
1. rafflehandler.py设计目的是为了处理bilicilent传来的抽奖推送时，不堵塞后续弹幕的接收。  
1. rafflehandler.py还有一个delayraffle，目的是把延迟抽奖（v4）统一排在队列里面，依次执行；否则一次抽奖开一个协程等待，这是一个比较严重的开销。  
1. biliconsole.py是另开了一个线程，接受命令输入，作为控制台。  
1. bilitimer的目的是为了把task、silver等日常任务按照设定时间依次执行。（目前这个效果感觉不理想）
1. configloader是把toml文件导入或导出，作为配置文件模块。

