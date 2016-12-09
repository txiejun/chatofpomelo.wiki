打开game-server/config/servers.json。为了便于便于开发，我们将服务器数目缩减至每功能1个运行实例。修改如下（在对应的模块配置末尾添加"args": " --debug=46210 "）
"chat":[
             {"id":"chat-server-1", "host":"127.0.0.1", "port":6050, "args": " --debug=46210 "}
        ],

然后设置WebStorm IDE 打开Edit Configurations...对话框 修改对应的调试端口为同一个 Debugger listening on port 46210
这样就可以调试服务器代码了。
参考：
http://nodejs.netease.com/topic/515251b97f53b3d3330025c7