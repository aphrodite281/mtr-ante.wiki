欢迎~ 这里是新版本功能介绍与使用说明。

## Javascript 更多功能

- 新增 `entity.data: Map<String, String>` 并在编辑屏幕中提供了相关方法

- 新增 `entity.minPosX: Double` 、 `entity.minPosX: Double` (XYZ 同理) 用于设定碰撞箱,可能会被重写,谨慎使用

- 新增 `entity.doorValue: float` 、 `entity.doorTarget: boolean` 用于获取屏蔽门相关参数,注意doorValue的值延迟较大

- 新增 `entity.platformId: Long` 最近的站台ID,没有时为0

- 新增 `entity.platform: boolean` 是否当作站台

- 新增 `entity.schedules: Map<Long, List<Schedule>>` 用于读取到站信息,key 是站台 ID,value 是 Schedule 列表,有车站时包含整个车站的信息,没有车站时只包含最近的站台的信息

- 新增 `entity.radius: int` 、 `entity.lower: int` 、 `entity.upper: int` 用于调整服务器端扫描周围站台的范围

- 新增 `entity.ticks: int` 服务器每更新一次,此变量加 1

- 新增 `entity.sendUpdateC2S(): void` 用于向服务器端同步更改(覆盖源数据,一直发送将很难在 `EyeCandy 屏幕`中调整设置)
    或 `entity.sendUpdateC2S(cover: boolean): void` 当 cover 为 true 时,用客户端数据覆盖服务器端数据,为 false 时,仅更新 schedule 相关信息

- 新增 `entity.getBlockYRot(): float` 用于获取方块的 Y 轴旋转角度 角度制

- 新增 `entity.getNodePos(pos: Vector3f, facing: float): Vector3f` 获取最近的轨道节点

现在你可以在 Javascript 中调整方块相关设置, 但请记得更改完后使用 `entity.sendUpdateC2S()` 同步到服务器端。
其余部分请参考 [NTE文档] (https://www.zbx1425.cn/nautilus/mtr-nte/)


### MinecraftClient

- 新增 `MinecraftClient.execute(run: Runnable): void` 在主线程中执行代码

- 新增 `MinecraftClient.getStationAt(pos: Vector3f): Station` pos 处的车站信息

- 新增 `MinecraftClient.getPlatformAt(pos: Vector3f, int radius, int lower, int upper): Platform` pos 处周围的站台信息


### Schedule

| 方法名 | 功能 |
| ------------------------------ | ----------------------------------------------------- |
| `schedule.arrivalMillis: Long` | 从 1970 年 1 月 1 日 00:00:00 UTC 到到达该站台的毫秒数 |
| `schedule.trainCars` | 列车数 |
| `schedule.routeId` | 线路 ID |
| `schedule.currentStationIndex` | 当前站台索引,第一站是 0 |
| `schedule.arrivalDiffMillis` | 到达该站台的剩余时间,单位为毫秒 |

### MTRClientData

请注意,有时对 `Map<Long, Route>` 这样的map,你可能需要使用遍历来获取对应键值对,而不是用 `get(key: Long)` 方法。(可能被 JS 的数据精度所限制？我也不太清楚)



## EyeCandy 更好的屏幕

- 添加了两个输入框,分别为对 `entity.data` 的key和value的输入,可以方便地修改`entity.data`的值,与js进行交互

- 添加了一个选项,是否当作站台(即 `entity.platform` )