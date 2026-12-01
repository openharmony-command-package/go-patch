# Go OHOS 验证结果

## Issue #1 · ARMv7 c-shared 外部链接

Go 1.27.3 的 Darwin/arm64 发布包在 ARMv7 长跳转路径上会对 `__tls_get_addr`
产生 `R_ARM_REL32`。用 `-ldflags=-debugtramp=2` 可在现有的小型 cgo 共享库上复现。
修复后，`go.o` 的两处调用均保留 `R_ARM_CALL`，NDK 的 LLD 通过 PLT 完成链接。

2026-11-30 使用 SDK 26.0.0.105 构建，在官方 QEMU `v20261117` 的 ARMv7、
ARM64、x86_64 三个 phone 镜像内签名并运行。三者的纯 Go、cgo、四个 C 线程
通过 `dlopen` 回调 Go、`c-archive` 回调均通过。ARMv7 额外加载并运行了强制
长跳转版本。镜像、工具、产物与运行日志的 SHA256 见[专项报告](test-results/issue-1-arm-c-shared.json)。

## C20 发布基线

C20 的验证基线为 Go 1.27.3、ABI revision 2。修正版 C20 补丁 SHA256：
`cb9c9199b60e78fcb052526b86dcb657c11b07e4dbd3d13b757ddfa583cb8d69`。
下表为该补丁的完整套件结果。

| C20 项目 | ARM64 | ARMv7 | x64 |
|---|---|---|---|
| SDK 纯 Go/cgo/c-shared/c-archive 构建运行 | 通过 | 通过 | 通过 |
| 系统集成 28 项 | 通过 | 通过 | 通过 |
| 原生完整标准库、工具链 | 450 pass / 249 skip | 439 pass / 247 skip（r2） | 441 pass / 250 skip |
| 官方语言用例（全部 2733 个） | 2673 pass / 60 skip | 2656 pass / 77 skip | 2686 pass / 47 skip |
| 自签名边界 | 通过 | 通过 | 通过 |
| 原生宿主构建三目标并直接执行 | 通过 | 通过 | 通过 |

ARM64 C20 完整套件为 **450 pass / 249 skip / 0 fail**，退出状态 0；官方语言
文件全部 2733 个注册，其中 2673 pass、60 skip。见
[C20 ARM64](test-results/arm64-cgo1-c20-r1.json)。运行时 HiLog 的 NOSPLIT
路径已改为独立浅调用链及三架构叶汇编入口；debug `-N -l` 和标准库中禁用内联
的构建不再超出系统栈限制。新增关闭 stdout/stderr、显式空 TZ、debug 构建三项
系统检查。系统接口说明见 [中英文集成文档](INTEGRATION.zh-CN.md)。

macOS arm64/amd64（含 Rosetta）已运行 C20 Go，构建三目标 pure/cgo/c-shared/
c-archive。Linux arm64/amd64（容器）已运行 C20 Go 并构建三目标纯 Go 程序。
Windows 两架构构建完成，仍只有静态格式证据；不计为 Windows 实际运行通过。
九种工具链归档保留在本地 dist；最终归档验收由 `verify-release.py --require-validation` 记录在 `dist/release-manifest.json`。重包必须保持 [72 项原生文件及四种宿主 Go
校验和](test-results/tested-toolchains.json) 不变。

C20 补丁已在全新官方归档基线上应用，全部 190 个适配源码逐文件一致，见
[补丁复现](test-results/source-reproduction.json)。本轮该检查没有额外运行
一次 make，不能将历史 C18 的 clean make 证据重标为 C20。

C19 ARM64 全套失败于 time.TestEnvTZUsage 和三个 debug 构建；x64 语言套件
2733 个完整执行，2682 pass、47 skip、4 fail，均为 HiLog NOSPLIT 构建限制。
失败轮次及原始输入不覆盖为通过，汇总位于
[history/c19-integration-1c](test-results/history/c19-integration-1c/)。ARMv7 旧语言套件为 2656 pass/77 skip；旧原生套件已结束，
438 pass/247 skip/1 fail，仅 time.TestEnvTZUsage 失败。
x64 旧原生套件已结束，为 437 pass/250 skip/4 fail；失败涉及旧版时区用例及
HiLog NOSPLIT 构建限制，报告已归档。x64 已部署 C20，28 项系统检查和签名边界
通过。三架构 C20 官方语言用例已全部通过，ARMv7/x64 均无过滤，输入哈希
复核一致；见 [ARMv7 语言报告](test-results/language-arm-full-c20.json) 和
[x64 语言报告](test-results/language-amd64-full-c20.json)。
x64 C20 原生完整套件已通过，441 pass/250 skip/0 fail，退出状态 0，见
[x64 原生报告](test-results/amd64-cgo1-c20-r1.json)。
ARMv7 r1 在 305 pass/156 skip 后出现 guest 内核 RCU stall，HDC 失联，未生成
完成状态；已保存磁盘副本并离线提取原始日志，明确记为未完成，根因仍未确定。
故障实例已关闭，参见 [r1 原始结果](test-results/arm-cgo1-c20-r1.json) 和
[基础设施记录](test-results/arm-c20-r1-infrastructure.json)。
仅补跑未完成的 ARMv7 原生完整套件，编号 arm-cgo1-c20-r2；使用新启动的同一
固定 POSIX 镜像，受测 Go、测试依赖及 190 个适配源码均核对一致，见
[恢复输入](test-results/recovery-arm-c20-r2-inputs.json)。r2 已完整通过，439 pass/247 skip/0 fail，
退出状态 0，见 [ARMv7 原生报告](test-results/arm-cgo1-c20-r2.json)。
三架构原始日志和输入经 `verify-validation.py` 核验，已生成当前补丁
[accepted=true 总报告](test-results/summary.json)，没有混用旧补丁结果。

所有完整套件使用官方 short 模式、CGO_ENABLED=1。ARM64 运行完整 native dist；
ARM/x64 的原生标准库/工具链及全部 2733 个官方语言用例分开执行，语言采用
官方 runOnHost/-target，产物仍在对应完整 OHOS QEMU 内签名执行，不使用
user-mode QEMU 代替系统。Cgo=0、netgo、PIE、debug 和日志/CA/时区/Context/
libc socket 路径另有专项覆盖，不能描述成 cgo=0 全套。

ARMv7 使用固定镜像的 POSIX 配置，停止故障图形服务并仅修改私有镜像的两个
critical 标志，保留 inode、权限和 SELinux 属性，不修改系统库。ARM64/x64
使用 stock 镜像；测试停止 powermgr，采用 GOMAXPROCS=2、GOFLAGS=-p=1、
dist -maxbg=1，包内并发用例保留。具体输入、页大小、内存和超时倍率随每轮报告
保存，详见 [QEMU](QEMU.md)。测试结束后收集日志并关闭本任务实例。

签名边界和原生九组合必须与 C20 完整套件的受测 Go 二进制一致。
`scripts/verify-release.py --require-validation` 门槛保持不变，当前三架构完整证据已满足。
三架构签名和原生九组合已通过，分别见
[签名边界](test-results/signing-boundary.json) 和 [原生矩阵](test-results/native-targets.json)。
ARM64 已在完成全部接收目标验证后关闭，已确认 launcher/QEMU 进程退出，见
[ARM64 关机记录](test-results/qemu-shutdown-arm64-c20.json)。x64 已在全量完成后关闭，
见 [x64 关机记录](test-results/qemu-shutdown-amd64-c20.json)。ARMv7 r2 完成后亦已关闭，
见 [ARMv7 关机记录](test-results/qemu-shutdown-arm-c20-r2.json)。本任务已无活动 QEMU。
HiShell 真机、应用 UID/私有目录、其他 API 版本、
真实 MTE/不同页大小内核仍未验证。

配套 gomobile 已完成三架构真实 Ark 各 29 项和宿主 Node 27 项，HAP 编译及库
一致性检查通过；镜像缺少 `/dev/code_sign`、`/dev/xpm`，签名 HAP 正常安装返回
9568404，应用执行不计通过。用户于 2026-10-23 确认先完成 HAR 绑定与三架构交付，
QEMU 内暂缓签名 HAP 验证，使用显式 `--validation-scope har` 验收绑定链路；
默认完整应用门槛不变，Go 原生自签名验证继续保留。见
[gomobile 验证矩阵](../mobile/docs/VALIDATION.zh-CN.md)。

C18 完整通过与当时关机记录保留为 [历史说明](test-results/history/c18/VALIDATION.md)，
不用于本轮补丁验收。
