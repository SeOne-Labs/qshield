<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/lockup-dark.png">
  <img src="assets/lockup-light.png" width="260" alt="QShield">
</picture>

# 逐连接检查混合 TLS

[![npm version](https://img.shields.io/npm/v/qshield?color=00EBC4&label=npm)](https://www.npmjs.com/package/qshield)
[![npm total downloads](https://img.shields.io/npm/dt/qshield?label=downloads)](https://www.npmjs.com/package/qshield)
[![npm monthly downloads](https://img.shields.io/npm/dm/qshield?label=monthly)](https://www.npmjs.com/package/qshield)
[![GitHub stars](https://img.shields.io/github/stars/SeOne-Labs/qshield?style=flat)](https://github.com/SeOne-Labs/qshield/stargazers)
[![GitHub release](https://img.shields.io/github/v/release/SeOne-Labs/qshield)](https://github.com/SeOne-Labs/qshield/releases)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/SeOne-Labs/qshield/releases)

[English](README.md) &middot; [Indonesia](README.id.md) &middot; **中文** &middot; [AI Agent (`llms.txt`)](llms.txt) &middot; [Skill (`SKILL.md`)](skills/qshield/SKILL.md) &middot; [示例报告](REPORT.md) &middot; [路线图](ROADMAP.md) &middot; [安全策略](SECURITY.md)

QShield 帮助 Web 团队识别哪些连接已具备后量子混合密钥交换证据，哪些连接仍需要补充观测数据。

**稳定版 (`v1.0.0`)** &middot; 仅监控模式 (*monitor-only*) &middot; Apache-2.0

## 安装

需要 **Node.js 24.18.0+** 或 **26.14.0+**。

```sh
npm install qshield
```

也可以通过 `npx` 直接运行：

```sh
npx qshield doctor
```

## 快速开始

检查运行时能力、静态审计 JavaScript/TypeScript 加密调用，并离线评估合成快照：

```sh
# 检查运行时 WebCrypto 对 ML-KEM-768 的支持情况
npx qshield doctor

# 对加密调用进行静态 AST 审计（不会执行项目代码）
npx qshield audit --format json

# 验证配置并格式化已保存的快照报告
npx qshield validate --input examples/qshield.config.json
npx qshield report --input examples/report.json

# 离线模拟策略决策与规则演练
npx qshield simulate --config examples/qshield.config.json --input examples/request.json
npx qshield rehearse --config examples/qshield.config.json
```

所有命令均支持 `--format text` 或 `--format json`。

## 框架集成（预览与应用）

QShield 支持针对指定 **Next.js 15 / 16**（`app/` 与 `src/app/`）、**Express 4 / 5**（ESM 与 CommonJS）、**Fastify 4 / 5**（ESM）、**Hono 4**（ESM）以及 **Cloudflare Worker**（`wrangler.toml` / `wrangler.jsonc` / `wrangler.json`）项目结构的最小化、可回滚集成。应用前请先预览变更：

```sh
# 仅预览，不修改文件
npx qshield init --target apps/web --dry-run

# 应用集成
npx qshield init --target apps/web --apply

# 卸载包前先移除生成的集成文件
npx qshield eject --target apps/web --dry-run
npx qshield eject --target apps/web --apply
```

## 示例报告说明

| 连接路径 | 混合 (Hybrid) | 经典 (Classical) | 未知 (Unknown) |
|---|---:|---:|---:|
| 浏览器到 CDN | 970 | 20 | 10 |
| CDN 到源站 | 0 | 0 | 1,000 |

在这个合成示例中，浏览器到 CDN 之间有 30 条观测未满足仅边缘混合要求；而覆盖两段连接的策略没有已验证的匹配项。下一步应检查源站 TLS 终结器能够上报哪些握手元数据。

[查看详细数值说明](REPORT.md) 或 [查看示例 JSON](examples/report.json)。

## 功能与边界

- 检查 ML-KEM-768 运行时支持（`doctor`）并盘点 JavaScript/TypeScript 中的加密调用（`audit`）。
- 支持在指定 Next.js 15/16、Express 4/5、Fastify 4/5、Hono 4 与 Cloudflare Worker 结构中进行监控集成（`init` / `eject`）。
- 离线模拟策略决策（`simulate` / `rehearse`），有效动作始终保持 `observe`。

QShield 不会修改 TLS 配置，也不会阻断流量。仅凭运行时支持能力无法证明实际连接协商了哪种密钥交换组。

## 反馈

欢迎使用合成示例在 [Issues](https://github.com/SeOne-Labs/qshield/issues/new/choose) 中提交改进建议。敏感安全发现请勿公开提交，请遵循 [安全策略](SECURITY.md)。

QShield 名称及视觉标识归本项目所有，请勿暗示官方关联或背书。
