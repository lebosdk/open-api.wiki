## API 速查表
### 鉴权类
接口名称 | 方法 | 路径 | 功能
-- | -- | -- | --
获取临时 Token | GET | /api/lebo-open/v2/getToken | 生成 2 小时有效 Token

### 设备管理类
接口名称 | 方法 | 路径 | 功能
-- | -- | -- | --
设备绑定/解绑 | POST | /api/lebo-open/v2/deviceBind | 管理用户设备绑定关系
用户设备列表查询 | GET | /api/lebo-open/v2/userDevices | 获取最近 10 条投屏记录

### 播控类
接口名称 | 方法 | 路径 | 支持操作
-- | -- | -- | --
播放器控制 | POST | /api/lebo-open/v2/playbackControl | 播放/暂停/停止/跳转
网页投屏事件控制 | POST | /api/lebo-open/v2/webControl | 网页滚动/焦点切换

