# SecureBackupFS - 企业级加密备份文件系统

## 项目简介

SecureBackupFS是一个工业级Linux内核文件系统，提供透明的加密、压缩、增量备份和快照功能。该项目作为堆叠文件系统（Stackable Filesystem）运行，可以挂载在任何现有的Linux文件系统（如ext4、xfs）之上。

### 核心特性

- **透明加密** - 基于AES-256-GCM的目录级透明加密
- **智能压缩** - 基于zstd的自动压缩检测
- **增量备份** - 基于块级差异追踪的增量备份
- **快照系统** - 写时复制(COW)快照，支持秒级回滚
- **版本控制** - 文件级版本历史记录
- **配额管理** - 基于用户/组的存储配额
- **审计日志** - 完整的操作审计追踪

### 技术亮点

- 深度集成** - Hook内存管理全链路
- 插件化架构** - 支持运行时替换优化策略
- 零开销监控** - eBPF/tracepoint性能监控
- 自适应优化** - 根据负载动态调整策略
- 工业级质量** - 完整错误处理、性能损耗<2%

### 应用场景

| 场景 | 说明 | 优势 |
|------|------|------|
| 数据库 | MySQL/PostgreSQL数据保护 | 减少跨NUMA访问，提升查询性能 |
| 大数据 | Spark/Hadoop内存优化 | 优化内存分配模式，降低延迟和碎片 |
| 容器 | Kubernetes/Docker容器 | 改善容器内存隔离和资源限制 |

## 系统要求

### 最低配置

- **内核版本**: Linux 5.4+
- **编译工具**: gcc 8.0+, make 4.0+
- **内核头文件**: `/lib/modules/$(uname -r)/build`
- **依赖模块**: crypto, zstd

### 推荐配置

- **内核版本**: Linux 6.0+
- **CPU**: x86_64 (支持AES-NI)
- **内存**: 16GB+
- **存储**: NVMe SSD

## 目录结构

```
securebackupfs/
├── README.md              # 本文件
├── LICENSE               # GPL v2许可证
├── Makefile               # 编译文件
├── include/              # 头文件
│   ├── sbf.h
│   ├── sbf_constants.h
│   ├── sbf_super.h
│   ├── sbf_inode.h
│   ├── sbf_encrypt.h
│   ├── sbf_compress.h
│   ├── sbf_snapshot.h
│   ├── sbf_diff.h
│   ├── sbf_version.h
│   ├── sbf_quota.h
│   └── sbf_audit.h
├── src/                   # 源代码
│   ├── main.c             # 模块入口
│   ├── super.c            # 超级块操作
│   ├── inode.c            # inode操作
│   ├── file.c             # 文件操作
│   ├── dir.c              # 目录操作
│   ├── symlink.c          # 符号链接操作
│   ├── address.c          # 地址空间操作
│   ├── ioctl.c            # ioctl接口
│   ├── procfs.c           # procfs接口
│   ├── netlink.c          # netlink接口
│   ├── core/               # 核心模块
│   │   ├── engine.c
│   │   ├── config.c
│   │   └── stats.c
│   ├── module/             # 功能模块
│   │   ├── encryption.c
│   │   ├── compression.c
│   │   ├── snapshot.c
│   │   ├── diff_tracker.c
│   │   ├── version.c
│   │   ├── quota.c
│   │   └── audit.c
│   └── Makefile
├── tools/                 # 用户空间工具
│   ├── sbfctl/             # 控制工具
│   │   ├── sbfctl.c
│   │   └── commands/
│   ├── sbfstat/            # 统计工具
│   │   └── sbfstat.c
│   └── sbfsync/            # 同步工具
│       └── sbfsync.c
├── tests/                 # 测试
│   ├── unit/               # 单元测试
│   ├── integration/        # 集成测试
│   └── performance/        # 性能测试
└── docs/                  # 文档
    ├── 01_需求规格说明书.md
    ├── 02_功能需求矩阵.md
    ├── 03_非功能需求.md
    ├── 04_用户故事.md
    ├── 05_架构设计.md
    ├── 06_数据结构设计.md
    ├── 07_接口设计.md
    ├── 08_安全设计.md
    ├── 09_性能设计.md
    ├── 10_模块设计_文件系统核心.md
    ├── 11_模块设计_功能模块集合.md
    ├── 12_模块设计_用户工具.md
    ├── 13_开发环境搭建.md
    ├── 14_开发规范.md
    ├── 15_代码规范.md
    ├── 16_测试策略.md
    ├── 17_实现计划.md
    └── 18_里程碑规划.md
```

## 快速开始

### 1. 编译模块

```bash
cd securebackupfs
make
```

编译成功后会生成 `src/sbf.ko` 内核模块文件。

### 2. 准备测试环境

```bash
# 创建测试数据目录
sudo mkdir -p /data
sudo fallocate -l 10G /data/test.img

# 格式化为ext4
sudo mkfs.ext4 /data/test.img

# 挂载底层文件系统
sudo mount -o loop /data/test.img /data
```

### 3. 挂载SecureBackupFS

```bash
# 创建挂载点
sudo mkdir -p /mnt/sbf

# 挂载加密压缩文件系统
sudo mount -t sbf \
    -o lowerdir=/data,encryption=1,compression=1 \
    -o enc_key=mysecretkey123 \
    none /mnt/sbf
```

### 4. 验证安装

```bash
# 检查模块状态
dmesg | tail

# 检查procfs接口
ls -la /proc/sbf/
cat /proc/sbf/config
cat /proc/sbf/stats
```

### 5. 测试功能

```bash
# 创建测试文件
echo "sensitive data" | sudo tee /mnt/sbf/secret.txt

# 验证加密（底层文件）
sudo hexdump -C /data/secret.txt | head

# 验证透明访问
cat /mnt/sbf/secret.txt

# 创建快照
sbfctl snapshot create -n "test_snap" -d "Test snapshot"

# 查看统计信息
sbfctl stats
```

### 6. 卸载

```bash
# 卸载文件系统
sudo umount /mnt/sbf

# 卸载模块
sudo modprobe -r sbf
```

## 配置选项

| 选项 | 说明 | 默认值 |
|------|------|--------|
| `lowerdir` | 底层文件系统路径 | 无（必需） |
| `encryption` | 启用加密 | 0 |
| `compress_level` | 压缩级别(1-19) | 3 |
| `snapshots_enabled` | 启用快照 | 1 |
| `quota_enabled` | 启用配额 | 0 |
| `audit_enabled` | 启用审计 | 1 |
| `max_cache_size` | 最大缓存大小 | 100M |
| `debug` | 启用调试 | 0 |

## 接口说明

### procfs接口

| 接口 | 功能 | 权限 |
|------|------|------|
| `/proc/sbf/config` | 配置信息 | 读写 |
| `/proc/sbf/stats` | 统计信息 | 只读 |
| `/proc/sbf/hotspots` | 热点调用栈 | 只读 |
| `/proc/sbf/policies` | 策略信息 | 只读 |
| `/proc/sbf/control` | 控制接口 | 读写 |

### debugfs接口

| 接口 | 功能 |
|------|------|
| `/sys/kernel/debug/sbf/dump` | 状态dump |
| `/sys/kernel/debug/sbf/internal` | 内部数据导出 |

### 用户空间工具

#### sbfctl - 控制工具

```bash
# 快照管理
sbfctl snapshot create [-n NAME] [-d DESC]
sbfctl snapshot delete [-n NAME|-i ID]
sbfctl snapshot rollback [-n NAME|-i ID]
sbfctl snapshot list

# 备份管理
sbfctl backup create [-s SNAP] [-o PATH]
sbfctl backup restore [-i PATH]

# 查询差异
sbfctl diff compare [-s1 SNAP1] [-s2 SNAP2]

# 配额管理
sbfctl quota set --user UID --soft SOFT --hard HARD
sbfctl quota query --user UID
```

#### sbfstat - 统计工具

```bash
# 显示统计信息
sbfctl stats

# 实时监控（每5秒刷新）
sbfstat -i 5

# 显示原始数据
sbfstat -r
```

## 性能指标

| 组件 | 指标 | 目标值 |
|------|------|--------|
| 文件读取 | 吞吐量 | >底层90% |
| 文件写入 | 吞吐量 | >底层85% |
| 加密操作 | 吞吐量 | >1GB/s |
| 解密操作 | 吞吐量 | >1GB/s |
| 压缩操作 | 吞吐量 | >500MB/s |
| 解压操作 | 吞吐量 | >1GB/s |
| 快照创建 | 时间 | <1秒 |
| 快照回滚 | 时间 | <5秒 |
| 增量备份 | 速度 | >全量200% |
| **总体性能损耗** | **<2%** | **必达标** |

## 开发

### 构建项目

```bash
# 编译
make

# 清理
make clean

# 安装
sudo make modules_install
sudo depmod -a
```

### 运行测试

```bash
# 运行所有测试
make test

# 运行单元测试
make test-unit

# 运行集成测试
make test-integration

# 运行性能测试
make test-performance
```

### 代码检查

```bash
# 检查代码风格
make check

# 运行静态分析
make sparse

# 生成覆盖率
make coverage
```

## 文档

- [需求规格说明书](docs/01_需求规格说明书.md)
- [架构设计](docs/05_架构设计.md)
- [数据结构设计](docs/06_数据结构设计.md)
- [接口设计](docs/07_接口设计.md)
- [安全设计](docs/08_安全设计.md)
- [性能设计](docs/09_性能设计.md)
- [开发规范](docs/14_开发规范.md)
- [代码规范](docs/15_代码规范.md)
- [测试策略](docs/16_测试策略.md)
- [实现计划](docs/17_实现计划.md)
- [里程碑规划](docs/18_里程碑规划.md)

## 贡献

欢迎贡献！请遵循以下步骤：

1. Fork本仓库
2. 创建特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建Pull Request

请确保：
- 代码通过`make check`
- 所有测试通过
- 提交信息符合[开发规范](docs/14_开发规范.md)
- 代码符合[代码规范](docs/15_代码规范.md)

## 许可证

本项目采用GPL v2许可证。详见[LICENSE](LICENSE)文件。

## 作者

Jason

## 版本

1.0.0

## 支持

如遇问题，请：
1. 查阅[文档](docs/)目录
2. 搜索[Issue](https://github.com/yourname/securebackupfs/issues)
3. 创建新的Issue

## 致谢

感谢所有为本项目做出贡献的开发者！

## 链接

- [Linux内核源码](https://github.com/torvalds/linux)
- [Linux内核文档](https://www.kernel.org/doc/html/latest/)
- [eCryptFS](https://github.com/linux-ecryptfs)
- [ZSTD压缩库](https://github.com/facebook/zstd)
