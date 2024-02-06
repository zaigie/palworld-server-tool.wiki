# 游戏本体的存档文件路径
## windows存档路径
- 找到你的steam安装目录下的`steamapps/common/PalServer/Pal/Saved/SaveGames/0/${一串HASH码}/Level.sav`
- 复制完整路径,且用`\\`代替`\`  如` C:\\steam\\steamapps\\common\\PalServer\\Pal\\Saved\\SaveGames\\0\\${一串HASH码}\\Level.sav `

## linux存档路径
> linux下只支持`steamcmd`启动
路径一般为 `~/Steam/steamapps/common/PalServer/Pal/Saved/SaveGames/0/${一串HASH码}/Level.sav`
- 使用`pwd`获得完整路径`/home/xxx/Steam/steamapps/common/PalServer/Pal/Saved/SaveGames/0/${一串HASH码}/Level.sav`
- 如果你的面板部署方式为容器,你需要挂载`/home/xxx/Steam/steamapps/common/PalServer/Pal/Saved/SaveGames/0/${一串HASH码}`到容器内部,且配置容器内的路径

## 容器存档路径
容器存档路径分为内部路径和外部路径,一般部署教程中均会告知需要映射卷
如: `-v /xxx/palworld-data:/palworld`
则外部路径是 `/xxx/palworld-data/Pal/Saved/SaveGames/0/${一串HASH码}`,内部路径是 `/palworld/Pal/Saved/SaveGames/0/${一串HASH码}`
- 如果你的面板使用的是**同步容器内部文件方案**,则 `path=docker://${容器名称或者容器ID}:/palworld/Pal/Saved/SaveGames/0/${一串HASH码}`
- 如果你的面板使用直接**读取宿主机的方案**,则 `path=/xxx/palworld-data/Pal/Saved/SaveGames/0/${一串HASH码}/Level.sav`
> 两种方案均可,建议采用第二种(第一种需要docker.sock权限,如果能够确保权限控制合理,采取第二种更好,否则有安全隐患)
