Ubuntu  记录

```
QY3588_Ubuntu20_xfce_20260109.img arm 架构测试的镜像。
```



# 配置说明

```
ENABLE_INFLUX=true、INFLUX_BUCKET=metrics 没问题。
Agent payloadVersion=v2、emitLegacyFlatMetrics=false 没问题，后端负责展平写入。

sensors.gpu.amd.collector  adlx
amd.collector=libreHardwareMonitor
AMD=LHM
QT_QPA_PLATFORM=offscreen

推荐 方案 A：Python API 内置调度器 + MySQL 任务表 + 复用现有命令下发。
不用 Redis/Celery，不新增服务；在 FastAPI 启动时跑一个后台 loop，扫描到期任务，复用现有 performance.stop 和 performance.close。
方案 B：外部队列/定时器服务。可靠但太重，当前 200 台规模没必要。
方案 C：让 Agent 自己按时关闭。后端不可统一审计、重试和失败落库，不适合这次需求。

# /***************************************
# 函数名 ：xxx
# 函数功能 ：一句话说明业务目的
# 函数参数 ：
# 参数名：说明该参数的业务含义、用途、约束及是否可为空。不要业务入参文字，给到具体的业务说明。
# 函数返回值 ：说明成功、未找到、异常或无效输入时的返回语义。
# 函数描述 ：
# 说明函数从哪里获取或检查数据；
# 说明采用哪些条件、顺序或规则进行处理；
# 说明命中、未命中及异常情况下的行为；
# 说明是否产生状态修改或其他副作用。
# 注意事项 ：说明调用方需要关注的边界条件；无法确认的内容标记为“需确认”。
# ***************************************/

如果修改影响到了编译发布的逻辑，修改时注意不要漏掉之前的逻辑。
- 新增函数：100% 必须有完整注释
- 修改函数：若原注释不完整，必须同步完善
- 新增类：100% 必须有类说明
- 新增文件：100% 必须有文件头说明
- 新增 API：100% 必须有接口文档
- 新增数据库表：100% 必须说明字段含义
- 新增配置项：100% 必须说明用途、默认值、取值范围
- 文件建议<=500行；函数建议<=80行。
- 超 600 行业务文件拆分后的模块职责。
- 全项目统一命名、日志、异常、类型注解、Docstring、Import 顺序。
- 中文注释，使用utf-8 中文编码格式。无乱码。
将这次修改同步到 docs CRM 整体梳理 .md 文件中。
def xxx(...):

业务入参

每次编写函数，都需要加上对应的注释。核心代码加上注释。


P0：采集 pipeline 多窗口合并写 InfluxDB。
P1：dispatch 阶段批量插入 CommandRecord、批量更新 TestTaskDevice，但保持 MQTT 逐台节流。
P2：批次广播降频。
P3：_persist_start_batch() 的 add_all() 小优化。

核心业务逻辑
指令发送与任务状态机
WebSocket
MQTT
报警规则发布
压力测试进程启动
Qt 配置 TradeId
编译发布逻辑

# 客户端还原可以控制 BurnInTest 软件 结果
在线：Qt/QML → ViewModel → Python HTTP → MySQL
离线：Qt/QML → 本机 WebSocket → Agent → BurnInTest + SQLite aging_event
恢复联网：Qt 手动同步 → Python API → MySQL → 确认后删除 SQLite

file:///C:/Users/admin/.codex/visualizations/2026/07/14/019f6052-7421-7010-ba5b-c14e8f082bab/architecture-review-20260714-193532.html#docs

阅读 agents.md 的规范。注意注释规范。
不要修改错误其他的逻辑
- 连接服务器时候，批量操作开启开始老化，结束老化，关闭软件。事件记录 mqtt 发布订阅。数据库存储。状态变更。
- 连接服务器时候，数据采集基本数据，和实时数据的上报。订阅相关逻辑。
- 连接服务器时候，注意开始老化，结束老化，和关闭软件的功能。不能失效。
- 不连接服务器时候，数据保存到本地。当连接到服务器后，数据能正常和服务器通信，消息发送和订阅。
- 不连接服务器时候，注意开始老化，结束老化，和关闭软件的功能。不能失效。
- 不要影响到基本数据采集，和实时数据采集的逻辑。
```

# 待完成的需求：

```
16. 将日志文件，每天固定时间给打包成一个文件。并压缩文件。以 tar.gz 格式压缩。
7. 后端需要设置，管理开启软件的功能，能够选择，需要从数据库中获取，然后再发送开启或者停止指令。
23. 将监控指标，做成可视化。
26. 使用 LibreHardwareMonitor Bridge 将硬盘的温度采集到。读取 HDD / SSD / NVMe 温度， 要重新做一套硬盘温度采集，直接扩展现有的. LibreHardwareMonitor Bridge。 就是在 crm_lhm_bridge.dll 里面增加 Storage / HDD / SSD / NVMe 的枚举，把硬盘温度返回给 Agent Core。
新增硬盘温度的指标和数据结构，兼容之前 CPU 温度格式。保存到 influxdb 数据库中。并在 qt_qml_client 实时信息 和 web_admin_vue 列表详情，实时信息 显示出来。在历史数据中，温度显示这一项，也新增硬盘温度 Echarts。采集频率参考 CPU 温度频率即可。保证系统稳定运行。

31. 任务设置优先级 客户端心跳包，保存配置，保存采集数据。
40. 后端单个测试，和批量测试的话，记录历史记录表。记录状态，老化时间。就和主机信息中的状态更新的复制版。就是历史数据。将 task test_task_device 任务显示出来后端显示。
任务是批量和单独的，有任务ID, 一人任务有多个设备。可以根据任务来搜索，将任务详情也展示出来。
52.基本信息，获取到后，就不用每秒都刷新。现在是跟随实时信息一起刷新。而且头部的信息是空的。OK 

客户端 SQLite 同步到 Mysql 数据，压力测试记录中，详情，老化时长没有记录成功，时间是0.修复这问题。
从 fluxdb 同步的历史数据，检查是全部扫描 fluxdb 吗？做一个时间节点记录就好。同步时候，从上次同步的时间点继续同步就好。注意脚本逻辑一致。
从 fluxdb 同步的历史数据，离线详情中的完整 JSON 是 NULL ,检查问题。解决这个问题。
53. 后端菜单栏颜色还原成之前的。后端和vue 页面中有大量的关于菜单的变量和权限控制变量。每次修改时候都有改变。后端菜单从数据库获取。api 获取权限和路由。并将页面关于菜单和权限的变量都删除掉。保证功能正常使用。OK 
54. 可以新增一个功能，将保存好的客户端 SQLite 文件 agent-local.db， agent-local.db-shm，agent-local.db-wal 保存到 python_api  指定的目录中，可以读取并解析 里面的数据，可以查询并翻页处理。 OK 
55. 生成绿色版本的日志文件， aging-agent.console.log， aging-agent.error.log 文件也按照每天一个文件的方式保存日志，不要写入到一个文件中。
62. 01和02 本地日志文件。开发环境，将日志记录到 CRM  相对路径中，绿色版本中，也是记录到公用当前的文件中， 日志文件配置应该怎么编写。
63. 后端 api websocket 长连接，注意最大承受数量。
64. 04_web_vue_admin 和 01_qt_qml_client 请求 /ws/realtime 实时数据时候，当打开页面时候，则请求，关闭页面的话，则不请求。做一个优化。减少请求次数。
但是不要影响到心跳检测。
66. windows 7 系统启动失败。
 
68. 磁盘温度磁盘温度字段已经进入最终结构：
disk.N.temperature_celsius
但不是 DiskCollector 原生读取，而是：
LibreHardwareMonitor 或 SensorBridge
→ JSON
→ SensorBridgeCollector
→ TemperatureCollector
→ disks.physical[]
当前没有实现 NVMe SMART、ATA SMART 或 Windows Storage Reliability 的原生温度读取。
80. 离线版的 当设别安装后，然后重启的话， agent_core 是默认开机自启动的。这个改成不是开机自启动的，当点击了 CRMStressPlatform.cmd 然后再启动，当关闭了 aging_qt_client.exe 后，所有相关的服务都要关闭了。包含启动的 aida64 和 burnintest OK 
81. 目前当开启了 lcd.exe 运行时候，lcd.exe 是全屏覆盖。颜色轮播。从服务器发送关闭 aida64 就是失效的。目前后端发送操作 aida64 还是存在失败的情况，这个案例的数据库记录的是 command result timeout  修复这个问题。
82. 后台首页 echart 图 批次设备分布 每个区间的数字 0 20万 ... 和目前逻辑不对应。修复这个数字区间问题。 OK
83. 后端发布了开始老化，结束老化，关闭软件。qt_qml_client 是执行了对应的动作，但是数据库中 task-8399784f10f3 记录的数据是AIDA64 task was not found: task-8399784f10f3 然后再 qt_qml_client 手动执行了 开始老化，运行时间50秒  task-a4d8f1c5d33f  老化时间记录的也不对，0h 21m 11s 错误信息 AIDA64 task was not found: task-a4d8f1c5d33f， 这个问题，小心谨慎修复。不要引入了其他的bug. 我理解是，状态机的轮询记录，时间点的区间范围，目前是事件成功的。但是数据记录的不准确。
84. 设备轮播了 lcd 颜色背景，鼠标左键和右键一致轮询，每隔 lcdClickIntervalMs  时间更新一次鼠标事件。新加入显示qt_qml_client 的页面。可以按照 每轮鼠标左键10完成后，转换成显示qt_qml_client 页面lcdClickIntervalMs 时间 ，再次进行鼠标右键的轮询。鼠标轮询一轮结束后，再次显示 qt_qml_client 页面lcdClickIntervalMs 时间，然后再次显示鼠标轮询。切换的话，可以按照模拟 esc 按键 实现退出效果。再次进入 lcd 的话，则再次开启 lcd。 记录好鼠标左键和右键和显示qt_qml_client 状态。当时真的收到了 esc 键盘的事件的话，则退出轮询。不再轮序，区分模拟 esc 和 实际的 esc 的检测。要不停止不了轮询。
85. windows 7 windows 11 兼容
86. ubuntu 系统 编译
87. 当没有网络的时候，则 ip 地址，设备ID 可以先不填写。当有网络的时候，则可以修改未同步的数据的设备ID. 如果已经同步到了服务器的话，不能修改服务器的设备ID 只能修改本地数据的 设备ID. 服务器的设备ID，只能有服务器端来修改设备ID。
88. 最新的当开启了压力测试软件后，手动关闭拷机软件，压力测试软件关闭不了，存在了新的bug . 
89. 拷机系统，运行了比较久的时间，插上鼠标和键盘2分钟后，才可以使用，很卡，关闭压力测试软件，响应也很慢。日志 logs-kadun 时间是 9:24 
90. ./scripts/linux/build-dev.sh 编译开发环境 03 python_api 关于数据连接有报错，测试跑不通。修复并验证03， 另外在加上 每个服务的 start 命令，开启服务。自测。并验证是否成功。给出命令说明。
91.



流程：
开启客户端软件 -> 填写 服务器 IP 地址 -> 链接 推送到 python_api 数据 -> 保存数据。
采集数据 -> 发布到 MQTT 服务  python_api 订阅 数据  保存到 influxdb 中 
客户端 请求 -> python_api 获取实时数据，和历史数据。反馈到 qt_qml 中显示。
python_api 开启软件指令 到执行指令 到执行动作，到反馈结果的流程图。
vue_admin 开启软件指令 到开启软件的流程。
有关所有 mqtt 订阅和发布的流程图。

但现有仓库可能已经有一部分报警执行骨架。我先确认哪些能力已存在、哪些只是占位，避免重复建表或破坏当前压力控制链路。而不是重写一套重复实现
修复多台设备数据采集和显示数据换乱问题。采集的数据覆盖，显示错误的采集数据。

如果修改影响到了启动性能测试软件，报警规则发布规则，01_qt_qml_client 的日志记录，不能修改原有的逻辑。
如果修改影响到了编译发布的逻辑，不能修改原有的逻辑。
目前的客户端量是 200台设备同时测试并在服务器上监控 部署 01_qt_qml_client 和02_agent_core_cpp  服务器是单独的机器 部署 03_backend_python_api和04_web_admin_vue 是这么计划的。评估 websocker mqtt  client 和 数据 influxdb 保存数据 7天的风险。有哪些？先评估，做计划，然后再编写代码
28. 目前已经有了 扫码枪，扫码枪扫描每台设备出货时候的唯一条形码。来作为设备的 设备的ID, 去掉 01_qt_qml_client 设置功能的 设备ID 能够通过扫码枪来获取。
获取的基本信息按钮功能，新增当开启软件时候，弹出设置功能时候。执行一次。并将获取的基本信息填写到输入框中，触发条件为 弹出设置框就触发。
链路是 QML 设置弹窗 -> Qt ViewModel -> HTTP 注册到 python_api -> MySQL 保存设备 -> python_api 返回 MQTT 配置 -> Qt 通过本地 WebSocket 同步给 agent -> Qt/agent 写本地共享配置文件 
设置当点击了确认后，在 Mysql 保存设备后。则新增一个标识。后端04_web_admin_vue 当获取到这个标识后, 则弹出详情页面。弹出这个页面的话，可以做成同步的。效果是qt 发送请求后，后端页面就打开。数据是从数据库中获取的。
这个弹出详情框，走异步的功能吧。要不流程太长了。和保存配置交集在一起。可以设计一个方案。来监听这个标识，有标识的话，则弹出详情信息页面。需要设计数据库的话，则新增数据库，记录这次的任务。设备是唯一的。唯一标识即扫描到的设备ID.

功能是获取到的基本信息详情页面，对应的详情信息，有 API 主机，API 端口，设备ID, 设备名称， 位置。 BurnInTest 输入框，其中这些信息都显示。鼠标自动进入到 设备ID 这一项。
这个时候，扫码枪会自动扫码，将设备ID 同步到输入框中。
当获取到了 设备ID 输入框的时候，则进入新的流程。python_api websocket 推送01_qt_qml_client，推送的iP是 设备ip. 设备ID 配置 -> Qt 通过本地 WebSocket 同步给 agent -> Qt/agent 更新本地共享配置文件，注意：python_api websocket 推送01_qt_qml_client 设备ID 配置 后，01_qt_qml_client判断是否打开设置页面，如果打开的话，则更新设备ID，到输入框中。如果没有打开设置页面，则继续走下面流程即可。

 QML 设置弹窗 -> Qt ViewModel -> HTTP 注册到 python_api -> MySQL 保存设备 -> python_api 返回 MQTT 配置 -> Qt 通过本地 WebSocket 同步给 agent -> Qt/agent 写本地共享配置文件 这个链路中间新增了一个扫码获取设备ID 的动作。并同步到qt和agent 两个服务。原因是服务器连接扫码枪，代测试的设别有很多。就是将每个设备的ID 通过先获取到设备的 IP,然后将 设备 ID 不用手动输入到设备中。因为设备和扫码枪没有连接，当服务器作为代理传递设备ID。
 
 这次需求代码不要和之前的放到一个文件中，新开启一个文件，能复用之前代码则复用，单独做这个需求。这个项目都是的。

```

# 已完成需求：

```
43. 再后端扫描设备ID时候，获取到了设备ID后，不自动关闭，需要点击确认后，然后发送同步请求后，然后再关闭。防止扫描错误，可以停在页面修改设备ID. OK 
45. 原来的首页保持不变，继续使用新的页面。/dashboard 综合监控页面，使用 将 3D 模型，更换上E:\WorkSpace\CRM001\dist\recovered-src 项目中的首页样式。先替换页面。OK
python_api websocket 推送01_qt_qml_client 设备ID 配置 后，
51. 客户端可以发起启动 BurnInTest 软件，可以服用之前的页面，可以填写运行时间 如果是0 的话，则手动关闭才停止。按钮有开始老化，结束老化，复位，关闭软件
当连接上服务器时候，则走和后端单独发起指令一样。可以复用之前的客户端的代码逻辑。
当没有连接上服务器时候， 则直接发起控制软件。绿色版没有连接服务器，数据存储在 SQLite 中，等连接服务器的话，则同步老化数据。需要创建 SQLite 数据表结构，则创建。还有一个需求是：绿色版没有连接到服务器时候，数据存储到本地 SQLite 中，当连接上了 服务器后，则将数据保存到 服务器即可。不用再保存到本地。最终数据已服务器为准。不用保存两份数据。
保存本地 SQLite 和 保存到服务器的数据的话，则代码文件分开，不要掺和到一个文件中，好区分。读取 AGENTS.md 遵循文件规范。
先设计计划，确认后，再编写代码。 OK 
65. 当客户端验证时间失败后，测试是否能操作软件压力测试，和显示采集到的数据。绿色版如果时间验证失败，则启动失败，不是这个逻辑。OK  
67. 绿色版本当没有设备ID 时候，并且连接服务器失败时候，弹出一个提示框，填写设备ID. 或者按钮生成一个唯一的 12 为字符的设ID。 完善到设备信息配置中。点击保存即可。OK 
69. 验证同步的数据，保存到数据库中，数据是否错误或者混乱，将保存的 Mysql 的数据，可以显示已图形化的方式显示。列表数据保留。新增一个图形化页面。和前端页面保持一致。使用简单的数据结构。不要使用复杂的数据结构保存数据。OK 
70. 新增 AIDA64 软件的开启，之前的BrunInTest 的逻辑不改动。OK 
开启老化 头部菜单栏 工具 -> 系统稳定性测试(S) -> 底部有一个start 按钮（弹出新的页面）
结束老化: stop 按钮（弹出新的页面）
 关闭软件: Close 按钮（弹出新的页面）-> 关闭 AIDA64 （右上角有一个X按钮 或者按照你的方式关闭）(从开启老化 -> 结束老化)
 关闭软件: stop 按钮（弹出新的页面）-> 关闭软件 Close 按钮（弹出新的页面）-> 关闭 AIDA64 （右上角有一个X按钮 或者按照你的方式关闭）（从开启老化直接关闭）
切换 qt_qml_client 老化控制 操作控制的按钮去掉复位的操作。之前的BrunInTest 的逻辑不改动。关于 AIDA64 的逻辑新增新的文件。重新编写逻辑。
去掉后端 批量操作 复位的操作按钮， 之前的BrunInTest 开始老化，结束老化，复位，关闭软件 的逻辑不改动。关于 AIDA64 的逻辑新增新的文件。重新编写逻辑。注意状态机的变化。
去掉后端 单独控制 复位的操作按钮。 之前的BrunInTest  开始老化，结束老化，复位，关闭软件 的逻辑不改动。关于 AIDA64 的逻辑新增新的文件。重新编写逻辑。注意状态机的变化。
BurnInTestMenuController.cpp BurnInTestPerformanceRunner.cpp 不变，新增新的文件实现逻辑。
封装成一个入口的方法，这个方法值放入 使用 BurnInTest  或者是 AIDA64 软件，然后对应的 开始老化，结束老化，复位，关闭软件 或者 开始老化，结束老化，关闭软件 的函数调用。根据配置文件来切换逻辑。该封装的抽离的方法，抽离封装。保持职责单一风格。
再打包脚本中，将AIDA64 打包到 项目根目录中。并修改对应的安装脚本和卸载脚本。文件目录在 E:\Tools\AIDA64_Extreme_v6.33_Full\AIDA64 Extreme 
验证关于  开始老化，结束老化，关闭软件，的逻辑，和保存到数据库的逻辑。不能偷懒。
71. 当拷机CPU温度为100度时候，点击设置获取设备ID,卡死在当前页面中。做一个优化。绿色版本当机器运行其他拷机软件时候，设置点击获取生成的设备ID, 页面卡死了。OK
72. 采集到的 CPU 温度为 100度，这个温度是否有限制，不是真实的温度。如果有限制的话，去掉限制，显示采集到真实的温度。OK
73. qt_qml 颜色可以切换主体。防止屏幕一直保持在一个颜色下。OK
74. 后端批量操作时候，修复启动buruintest 软件bug, 批量操作开始老化bug. vue 请求的是 /api/tasks/burnintest 路径 OK
75. 说明 GpuCollector 或 LibreHardwareMonitor 底层调用长时间没有退出。OK
76. qt_qml_client 首页 基本信息中的 操作系统 计算机系统 主板 BIOS CPU 和 顶部的重复了。将基本信息中的显示去掉。接着显示 GPU 等下面信息即可。OK
77. 设置页面。将外观 RGB 设置的背景颜色 在顶部 设置按钮点击打开后，弹出可以选择的 设别连接配置 和 外观背景配置 可以选择。当选择后，进入到对应的配置页面。不用现在配置页面，包含有两种逻辑。OK
78. 设置头部按钮新增一个选项。执行 lcd.exe 在目录中 E:\WorkSpace\CRM\third-party 对应的逻辑是 鼠标左键事件，切换颜色。每个5秒钟 执行一次鼠标左键。点击鼠标左键是切换一个背景颜色。每个5秒钟。执行一次鼠标右键的逻辑 执行鼠标右键的逻辑是切换显示的背景效果。lcd.exe 软件是切换为全屏执行的。当手动执行esc 按键后则是 退出 lcd.exe 或者打开了 lcd.exe 后 点击一下屏幕后，也是退出 lcd.exe 的逻辑。循环执行。鼠标左键 执行 10次 然后切换到 鼠标右键执行10次，切换左右鼠标事件。OK
79. lcd 屏幕程序，打开后，没有轮询更换背景。OK
3. 后端页面 tree.js 3D 动态图展示。 OK
27. 当python_api 服务不可用，或者 mqtt 不可用，或者 influxdb 不可用的时候，则做出止损的动作，应该怎么设计比较合理。如果python_api 不可用的话，则当前客户端在执行的任务。怎么处理。 api 已不可用的话。api 是关键，很多功能都需要提供服务支持。怎么解决比较好。01_qt_qml_client 02_agent_core_cpp 部署客户端 03_backend_python_api 04_web_admin_vue 部署在服务器 OK 
11. 将项目打包成服务，安装到 windows 注册表中，简单部署。并在测试机上运行。 OK
10. cpu测试 内存测试 网络测试 磁盘测试 当压测时候，能保证采集到数据。配置压测到 90% 如果有 100% 的情况，则停止采集数据。 OK 待验证
9. 将执行命令的操作，统一使用 trace_id 当做主键，记录生命周期的日志，后期排查问题使用。 OK 发布规则，和启动关闭软件
1. 监控指标的范围报警设置，通过数据库获取，并使用数据库配置。并验证测试。OK 测试内存到达后，关闭软件。
4. 后端页面 UI 重新设计一版。 OK 
5. QT 页面数据使用第一个页面数据，其他的给删除掉。 OK 
6. 发现了问题，发送开启指令不生效了。需要修复。 OK
8. 后端 echarts 图，可以选查看据图的那个指标。显示和隐藏。 OK
19. qml_client 页面中， 头部的图标，打印，剪切板，帮助，去掉，刷新按钮，点击实现这个功能。刷新基本数据，设置页面中的，如果已经填写过了 配置信息的话，不用每次打开都填写这些任务。底部的 CPU 使用率 和 内存使用， 性能状态，可以删除掉。左侧的 Task Control 隐藏。 OK
13. 历史曲线中的 报表曲线图数据不完整，修复。主机信息页，详情中，删除多余的样式，包含左侧的概览，系统信息等。底部的提示运行时间，CPU温度。修复 Agent 状态。OK
18. 主机信息中 设备在线状态，和老化状态，这两个不是实时的。设计一个方案，当在线时候，或者离线时候，老化状态变更了。即使更新状态。OK
14. qt 链接 backend_python_api 服务失败的时候，应该保持一定频率的请求连接。确认服务是否可用。并更新状态。OK
2. 后端管理系统，权限用户页面逻辑。OK
12. influxdb 数据怎么优化，保证服务正常使用。OK 
21. 优化，显示的采集到的数据，使用保留两位小数，计算的百分比也是保留两位。扫描整个项目。从数据采集到保存到 influxdb 数据库。我理解采集处理好了，就不需要处理显示了 OK
22. 主机信息中的详情，不用弹框方式，改为打开新的页面。 OK
20. 历史曲线页面的宽度没有自适应，目前比较宽，搜索条件，和列表都修复正常显示。 OK
28. 设计一个方案，扫码枪方案。 OK 
34. 设计一个方案。将 qt_qml_client 程序。启动时候，新增一个逻辑。判断当前日志和文件写入的日期的差值，当大于半年后。则开启后，提示请激活工具。然后关闭程序。保存日期的文件。是在安装的本地目录中。这个文件需要手动更新。不用自动更新。文件日期需要使用 RSA 非对称加密。使用私钥加密，程序使用公钥解密后，才能获取到日期，使用 OPENSSL_PKCS1_PADDING 填充个标志 然后对比。这个方法放在入口函数 main 中。创建一个单独的文件。执行这个业务需求。公钥和私钥E:\WorkSpace\CRM\generate_rsa_key_pair 文件中。将公钥写在配置文件中。将公钥使用 base64 转成字符串。私钥待加密的格式是 json {"timestamp":1796267012000} 是13位时间戳。获取本机的时间。对比如果小于时间则弹出提示，并关闭软件，当有网络的时候，获取网络的时间，不获取本机的时间戳。如果没有网络的时候则使用本机的时间。 OK 
36. Qt 配置注册设备 ID，条件是 device_node 存在，并且 device_config 中存在非空 clientType 配置痕迹，则不请求自动上报采集数据。 OK
35. 新增部署脚本，将 01_qt_qml_client\generate_rsa_key_pair\activation.lic 文件，编译时候，放入到 build\CRMStressStation\client 文件夹中，保证不提示 请激活工具。请激活工具页面设计一款。 OK 
32. 后端写入采集数据时候，批量整合后，聚合再一次写入多次采集数据。根据实际情况，来优化。先梳理整个同步异步的流程。确认后，再分析哪里可以优化成批量写入数据。OK 
29. 设计一个客户端应用程序，需要过期机制，每半年执行一次日期验证升级到最新的日期。如果到期后，则提示授权。 OK 
34. 后端环境部署，使用 windows 还是 linux 部署 docker OK
33. 批量操作设备时候，更新数据库，也是将这个批次的数据。一次写入多条数据。先梳理整个同步异步的流程。确认后，再分析哪里可以优化成批量写入数据。OK 
30. 设计方案，编写流程架构图。OK 
25. 使用 windows 环境 部署 python 和 vue 项目。不需要
24. 可以控制压力测试的时间。兼容批量设置时间。保证服务正常运行。运行一个脚本文件，监听任务是否到期，到期的话，则执行关闭压力测试的动作。OK
15. agent_core 记录的日志，转成时间格式。格式化一下。OK
42. 目前文件日志文件分散到 C 盘目录中，怎么修改将日志文件和配置文件，保存到拷贝文件的同级目录中。怎么修改。 
目前生成的最新的 CRMStressPlatform.cmd 文件，双击，打不开软件。
再 qt_qml_client 设置 点击了确定，最后，写入配置文件到本地目录的时候，写入的 emqx 修复这个问题，应该和 linux 环境有关系。 "mqtt": {
        "host": "emqx",
        "password": "public123456",
        "port": 1883,
        "username": "admin"
    }
修复这个三个问题，先编写计划，再修复问题。 OK 
37. 读取 scripts 目录的 安装 01 和 02 环境的脚本。计划将分三步进行。注意配置文件的位置，修改后，验证是否正确。
	1. 将 01 和 02 项目 编译到一个文件夹中，并且将 BurnInTest （E:\Program Files\BurnInTest）也放入到这个目录中。相关配置文件，相关验证时间的文件。
	2. 开启软件的话，直接点击软件图标。就开启 qt 和 agent 两个软件，退出的话，则是退出  qt 和 agent 两个软件。
	3. 生成绿色版本的配置，直接就是将绿色版的文件夹，压缩后，直接复制到另外的设备上，就傻瓜式直接运行即可。OK
41. 设计一个方案。后端新增设备组，就是批次号表，设备表新增批次号字段。还是记录到device_config 表中。在 qt_client 界面 将 位置改成批次号。进入设置页面先获取批次号的列表。提供可以选择的下拉框，下拉框可以搜索。将批次号作为一个统计的单位。按照批次号。统计设备的数量，在 admin/home 区域设备分布图形展示。
修改的地方，牵扯到整个项目。先编写计划，确认后，再编写代码实现。OK 
38. qt_qml_client logo 图标重新修改。OK 
39. 后端首页优化布局。设计一个首页。OK 
17. 删除安装包时候，将配置文件和log 也一起删除掉。OK 
44. qt_qml_client 设置页面修改 保存的 brunintest 软件时候，兼容 反斜杠，和 /  要不程序识别不到软件的路径。OK
46. 历史数据长期保存 OK 
   采集数据默认保留 7 天。数据到期清理前，需将相关数据转存至 MySQL 数据库长期保存，后续管理系统可查询并通过图表展示历史数据。
47. 离线采集与本地存储 OK 
   绿色版拷机软件在未联网的情况下，也能正常采集并显示设备信息。
   新增 SQLite 本地数据库，用于保存采集数据和报警记录，本地数据保留 7 天。
48. 离线数据同步 OK 
   客户端未联网时，采集数据先保存到本地。网络恢复后，由用户手动发起同步，将本地数据上传到服务器并保存。
   同步成功后，应记录同步状态，避免同一批数据重复上传。
49. 硬盘和内存温度采集 OK 
   先使用鲁大师确认当前硬件是否能够读取硬盘温度和内存温度。
   如果能够读取，则在客户端增加对应的温度采集功能，并将温度数据保存到本地及服务器数据库中。
50. 扫码绑定设备 ID OK
   支持使用扫码枪扫描设备 ID。扫码完成后，由用户在客户端点击确认，将设备 ID 与当前设备进行绑定，并在客户端界面中显示。
   同时支持重新扫码覆盖原有设备 ID，也支持手动输入和修改设备 ID。
   将之前的流程。
   点击确认逻辑
   QML 设置弹窗 -> Qt ViewModel -> HTTP 注册到 python_api -> MySQL 保存设备 -> python_api 返回 MQTT 配置 -> Qt 通过本地 WebSocket 同步给 agent -> Qt/agent 写本地共享配置文件 新增了设备扫描的过程。
  扫码逻辑
  QML 设置弹窗 -> Qt ViewModel -> 点击同步设别ID 带入客户端的ip  -> 后端弹出扫描ID弹框。
   扫描设别ID 后，保存数据库，-> python_api websocket 推送01_qt_qml_client 设备ID 配置 后 ->  更新客户端配置文件。
   修改为：
   将后端逻辑弹出页面，写成一个菜单栏的页面，后端手动打开这个页面。是没有客户端的IP 等信息的。是一个空的页面。使用扫码枪扫描设备ID。
   然后从客户端软件点击获取设备ID。就直接获取到后端的这个页面，（是固定的）。带上客户端的Ip信息，好接受信息。（点击获取设备ID前，需要判断。要有设备的本地IP才行）后端读取设备ID 输入框的设备信息。获取到后。则返回到客户端，显示到客户端中的设备ID 即可。
   删除 旧逻辑 扫描设别ID 后，保存数据库，-> python_api websocket 推送01_qt_qml_client 设备ID 的逻辑代码。
   
   自动联网同步、后台定时同步、跨设备查询本地 SQLite、Web 管理端新页面、修改现有 Dashboard 视觉风格。
   本阶段不新增 MySQL 同步回执表或双写事务协调器。
   
   同步数据做好队列任务，做好同步数据状态记录。根据同步状态，再次同步数据。做好幂等，做好同步频率。做好异步。
   获取历史数据时候，则需要单独点击页面后，才获取历史数据。并分段查询并返回，分页返回。按照时间范围，每次时间范围最大窗口是多少做限制。
   报警数据也是并分段查询并返回，分页返回。按照时间范围，每次时间范围最大窗口是多少做限制。
   
客户端请求 -> python_api 获取实时数据，和历史数据。反馈到 qt_qml 中显示。
将客户端点击同步设备ID，后端弹出扫码页面。
后端扫码后，同步到客户端。
```



# 需求设计记录

```
数据增量保存。

已完成任务历史记录、180 天归档和 Web 任务详情。
新增热历史表与长期增量表迁移：[202607_task_device_history.sql (line 1)](E:/WorkSpace/CRM/database/migrations/202607_task_device_history.sql:1)
历史采用有界队列、批量写入、失败降级，不阻塞 MQTT 和命令下发：[task_history_service.py (line 64)](E:/WorkSpace/CRM/03_backend_python_api/app/services/task_history_service.py:64)
超过 180 天的数据自动事务性迁入长期表，长期表不会自动删除。
复用现有状态集合记录 Agent 状态变化、命令失败和超时，不记录重复 running 心跳。
优化任务终态判断和任务列表 N+1 查询。
/api/tasks 支持任务 ID、设备 ID、状态搜索；详情返回设备当前状态和最近 200 条热历史。
Web 任务页新增筛选和任务详情弹窗：[TasksView.vue (line 93)](E:/WorkSpace/CRM/04_web_admin_vue/src/views/tasks/TasksView.vue:93)
人工检查、导出和清理长期表的步骤已写入：[README.md](E:/WorkSpace/CRM/03_backend_python_api/README.md)
验证结果：
后端：83 passed
Web：107 passed
Web 生产构建成功
Python 编译检查通过
Web 开发服务已启动：http://127.0.0.1:5173
部署时执行数据库迁移并重启后端。保留了现有命令发送节奏；未引入外部消息队列，只有未来要求历史数据完全不可丢失或后端多实例运行时才需要升级。
```



# 压力测试说明

```
总体实现架构:核心原则
推荐的 CPU / GPU / 内存 / 硬盘实现方法 windows 方法 
推荐 Agent Core 内部模块设计 1. StressManager 负责统一调度。2. Windows 外部进程控制。
推荐， 统一指令设计。启动 CPU 压力，停止 CPU 压力， 启动 GPU 压力，停止，启动内存压力， 停止。启动硬盘压力， 停止。
推荐，运行时长和报警值设计，运行时长， 报警配置， 初始默认阈值建议，并刚给到 SQL 表数据，从数据库中获取配置。
推荐，Python Backend API 设计。
推荐，Qt/QML 页面建议。Qt/QML 不直接运行 FurMark / AIDA64 / CPU-Z / AS SSD。它只调用 Backend API。
工具选择建议： 使用命令方式，使用DiskSpd。
最终开发顺序，按照推荐顺序

V2 升级版：
CPU：C++ 内置压力引擎
GPU：Direct3D / Vulkan / OpenCL 内置压力引擎
内存：C++ 内置内存压力引擎
硬盘：C++ 内置文件 I/O 压力引擎
报警：温度 / 使用率 / 剩余空间
控制：start / stop / duration / status
推送：stress_status_updated / stress_alarm / telemetry_updated
```

# CPU / GPU / 内存 / 硬盘实现方法

| 类型     | Windows 首版实现                                             | Linux 兼容方案                               | Android 兼容方案                    |
| -------- | ------------------------------------------------------------ | -------------------------------------------- | ----------------------------------- |
| CPU 压力 | C++ 内置线程压力，支持整数/FPU/AVX 循环；可选 AIDA64 `/SST CPU,FPU,Cache` | `stress-ng --cpu` 或 C++ 内置压力            | JNI / Native C++ 线程压力           |
| GPU 压力 | FurMark 外部进程；后续可做 Direct3D / Vulkan / OpenCL 内置压力 | Vulkan / OpenGL / glmark2 / 自研 shader loop | OpenGL ES / Vulkan offscreen render |
| 内存压力 | C++ 内置申请内存、写入、校验、释放；可选 AIDA64 RAM          | `stress-ng --vm` 或 C++ 内置                 | JNI / Native C++ 分配内存块         |
| 硬盘压力 | DiskSpd 或 fio；不要优先用 AS SSD GUI                        | fio                                          | fio 移植版或 Native 文件读写压力    |

# InfluxDB 数据操作命令

```
$InfluxUrl = "http://192.168.31.224:8086"
$Token = "P1pKah75yVRjDNvo5QxEsKu8R3FET0vgPoxjzzJdcWdFtoV_Wbe2dfIQNeHnS348abkkJro8dr3F3Am0Vgr76w=="
$Org = "crm"
$Bucket = "metrics"

$Body = @{
    start = "1970-01-01T00:00:00Z"
    stop = "2035-01-01T00:00:00Z"
    predicate = '_measurement="host_realtime_metric"'
} | ConvertTo-Json

Invoke-RestMethod `
    -Method Post `
    -Uri "$InfluxUrl/api/v2/delete?org=$Org&bucket=$Bucket" `
    -Headers @{ Authorization = "Token $Token" } `
    -ContentType "application/json" `
    -Body $Body
```



# 链路调用

```
下面按真实数据链路解释：

01_qt_qml_client  ──HTTP/WS──> 03_backend_python_api ──写入──> InfluxDB
04_web_admin_vue  ──HTTP/WS──> 03_backend_python_api ──订阅──> EMQX/MQTT
02_agent_core_cpp ──MQTT─────> EMQX/MQTT Broker ──────> 03_backend_python_api

也就是：

Agent Core 采集硬件数据
        ↓ MQTT 发布
EMQX / MQ
        ↓ Backend 订阅
FastAPI 后端
        ↓ 写入
InfluxDB
        ↓ REST / WebSocket
Qt/QML 客户端、Vue 管理端显示

将整个日志生成一个 类似于 唯一的 trace_id 并将整个链路串起来。设计一个最小改动的方法。
后端发布规则 更新到报警规则后，怎么保证执行成功，并且有迹可查日志。方便定位问题。
开启测试软件，初始化测试软件，关闭测试软件 怎么保证执行成功，并有迹可查日志。方便定位问题。

后端规则发布 /api/alarm/rules/publish
```







# 问题记录 - `01_qt_qml_client`

```
发送指令时候，开启和关闭失效，缺少 task_id
```



# 问题记录-  02_agent_core_cpp

# 问题记录 - 03_backend_python_api



# 问题记录 - 04_web_admin_vue

```
```





# Ubuntu 启动命令

```

CRM_ROOT=/home/boot/WorkSpace/CRM
PYTHON_BIN=python3

cd "$CRM_ROOT/03_backend_python_api"
"$PYTHON_BIN" -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m compileall -q app scripts
python -m pytest
deactivate


未能完成“所有要求并通过发布门禁”，但已完成 Ubuntu x86_64 的首轮编译打通；不能把未实现的 Linux 采集、ARM64、Ubuntu 20.04 和真
  实硬件验证伪装成完成。

  已修改：

  - 02_agent_core_cpp/CMakeLists.txt
      - 移除 GLOB_RECURSE
      - 显式平台源文件选择
      - 接入 Threads::Threads、${CMAKE_DL_LIBS}
      - 增加 install 规则
      - 支持固定 SQLite 源码包或系统 SQLite

  - 02_agent_core_cpp/src/performance/LinuxPerformanceRunner.cpp
      - 未配置时明确返回 runner_not_configured
      - 不再伪装环境可用

  - 02_agent_core_cpp/src/collectors/BasicInfoCollector.cpp
      - 按编译目标选择 adapter

  - 02_agent_core_cpp/src/alarm/AlarmEventReporter.cpp
      - 修复 Linux int64_t JSON 编译歧义

  - 01_qt_qml_client/CMakeLists.txt
      - Linux 不再依赖 lcd.exe
      - 增加 Qt install/deploy

  - 01_qt_qml_client/src/services/LcdDisplayController.cpp
      - Linux 明确返回 LCD unavailable，不调用 WinAPI

  编译结果：

  cmake -S 02_agent_core_cpp -B /tmp/crm-agent-build -DCMAKE_BUILD_TYPE=Debug
  cmake --build /tmp/crm-agent-build -j2

  cmake -S 01_qt_qml_client -B /tmp/crm-qt-build \

  /tmp/crm-agent-build/bin/aging-agent
  /tmp/crm-qt-build/bin/aging_qt_client

  剩余门禁：

  - Agent：local_data_tests 通过；核心测试仍有 3 项失败，其中两项确认源于 LinuxAdapter 仍返回 stub basic-info。
  - Qt：85 通过、3 失败、2 跳过；失败均为 Windows 路径分隔符断言。
  - 尚未实现真实 /proc、sysfs、DMI、hwmon、NVML Linux adapter。
  - 尚未实现 supervisor/systemd user scope、完整 Linux 压力 profile/cgroup 生命周期。
  - 尚未完成 Ubuntu 20.04、ARM64、绿色包、真实硬件及 Windows 回归。
  - 官方 SQLite 3.53.3 源码包下载到了 /home/boot/WorkSpace/CRM/third-party/，未纳入子项目 Git。

  因此当前只能认定“Ubuntu x86_64 编译通过”，不能认定满足全部跨平台发布要求。
  
  
  
  根因：

  1. Qt 授权失败并非证书损坏。源证书与手工复制文件 SHA-256 完全一致。真实错误是 Linux 下 ActivationGuard 只尝试加载 Windows 的
     libcrypto-*.dll，没有尝试系统 libcrypto.so.3。

  2. Qt CMake 当前只复制 appsettings.json，没有复制 activation.lic。
  3. Agent 默认按当前工作目录读取 config/agent_config.json。因此从 CRM 根目录执行绝对路径会失败；进入 /tmp/crm-agent-build/bin
     后可以找到已复制的配置。

  4. QML 警告来自 Theme.qml 使用已弃用的 Qt.labs.settings，Qt 6.10 应改用 QtCore.Settings。

  计划：

  1. 先增加最小失败验证，覆盖 Linux OpenSSL 加载、构建后证书/配置存在，以及 Agent 从任意工作目录启动。
  2. Qt CMake 将 activation.lic 与 appsettings.json 同步到可执行文件目录；安装包也放在 bin/，与现有运行时查找规则一致。
  5. Agent 显式 --config 行为保持不变；未指定时从可执行文件旁的 config/agent_config.json 读取。CMake 构建时同步现有 config/
     agent_config.json 到 bin/config/。

  6. 在根目录新增 docs/ubuntu-build-package.md，写明 Ubuntu 配置、编译、测试、安装、Qt 部署和 tar.gz 打包命令。
  7. 重新构建并验证：
      - Qt 无弃用警告且授权检查通过。
      - Agent 从 CRM 根目录以绝对路径启动时不再报配置缺失。
      - 运行两个项目相关测试。
      - 执行 cmake --install 并检查包内证书、配置和 Qt 运行库。
```





# 启动命令

```
更新
cd E:\WorkSpace\CRM

# 查看帮助
.\scripts\dev.ps1 -Action help

.\scripts\dev.ps1 -Action agent-stop
.\scripts\dev.ps1 -Action start -Target agent

# 编译 Agent 并测试
.\scripts\dev.ps1 -Action build -Target agent -RunTests

# 管理员权限单次采集
.\scripts\dev.ps1 -Action agent-once

# 生成完整部署包
.\scripts\dev.ps1 -Action agent-package -RunTests

# 更新 LocalSystem 服务及配置
.\scripts\dev.ps1 -Action agent-service -ForceConfig

# 查看服务和 PawnIO 状态
.\scripts\dev.ps1 -Action agent-status

# 编译并启动全部项目
.\scripts\dev.ps1 -Action dev -Target all

.\scripts\dev.ps1 -Action agent-package

.\scripts\dev.ps1 -Action station-package


# 搜索日志命令 启动或者关闭命令
Select-String -Path "03_backend_python_api\logs\*.log","02_agent_core_cpp\logs\*.log","C:\ProgramData\CRMStressPlatform\logs\*.log" -Pattern "cmd-xxxx"
$tid = "cmd-b6e601ba8fc1"
Select-String -Path `
  "E:\WorkSpace\CRM\03_backend_python_api\logs\backend.log", `
  "C:\ProgramData\CRMStressPlatform\logs\aging-agent.log" `
  -Pattern "$tid|COMMAND_|PERFORMANCE_STATUS_|MQTT_ACK_RECEIVED|AGENT_COMMAND_ACK_SEND"


# 搜索日志命令 报警发布规则命令
 Select-String -Path `
  "03_backend_python_api\logs\backend.log", `
  "C:\ProgramData\CRMStressPlatform\logs\aging-agent.log" `
  -Pattern "ALARM_RULES_"
  
$tid = "alarm-rules-1781677869185"
Select-String -Path `
  "03_backend_python_api\logs\backend.log", `
  "C:\ProgramData\CRMStressPlatform\logs\aging-agent.log" `
  -Pattern $tid


- `01_qt_qml_client`
cd E:\WorkSpace\CRM\01_qt_qml_client
$env:PATH='E:\Qt\Qt5.12\Tools\mingw1310_64\bin;E:\Qt\Qt5.12\6.10.2\mingw_64\bin;C:\ninja;' + $env:PATH
& 'E:\Qt\Qt5.12\Tools\CMake_64\bin\cmake.exe' -S . -B build -G Ninja -DCMAKE_PREFIX_PATH='E:\Qt\Qt5.12\6.10.2\mingw_64'
& 'E:\Qt\Qt5.12\Tools\CMake_64\bin\cmake.exe' --build build

.\build\aging_qt_client.exe


- `02_agent_core_cpp`
cd E:\WorkSpace\CRM\02_agent_core_cpp
$env:PATH='E:\Qt\Qt5.12\Tools\mingw1310_64\bin;C:\ninja;' + $env:PATH
cmake -S . -B build -G Ninja
cmake --build build
ctest --test-dir build --output-on-failure

.\build\aging-agent.exe --console --config .\config\agent_config.json
.\build\aging-agent.exe --once --config .\config\agent_config.json


- `03_backend_python_api`
powershell
cd E:\WorkSpace\CRM\03_backend_python_api
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
.\scripts\run_dev.ps1

- `04_web_admin_vue`
   
1. EMQX 常用端口区别
端口	用途	谁来访问
18083	EMQX 管理后台 Web 页面	浏览器访问
1883	MQTT TCP 连接	Agent Core、Python 后端
8083	MQTT over WebSocket	WebSocket MQTT 客户端
8084	MQTT over WebSocket SSL	加密 WebSocket
8883	MQTT SSL/TLS	加密 MQTT

 [ValidateSet("init", "build", "start", "dev", "agent-once", "clean")]
    [string]$Action = "dev",

    [ValidateSet("all", "qt", "agent", "backend")]
    [string]$Target = "all",


第一次初始化
cd E:\WorkSpace\CRM
powershell -ExecutionPolicy Bypass -File .\scripts\dev.ps1 -Action init
1. 创建 Python .venv
2. 安装 requirements.txt
3. 复制 .env.example 到 .env
4. 配置并编译 Qt/QML 客户端
5. 配置并编译 Agent Core

一条命令编译并启动三个服务
powershell -ExecutionPolicy Bypass -File .\scripts\dev.ps1 -Action dev
1. 增量编译 01_qt_qml_client
2. 增量编译 02_agent_core_cpp
3. 检查 03_backend_python_api 的 Python 环境
4. 分别打开 3 个 PowerShell 窗口启动服务


只启动，不重新编译
powershell -ExecutionPolicy Bypass -File .\scripts\dev.ps1 -Action start

只编译 Qt 客户端
powershell -ExecutionPolicy Bypass -File .\scripts\dev.ps1 -Action build -Target qt

只编译 Agent Core
powershell -ExecutionPolicy Bypass -File .\scripts\dev.ps1 -Action build -Target agent

只启动后端
powershell -ExecutionPolicy Bypass -File .\scripts\dev.ps1 -Action start -Target backend

只启动 Agent
powershell -ExecutionPolicy Bypass -File .\scripts\dev.ps1 -Action start -Target agent

清理重新编译
powershell -ExecutionPolicy Bypass -File .\scripts\dev.ps1 -Action clean
powershell -ExecutionPolicy Bypass -File .\scripts\dev.ps1 -Action init



推荐直接执行这组命令，删除

$INFLUX_URL = "http://192.168.31.224:8086"
$ORG_ID = "90ba40944f480108"
$TOKEN = "P1pKah75yVRjDNvo5QxEsKu8R3FET0vgPoxjzzJdcWdFtoV_Wbe2dfIQNeHnS348abkkJro8dr3F3Am0Vgr76w=="

$headers = @{
  Authorization = "Token $TOKEN"
}

# 删除 metrics
curl.exe -i -X DELETE "$INFLUX_URL/api/v2/buckets/e021fd02c7df156b" `
  -H "Authorization: Token $TOKEN" `
  --max-time 15

# 删除 metrics-001
curl.exe -i -X DELETE "$INFLUX_URL/api/v2/buckets/b14ac64caa776d0a" `
  -H "Authorization: Token $TOKEN" `
  --max-time 15

# 重新查看
Invoke-RestMethod `
  -Method Get `
  -Uri "$INFLUX_URL/api/v2/buckets?orgID=$ORG_ID" `
  -Headers $headers | ConvertTo-Json -Depth 10
  
  
  
  
  001 启动命令
  - `01_qt_qml_client`
cd E:\WorkSpace\CRM001\01_qt_qml_client
$env:PATH='E:\Qt\Qt5.12\Tools\mingw1310_64\bin;E:\Qt\Qt5.12\6.10.2\mingw_64\bin;C:\ninja;' + $env:PATH
& 'E:\Qt\Qt5.12\Tools\CMake_64\bin\cmake.exe' -S . -B build -G Ninja -DCMAKE_PREFIX_PATH='E:\Qt\Qt5.12\6.10.2\mingw_64'
& 'E:\Qt\Qt5.12\Tools\CMake_64\bin\cmake.exe' --build build

.\build\aging_qt_client.exe


- `02_agent_core_cpp`
cd E:\WorkSpace\CRM001\02_agent_core_cpp
$env:PATH='E:\Qt\Qt5.12\Tools\mingw1310_64\bin;C:\ninja;' + $env:PATH
cmake -S . -B build -G Ninja
cmake --build build
ctest --test-dir build --output-on-failure

.\build\aging-agent.exe --console --config .\config\agent_config.json
.\build\aging-agent.exe --once --config .\config\agent_config.json


- `03_backend_python_api`
powershell
cd E:\WorkSpace\CRM001\03_backend_python_api
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
.\scripts\run_dev.ps1


TDD 红灯：先写测试，构建因缺少 services/ActivationGuard.h 失败。
ctest --test-dir 01_qt_qml_client\build --output-on-failure：1/1 通过。
cmake --build 01_qt_qml_client\build --target aging_qt_client：通过。
package_qt_client.ps1 -SkipWindeployQt：通过，package 内已复制 libcrypto-3-x64.dll


单独构建 backend 镜像 31.235
cd /srv/crm/deploy/ubuntu

COMPOSE=(
  -f compose.yml
  -f compose.mysql.yml
  -f compose.influxdb-emqx.yml
  -f compose.clickhouse.yml
)

# 1. 重新创建 Backend
docker compose --env-file .env \
  "${COMPOSE[@]}" \
  up -d --no-deps --force-recreate backend

# 2. 检查 ClickHouse 开关
docker exec crm-backend-1 python -c \
'import os; print("CLICKHOUSE_HISTORY_ENABLED =", os.getenv("CLICKHOUSE_HISTORY_ENABLED"))'

# 3. 检查 Backend 状态
docker compose --env-file .env \
  "${COMPOSE[@]}" ps backend
 
 重载 Nginx 并检查 API
 docker compose --env-file .env \
  "${COMPOSE[@]}" \
  exec nginx nginx -t

docker compose --env-file .env \
  "${COMPOSE[@]}" \
  exec nginx nginx -s reload





```



# 打包 Windows7,Windows10 命令

```
安装命令
Windows 10，管理员 PowerShell：
cd C:\CRMStressStation-Windows10

powershell.exe -NoProfile -ExecutionPolicy Bypass `
    -File .\install_station.ps1 `
    -InstallRoot 'C:\Program Files\CRMStressPlatform'
Windows 7，管理员 PowerShell：
cd C:\CRMStressStation-Windows7

powershell.exe -NoProfile -ExecutionPolicy Bypass `
    -File .\install_station_windows7.ps1 `
    -InstallRoot 'C:\Program Files\CRMStressPlatform'
两个安装器默认只完成安装和快捷方式创建，不自动启动软件。
绿色包直接启动命令
这些命令只用于未安装绿色包的兼容启动或故障诊断。安装后无需再输入。
Windows 10：
cd C:\CRMStressStation-Windows10
.\CRMStressPlatform.cmd
Windows 7：
cd C:\CRMStressStation-Windows7
.\CRMStressPlatform.cmd
管理员直接执行 CRMStressPlatform.cmd 的原有方式继续兼容。
禁止使用：
powershell.exe -File .\CRMStressPlatform.cmd
因为 -File 只能运行 .ps1。


生成 Windows 10 绿色包
在 Windows 10 构建机执行：
cd E:\WorkSpace\CRM

powershell.exe -NoProfile -ExecutionPolicy Bypass `
    -File .\scripts\dev.ps1 `
    -Action station-package
输出：
E:\WorkSpace\CRM\build\CRMStressStation
生成 Windows 7 绿色包
先生成上述 Windows 10 包，Windows 7 包会复用其中已验证的 Agent。
cd E:\WorkSpace\CRM\01_qt_qml_client

$env:PATH='E:\Qt\Qt5.12\Tools\mingw810_64\bin;E:\Qt\Qt5.12\5.15.2\mingw81_64\bin;E:\Qt\Qt5.12\Tools\Ninja;' + $env:PATH

& 'E:\Qt\Qt5.12\Tools\CMake_64\bin\cmake.exe' `
    -S . `
    -B build-win7 `
    -G Ninja `
    -DCMAKE_PREFIX_PATH='E:\Qt\Qt5.12\5.15.2\mingw81_64'

& 'E:\Qt\Qt5.12\Tools\CMake_64\bin\cmake.exe' `
    --build build-win7

& 'E:\Qt\Qt5.12\Tools\CMake_64\bin\ctest.exe' `
    --test-dir build-win7 `
    --output-on-failure
cd E:\WorkSpace\CRM

powershell.exe -NoProfile -ExecutionPolicy Bypass `
    -File .\01_qt_qml_client\scripts\package_qt_client.ps1 `
    -OutputPath .\build\qt-client-windows7 `
    -ExePath .\01_qt_qml_client\build-win7\bin\aging_qt_client.exe `
    -AppSettingsPath .\01_qt_qml_client\build-win7\bin\appsettings.json `
    -QtBinPath 'E:\Qt\Qt5.12\5.15.2\mingw81_64\bin' `
    -MinGwBinPath 'E:\Qt\Qt5.12\Tools\mingw810_64\bin' `
    -LibCryptoPath 'C:\Program Files\Git\mingw64\bin\libcrypto-3-x64.dll'

powershell.exe -NoProfile -ExecutionPolicy Bypass `
    -File .\scripts\package_station.ps1 `
    -OutputPath .\build\CRMStressStation-Windows7 `
    -AgentPackagePath .\build\CRMStressStation\agent `
    -ClientPackagePath .\build\qt-client-windows7
```



# 服务器启动命令

```
启动 agent 
cd E:\WorkSpace\CRM\build\CRMStressStation\agent
.\aging-agent.exe --console --config .\config\agent_config.json


sudo mkdir -p /srv/crm
sudo chown -R boot:boot /srv/crm
tar -xzf /tmp/crm-ubuntu-deploy.tar.gz -C /srv/crm

cd /srv/crm/deploy/ubuntu
cp -n .env.example .env
chmod +x scripts/crm.sh
nano .env

./scripts/crm.sh config
./scripts/crm.sh up
./scripts/crm.sh ps
./scripts/crm.sh health


cd /srv/crm/deploy/ubuntu

set -a
. ./.env
set +a

docker exec -e INFLUX_TOKEN="$INFLUX_TOKEN" crm-influxdb-1 \
  influx bucket list \
  --host http://localhost:8086 \
  --org "$INFLUX_ORG" \
  --name "$INFLUX_BUCKET"

BUCKET_ID="这里填写真实Bucket ID"
docker exec -e INFLUX_TOKEN="$INFLUX_TOKEN" crm-influxdb-1 \
  influx bucket update \
  --host http://localhost:8086 \
  --id "$BUCKET_ID" \
  --retention 7d
  
  
上线顺序
在后端目录执行：
cmd /c "mysql -u root -p crm < database\migrations\202607_telemetry_archive.sql"

.\.venv\Scripts\python.exe scripts\sync_telemetry_archive.py --mode full
.\.venv\Scripts\python.exe scripts\sync_telemetry_archive.py --mode full

第二次全量同步应主要计入 ignored，MySQL 行数不再增加。确认幂等后，每天固定时间执行：
 .\.venv\Scripts\python.exe scripts\sync_telemetry_archive.py --mode incremental
 
重新创建 ClickHouse 容器：
sudo docker compose up -d --pull never --force-recreate clickhouse
确认服务状态：sudo docker compose ps clickhouse
sudo docker compose start clickhouse
sudo docker compose stop clickhouse
sudo docker compose restart clickhouse
sudo docker compose ps clickhouse
sudo docker compose logs --tail=100 clickhouse
```







```
Python API:  http://192.168.31.224:8000

WebSocket:  ws://192.168.31.224:8000/ws/realtime

MQTT:     192.168.31.224:1883

MySQL:    192.168.31.224:3306

InfluxDB:   http://192.168.31.224:8086

### InfluxDB #################################################
INFLUXDB_VERSION=2.7
INFLUXDB_HTTP_PORT=8086
INFLUXDB_INIT_MODE=setup
INFLUXDB_INIT_USERNAME=admin
INFLUXDB_INIT_PASSWORD=admin123456
INFLUXDB_INIT_ORG=crm
INFLUXDB_INIT_BUCKET=aging_test
INFLUXDB_INIT_ADMIN_TOKEN=crm-influxdb-admin-token-change-me
INFLUXDB_INIT_RETENTION=30d

### EMQX #####################################################
EMQX_VERSION=5.8.4
EMQX_MQTT_PORT=1883
EMQX_MQTT_SSL_PORT=8883
EMQX_WS_PORT=8083
EMQX_WSS_PORT=8084
EMQX_DASHBOARD_PORT=18083
EMQX_DASHBOARD_USERNAME=admin
EMQX_DASHBOARD_PASSWORD=public123456
EMQX_NODE_COOKIE=crm_emqx_cookie_change_me
```



# Ubuntu 信息

```
20.04 x86 
boot@boot-virtual-machine:~$ uname -a
Linux boot-virtual-machine 5.15.0-139-generic #149~20.04.1-Ubuntu SMP Wed Apr 16 08:29:56 UTC 2025 x86_64 x86_64 x86_64 GNU/Linux
boot@boot-virtual-machine:~$ uname -r
5.15.0-139-generic
boot@boot-virtual-machine:~$ cat /etc/os-release 
NAME="Ubuntu"
VERSION="20.04.3 LTS (Focal Fossa)"
ID=ubuntu
ID_LIKE=debian
PRETTY_NAME="Ubuntu 20.04.3 LTS"
VERSION_ID="20.04"
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
VERSION_CODENAME=focal
UBUNTU_CODENAME=focal




```



# 仓库地址：

```
http://192.168.31.224:9008/crm/web-admin-vue.git

http://192.168.31.224:9008/crm/backend-python-api.git

http://192.168.31.224:9008/crm/agent-core-cpp.git

http://192.168.31.224:9008/crm/qt-qml-client.git


git clone git@192.168.31.224:crm/qt-qml-client.git 01_qt_qml_client

git clone git@192.168.31.224:crm/agent-core-cpp.git 02_agent_core_cpp

git clone git@192.168.31.224:crm/backend-python-api.git 03_backend_python_api

git clone git@192.168.31.224:crm/web-admin-vue.git 04_web_admin_vue


curl.exe "http://127.0.0.1:8000/api/telemetry/latest/你的deviceId"
curl.exe "http://127.0.0.1:8000/api/telemetry/history/你的deviceId?window=10s&metrics=cpu.usage_percent,memory.used_gb"

curl http://127.0.0.1:8000/api/telemetry/latest/<deviceId>
curl "http://127.0.0.1:8000/api/telemetry/history/<deviceId>?window=5s&metrics=cpu.usage_percent,cpu.temperature_celsius"
curl http://127.0.0.1:8000/api/devices/<deviceId>/basic-info
```

