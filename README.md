<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/lockup-dark.png">
  <img src="assets/lockup-light.png" width="260" alt="QShield">
</picture>

# Review hybrid TLS one connection at a time

[Indonesia](README.id.md) &middot; [Example report](REPORT.md) &middot; [Roadmap](ROADMAP.md) &middot; [Security](SECURITY.md)

QShield helps web teams find where they have evidence of hybrid key exchange and where they still need measurements.

**Private beta.** This public repository contains guides, synthetic data and a place for feedback. The implementation is private. No package is available for public installation.

## A request through a CDN

| Connection | Hybrid | Classical | Unknown |
|---|---:|---:|---:|
| Browser to CDN | 970 | 20 | 10 |
| CDN to origin | 0 | 0 | 1,000 |

In this synthetic sample, 30 observations fail an edge-only hybrid requirement. A requirement covering both connections has no verified matches. The next step is to check what the origin TLS terminator can report.

[Walk through the numbers](REPORT.md) or [inspect the sample JSON](examples/report.json).

## What the beta does

- Checks runtime support for ML-KEM-768 and inventories selected cryptographic calls in JavaScript and TypeScript.
- Supports monitoring in selected Next.js 16 and Express 5 layouts.
- Simulates policy decisions offline. The effective action remains observe.

QShield does not change TLS settings or block traffic. Runtime capability alone cannot establish which group a connection negotiated.

## Feedback

[Suggest an improvement](https://github.com/QuantShield/qshield/issues/new/choose) using synthetic examples. Keep sensitive findings out of public issues and follow the [security policy](SECURITY.md).

The QShield name and artwork identify this project. Please avoid implying official affiliation or endorsement.
