# SimpleAudioSample 原理与学习指南

本文面向第一次接触 Windows 音频内核驱动（PortCls/WaveRT）的工程师，结合本仓库下 audio/simpleaudiosample 示例，解释其工作原理、关键代码与数据流，并给出循序渐进的学习路线与练习建议。

- 示例位置: audio/simpleaudiosample
- 目标系统: Windows 10/11，WDK + Visual Studio 2022
- 驱动类型: WDM + PortCls（音频类驱动），实现 WaveRT 渲染/采集 和 Topology 控制
- 设备形态: 虚拟音频适配器（无真实硬件），包含一个扬声器渲染端点和一个麦克风阵列采集端点

一、整体架构与原理

1) PortCls + Miniport 模型
- Windows 音频栈将类通用逻辑放在 PortCls（音频类驱动）中，厂商/示例只需实现 Miniport 接口：
  - Topology Miniport: 控制路径（音量、静音、切换、Jack 描述等）
  - WaveRT Miniport: 数据路径（渲染/采集音频流、环形缓冲、通知）
- 本示例在驱动加载时由 PortCls 调用，注册并安装 Topology 与 WaveRT 两类 miniport，并在两者之间建立物理连接（桥接 pin）。

2) 虚拟设备与端点
- 示例通过“虚拟音频设备”模拟硬件：
  - 扬声器（渲染）端点：SystemRenderPin
  - 麦克风阵列（采集）端点：SystemCapturePin（采集数据由内置正弦波发生器产生）
- 端点的 Filter 描述（Pins/Nodes/Connections）在 Source/Filters 目录中定义，并在 miniport 中暴露给 PortCls。

3) WaveRT 原理（数据路径）
- WaveRT 使用共享内存环形缓冲 + 通知机制：系统音频引擎和 miniport 共享 DMA buffer 的读写位置。
- 本示例无真实 DMA，使用内核定时器 + DPC 模拟“硬件推进/中断”，周期性更新位置并进行通知：
  - 渲染：系统写入 buffer，miniport 可选择将数据写入文件（用于可视化验证）
  - 采集：ToneGenerator 生成正弦波写入 buffer，系统从中读取

4) Topology 原理（控制路径）
- 暴露音量、静音、峰值表等节点与属性处理程序，响应上层（音量合成器、控制面板）发起的 KS 属性请求。
- 还实现 Jack 描述相关的属性，供系统查询端点状态/能力。

二、关键模块与代码入口

- Source/Main/adapter.cpp
  - DriverEntry：创建 WDF miniport 驱动对象；调用 PcInitializeAdapterDriver 让 PortCls 进入接管
  - AddDevice/StartDevice：安装端点的 Topology/WaveRT 过滤器，建立连接
  - 注册表参数读取：DoNotCreateDataFiles（是否把渲染数据写文件）、DisableToneGenerator（是否关闭正弦波）

- Source/Main/minwavert.cpp（WaveRT miniport，本体）
  - CreateMiniportWaveRTSimpleAudioSample：创建 WaveRT miniport 实例
  - Init：初始化 DRM/事件等；渲染端为系统流分配结构
  - DataRangeIntersection：与客户端格式求交；麦克风阵列端点限定为示例内置唯一格式
  - NewStream：校验 pin/方向/格式 → 创建流对象（CMiniportWaveRTStream）

- Source/Main/minwavertstream.cpp（WaveRT 流）
  - Init：
    - 解析 WAVEFORMAT，分配缓冲、音量/静音/电平数组
    - 采集流：根据注册表读取 HostCaptureTone*，初始化 ToneGenerator（频率/幅值/DC 偏置/初相）
    - 渲染流：如未禁用，初始化保存到文件（CSaveData）
    - 创建高精度内核计时器与 DPC，模拟硬件周期通知
  - AllocateBufferWithNotification/FreeBufferWithNotification：环形缓冲分配与通知粒度
  - GetPosition/SetState：推进播放/采集位置、状态机（STOP/PAUSE/RUN）

- Source/Main/mintopo.cpp + Source/Main/basetopo.cpp
  - Topology miniport 与基类，共享常用属性处理逻辑（音量、静音、Jack 描述等）

- Source/Utilities/ToneGenerator.*
  - 正弦波发生器，支持 8/16/24/32bit，按格式逐帧写入
  - g_DisableToneGenerator=1 或静音时输出全零

- Source/Utilities/savedata.*
  - CSaveData 将渲染数据写为 .wav（用于验证渲染路径确实在工作）

- Source/Filters/* 与 Source/Inc/*
  - 端点的拓扑/波形过滤器描述、端点枚举、常量、辅助宏等

- Source/Main/SimpleAudioSample.inx（INF 模板）
  - 以 ROOT\SimpleAudioSample 枚举；注册端点接口类别；启用事件驱动模式；配置 WDF/KMDF

三、数据流与运行时行为（简述）

- 渲染（播放）
  1) 系统层写入环形缓冲
  2) Miniport 定时“推进”读指针，必要时将数据写入文件（DoNotCreateDataFiles=0）
  3) 触发通知，驱动与系统共同保持位置一致性

- 采集（录音）
  1) 定时器回调在缓冲中写入正弦波数据
  2) 系统层从缓冲读取，应用看到的就是“麦克风阵列”输入
  3) 通过注册表可调整正弦波频率/幅值/DC 偏置/初相

四、注册表参数（示例驱动 Parameters 分支）

路径：\REGISTRY\MACHINE\SYSTEM\ControlSetxxx\Services\SimpleAudioSample\Parameters
- DoNotCreateDataFiles（DWORD）：1=默认不写文件，0=将渲染数据输出到 wav
- DisableToneGenerator（DWORD）：1=采集端静音（禁用正弦波），0=启用
- HostCaptureToneFrequency（DWORD）：采集正弦波频率（Hz），默认 RAW 模式 1000、非 RAW 2000
- HostCaptureToneAmplitude（DWORD）：-100..100（幅值归一化）
- HostCaptureToneDCOffset（DWORD）：-100..100（直流偏置）
- HostCaptureToneInitialPhase（DWORD）：-31416..31416（相位×1e4）

五、如何学习：建议路线

阶段 1：跑通样例
- 按 README.md 的 Build/Run 指南，用 DevCon 安装 ROOT\SimpleAudioSample 设备
- 声音设置中将“Virtual Audio Device (WDM) – Simple Audio Sample”设为默认播放设备
- 播放任意音频，观察音量电平是否跳动；如 DoNotCreateDataFiles=0，可在生成的 wav 文件中看到数据

阶段 2：代码导读顺序
1) adapter.cpp：驱动入口、设备安装、注册表读取
2) Source/Filters 与 Source/Inc：端点描述、常量与辅助
3) minwavert.cpp：WaveRT miniport 的格式协商、流创建
4) minwavertstream.cpp：缓冲分配、定时器/DPC、位置推进、保存文件/正弦波生成
5) mintopo.cpp/basetopo.cpp：属性处理与 Jack 描述

阶段 3：小实验（动手加深理解）
- 修改采集频率：通过注册表 HostCaptureToneFrequency 调整，验证录音数据频谱
- 变更支持格式：在 Filters 中增减支持的 WaveFormat，观察系统可用格式的变化
- 关闭正弦波：设置 DisableToneGenerator=1，采集端变为静音
- 改写保存策略：调整 CSaveData 的最大写入块（SetMaxWriteSize），观察写盘行为
- 实现一个自定义拓扑属性：在 basetopo/mintopo 中添加新的 KS 属性并测试 Control Panel 交互

阶段 4：深入文档与调试
- 阅读 PortCls/WaveRT/KS 属性模型文档（见下方参考）
- 使用 DPF 宏（ksdebug.h）观察执行路径；用内核调试器调试定时器/DPC 回调
- 学习 DRM/Etw 记录（m_pDrmPort、WriteEtwEvent 等）

六、常见问题
- 未签名：测试签名/关闭安全启动/启用内核调试；详见 README.md 的“运行样例”和 Driver Signing 文档
- 无数据文件：默认不写文件，需将 DoNotCreateDataFiles=0，并确保驱动有写入权限
- 格式不匹配：DataRangeIntersection 只接受特定格式（尤其麦克风阵列），必要时扩展 Filters 中的支持列表

七、参考资料（Microsoft Docs）
- Port Class (PortCls) 驱动模型: https://learn.microsoft.com/windows-hardware/drivers/audio/port-class
- WaveRT 端口驱动: https://learn.microsoft.com/windows-hardware/drivers/audio/wavert-port-driver
- 内核流 (Kernel Streaming) 与 Topology: https://learn.microsoft.com/windows-hardware/drivers/audio/audio-miniport-driver
- KS 属性与事件: https://learn.microsoft.com/windows-hardware/drivers/stream/kernel-streaming
- 驱动签名: https://learn.microsoft.com/windows-hardware/drivers/install/driver-signing
- DevCon 工具: https://learn.microsoft.com/windows-hardware/drivers/devtest/devcon

如需对照英文版的构建/部署/测试流程，请查看同目录下的 README.md。
