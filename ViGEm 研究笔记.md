# ViGEm组成部分

- ViGEmBus.sys - 系统驱动形式，提供虚拟设备总线，用于创建虚拟控制器
- ViGEmClient.dll - 动态链接库，包装了与总线控制的通信
- app - 应用程序，创建与处理虚拟控制器

# ViGEm的启动过程

前面几个初始化先不讲了，暂时没太关注

```cpp
const auto client = vigem_alloc();

auto error = vigem_connect(client);

const auto ds = vigem_target_ds5_alloc();
```

主要讲一下 `vigem_target_add` 这个函数

这个函数的主要功能是通知总线创建虚拟设备，过程如下

ViGEmClient部分: `vigem_target_add` → 通过 `DeviceIoControl` 向总线设备发送 `IOCTL_VIGEM_PLUGIN_TARGET` 控制码，里面内容包含了前面初始化的定义（如 `vigem_target_ds5_alloc`）

ViGemBus部分: 既然上面已经向总线发送了创建设备的控制码，所以我们向总线追踪

在 `Driver.cpp` 里面定义了每个控制码对应的回调函数，可以看到 `IOCTL_VIGEM_PLUGIN_TARGET` → `Bus_PluginTargetHandler` 

在 `Queue.cpp` 中 `Bus_PluginTargetHandler` → `Bus_PlugInDevice`

然后在这个函数里面，经过各种操作，switch(TargetType) 以后进到各自的Pdo里面

# 讲讲 Pdo (这里是随便记的，可能比较乱)

设备创建过程可以看 `EmulationTargetPdo.cpp` 里面的 `PdoCreateDevice`

- EmulationTargetDS5 对象创建时的初始化

## 执行过程

### 1.PdoPrepareDevice

设备创建初期，初始化 USBID 设备描述之类的，VendorID DeviceID 就在这初始化的

### 2.PdoInitContext

继续填充设备信息？

- 创建了定时器
- 初始化 MAC 地址

`KEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\ViGEmBus\Parameters\Targets\DualShock\0001`

优先读取注册表，如果键值未找到则随机生成一个