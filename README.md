<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/lockup-dark.png">
  <img src="assets/lockup-light.png" width="260" alt="QShield">
</picture>

# Review hybrid TLS one connection at a time

[![npm version](https://img.shields.io/npm/v/qshield?color=00EBC4&label=npm)](https://www.npmjs.com/package/qshield)
[![npm total downloads](https://img.shields.io/npm/dt/qshield?label=downloads)](https://www.npmjs.com/package/qshield)
[![npm monthly downloads](https://img.shields.io/npm/dm/qshield?label=monthly)](https://www.npmjs.com/package/qshield)
[![GitHub stars](https://img.shields.io/github/stars/SeOne-Labs/qshield?style=flat)](https://github.com/SeOne-Labs/qshield/stargazers)
[![GitHub release](https://img.shields.io/github/v/release/SeOne-Labs/qshield)](https://github.com/SeOne-Labs/qshield/releases)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/SeOne-Labs/qshield/releases)

**English** &middot; [Indonesia](README.id.md) &middot; [中文](README.zh-CN.md) &middot; [AI Agent (`llms.txt`)](llms.txt) &middot; [Skill (`SKILL.md`)](skills/qshield/SKILL.md) &middot; [Example report](REPORT.md) &middot; [Roadmap](ROADMAP.md) &middot; [Security](SECURITY.md)

QShield helps web teams find where they have evidence of hybrid post-quantum key exchange and where they still need measurements.

**Stable (`v1.0.0`)** &middot; Monitor-only &middot; Apache-2.0

## Installation

Requires **Node.js 24.18.0+** or **26.14.0+**.

```sh
npm install qshield
```

Or run directly with `npx`:

```sh
npx qshield doctor
```

## Quick start

Check runtime capability, inspect JavaScript/TypeScript cryptographic usage, and evaluate synthetic snapshots offline:

```sh
# Check runtime WebCrypto support for ML-KEM-768
npx qshield doctor

# Static AST audit of cryptographic calls (does not execute project code)
npx qshield audit --format json

# Validate configuration and format a saved snapshot
npx qshield validate --input examples/qshield.config.json
npx qshield report --input examples/report.json

# Simulate policy decisions and rehearse rules offline
npx qshield simulate --config examples/qshield.config.json --input examples/request.json
npx qshield rehearse --config examples/qshield.config.json
```

All commands accept `--format text` or `--format json`.

## Framework integration (Preview & Apply)

QShield supports minimal, reversible integration for selected **Next.js 15 / 16** (`app/` and `src/app/`), **Express 4 / 5** (ESM and CommonJS), **Fastify 4 / 5** (ESM), **Hono 4** (ESM), and **Cloudflare Worker** (`wrangler.toml` / `wrangler.jsonc` / `wrangler.json`) projects. Preview changes before applying:

```sh
# Preview without modifying files
npx qshield init --target apps/web --dry-run

# Apply integration
npx qshield init --target apps/web --apply

# Remove generated integration files before uninstalling
npx qshield eject --target apps/web --dry-run
npx qshield eject --target apps/web --apply
```

## A request through a CDN

| Connection | Hybrid | Classical | Unknown |
|---|---:|---:|---:|
| Browser to CDN | 970 | 20 | 10 |
| CDN to origin | 0 | 0 | 1,000 |

In this synthetic sample, 30 observations fail an edge-only hybrid requirement. A requirement covering both connections has no verified matches. The next step is to check what the origin TLS terminator can report.

[Walk through the numbers](REPORT.md) or [inspect the sample JSON](examples/report.json).

## What QShield does

- Checks runtime support for ML-KEM-768 (`doctor`) and inventories selected cryptographic calls in JavaScript and TypeScript (`audit`).
- Supports monitoring in selected Next.js 15/16, Express 4/5, Fastify 4/5, Hono 4, and Cloudflare Worker layouts (`init` / `eject`).
- Simulates policy decisions offline (`simulate` / `rehearse`). The effective action remains `observe`.

QShield does not change TLS settings or block traffic. Runtime capability alone cannot establish which group a connection negotiated.

## Feedback

[Suggest an improvement](https://github.com/SeOne-Labs/qshield/issues/new/choose) using synthetic examples. Keep sensitive findings out of public issues and follow the [security policy](SECURITY.md).

The QShield name and artwork identify this project. Please avoid implying official affiliation or endorsement.
