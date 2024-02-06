# RCON相关说明
## 如何开启私服 RCON
- 需要开启服务器的 RCON 功能，如果你的私服教程有写更好，没有的话，修改 PalWorldSettings.ini 文件
**也就是修改游戏内各种倍数、概率的那个文件，里面最后的位置有如下：**
- 请先**关闭服务器**再作修改，你需要设置一个 AdminPassword，然后将 RCONEnabled 和 RCONPort 填写如上，再重启服务器即可。
    ```
    AdminPassword=...,...,RCONEnabled=true,RCONPort=25575
    ```
- RCONEnabled=true,代表开启
- AdminPassword是密码,可以为空(**如果你的服务器25575端口外网可以访问,请务必设置密码**)
- RCONPort=25575表示你端口为25575

## 如何修改配置
```
...
rcon: # RCON 相关配置
  address: "127.0.0.1:25575" # RCON 地址
  password: "" # 设置的 AdminPassword
  timeout: 5 # 请求 RCON 超时时间，推荐 <= 5
  sync_interval: 60 # 定时向 RCON 服务获取玩家在线情况的间隔，单位秒
...
  
```