[中文](Performance) | [English](Performance-en)

# 性能

## 方法学(先读这个,再看数字)

- **微基准**:`PerfReportTest`,单 JVM **5 轮独立 fixture**(每轮真冷,不共享缓存),全样本池化,报告中位数与最小值;严肃结论至少 2 次 JVM 取最小值(`hotMin` 对调度噪声最稳);
- **能力面**:闪电套件 39 场景 × 3 库存模式(每场景单次执行,family 首场景含首次样板编译 + JIT 预热——生产端预编译 mixin 已消除,属测量口径)+ 边界套件 37 例;
- **informational 永绿**:性能测试只断言正确性不变量,耗时打印为 `[perf]` 行,不断言墙钟(CI 机器速度不定);
- **发版自动基准**:每次 Release 时 CI 自动构建并把最新基准写入本页下方区块(GitHub runner 环境,仅供版本间趋势对比)。

## 最新发版基准

<!-- ci-benchmarks:start -->
**v1.0.0** · 2026-09-12 · GitHub Actions runner (ubuntu-latest, JDK 25) — values are for cross-release trend comparison only

Tests: 193 (OK)

| Suite | Result |
|---|---|
| Lightning benchmark | 39/39 SUPPORTED, falsePositive=0, engineError=0, timeout=0, total 164.5 ms |
| Boundary benchmark | 37/37 ok (feasible=36) |

**Micro-benchmarks**

```
[perf] case=fib24x1e9empty rounds=5 coldMedian=2.158ms coldMin=2.032ms hotMedian=0.940ms hotMin=0.682ms (150 hot samples)
[perf] case=conversionRing cold=2.190ms hotMedian=0.464ms hotMin=0.407ms (25 hot samples)
[perf] case=solverFib12Minimum cold=12.309ms hotMedian=11.233ms hotMin=3.161ms (15 hot samples)
[perf] case=fib32x1e9 rounds=5 coldMedian=2.045ms coldMin=1.987ms hotMedian=0.784ms hotMin=0.730ms (100 hot samples)
[perf] case=deadCycleGuard rounds=5 ringMedian=11.40us ringMin=5.51us chain24Median=28.76us chain24Min=22.73us (10000 samples each)
```
<!-- ci-benchmarks:end -->

## 参考数据(2026-09-11,手工测量,Windows 构建机 / JDK 25,master @ 0b06429~0beec0e)

```
测试 190+ 失败 0 | 闪电 39/39 SUPPORTED,合计 118.0~132.5 ms | 边界 37/37,64 ms
对照 1.21 基线(2026-08-09):39 例 38 SUPPORTED + 1 FALSE_POSITIVE(本移植已关闭)
```

微基准(两轮 JVM,斜杠分隔):

| 用例 | coldMedian | hotMedian | hotMin | 说明 |
|---|---|---|---|---|
| fib32 × 10^9 | 1.6 / 1.7 ms | 0.59 / 0.59 ms | 0.46 / 0.33 ms | 需求聚合 O(patterns) + bundle 回放 |
| fib24 × 10^9 空库存 | 1.4 / 1.4 ms | 0.63 / 0.60 ms | 0.48 / 0.40 ms | 可合成中间项绝不报缺 |
| conversionRing | 0.77 / 1.27 ms | 0.39 / 0.31 ms | 0.30 / 0.21 ms | 换算环 + 库存感知 |
| solverFib12Minimum 全管线 | 3.4 / 3.8 ms | 3.6 / 3.3 ms | 3.1 / 2.7 ms | greedy + 2^10 枚举 + 精修 + 确认 |
| 死环守卫单次 | — | 环 9.7 / 8.8 μs;链 23.6 / 22.5 μs | 环 4.8 / 4.6 μs | 单候选场景零成本 |

39 场景中仅剩三个 >5ms:全部为 family 冷启动口径或多样板确认重放(语义必需)。

## 历轮优化(移植完成后的性能收官战)

| 轮次 | 内容 | 效果 |
|---|---|---|
| 基线 | 1.21 → 1.12 移植完成,全部能力对齐 | 功能等价,性能待调 |
| P0–P3 | 求解器快路径(long[] 级联 + 库存预读)、计划记忆化 + 版本门控、resolverCache 跨 pass | solver hot 8.9 → 4.3 ms;重复请求毫秒级 → 微秒级 |
| 确认守卫 + 死环单候选早退 | 模型无改善跳过确认重放;无争用跳过图分析 | **闪电合计 196.1 → 132.5 ms(≈ -32%)**;solver cold 8.0 → 3.4 ms |
| 模糊族两层缓存 | sandbox 族列表按键记忆 + VM 合成族按键记忆 | fuzzy/missing 17.7 → **4.75 ms(-73%)**;闪电合计 → **118 ms** |
| GAP-2(T2.5) | 替换组可制造变体解析 | 正确性修复,无性能回退 |

**结论:引擎常规路径与求解器已接近当前架构下限,引擎侧优化收官。**

## 测量陷阱备忘(自用)

1. `BenchSimulationState` 的模拟插入物跨 execute 残留——多请求测试每个请求用新 sim 实例;
2. 构造测试链检查孤儿分支(曾有 m5/m6 不在链上、leaf 永不消耗而断言 0"通过"的乌龙);
3. 模糊场景耗时对比注意 suite 的 family 冷启动口径(首场景含首次编译 + JIT 预热)。
