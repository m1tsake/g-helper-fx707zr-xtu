# FX707ZR · PL1 / PL2

[中文说明](../README.md) · [English guide](../README.en.md) · [CSV](samples.csv)

ASUS TUF Gaming F17 FX707ZR · BIOS 316 · Core i7-12700H · RTX 3070 Laptop · XTU 7.14.2.71 · AC

| 阶段 / Phase | PL1 / PL2 (W) | 样本数 / n | 封装功耗均值 / Mean package (W) | 最低–最高 / Min–max (W) | GPU fan (RPM) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 30 / 30 | 10 | 30.71 | 27.83–37.04 | 3000–3100 |
| 2 | 40 / 40 | 10 | 39.27 | 36.48–41.47 | 3000–3100 |
| 3 | 30 / 30 | 10 | 30.03 | 28.98–33.16 | 3000–3100 |

### 方法与限制

2026-12-16，在同源的测试构建里触发滑块事件。禁用了配置保存和华硕固件写入，通过 Intel XTU 写入并读回两项功耗限制。四个低优先级 CPU 计算线程持续运行，每段约每秒采样一次，取全部 10 次读数的算术平均，保留切换后的首个样本。Windows Energy Meter 的 RAPL_Package0_PKG 功率计数器读数除以 1000 得到瓦数。每段之间存在设置和回读间隔。

测试版退出时读回 90/115 W。随后在本机安装的应用中，独立读取到 PL1/PL2 为 65/90 W，另取五次 GPU 风扇读数为 3000–3100 RPM。65/90 W 是限值，不能当作实际耗电量。上述写入测试使用较早的 7.14.2.71 专用构建。新版在同一台机器上只读探测通过。公开包加入了 7.14.x 检测并移除调试信息，未重新进行负载写入测试。

### Method and limits

On 2026-12-16, an instrumented build triggered the UI slider events with configuration saves and ASUS firmware writes disabled. XTU writes and readbacks were live. Four below-normal-priority CPU worker threads ran during the sequence. Each phase uses the arithmetic mean of all ten readings at roughly one-second intervals, including the first reading. Windows Energy Meter power for RAPL_Package0_PKG was divided by 1000 to obtain watts. Allow for gaps between phases while applying and checking limits.

The test build reported 90/115 W on release. A separate read after local installation confirmed 65/90 W limits and five GPU fan readings of 3000–3100 RPM. The limits are settings, not a measurement of power draw. These write tests used the earlier 7.14.2.71-specific build. The new 7.14.x bridge passed a read-only probe on the same machine. The public build omits debug symbols and has not repeated the load test. The experiment covers one machine and a short CPU workload only.

[Samples](samples.csv) include phase and sample index, power in watts, fan speeds in RPM and temperatures in °C. Timestamps, paths and personal configuration are omitted.
