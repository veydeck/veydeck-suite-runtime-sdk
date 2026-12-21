# Changelog

## [Unreleased]

## [0.2.0] - 2026-12-21

### Changed

- 套件后端统一通过本机 Unix Socket 调用 Agent。运行时描述仍使用 Schema 1，升级前请由新版 Agent 重新生成配置并重建容器。

### Removed

- 移除 HTTPS Runtime 端点和客户端证书配置，套件 Web 入口的 HTTPS 不受影响。

## [0.1.0] - 2026-12-17

- 发布首个正式版本。

## [0.1.0-alpha.1] - 2026-10-13

### Added

- 首次发布 Veydeck Suite Runtime SDK。
- 提供 Rust 与 Python 套件后端 Runtime SDK。
- 提供共享 Runtime v1 wire contract、Schema 与跨语言契约样例。
- 支持 UDS、mTLS HTTPS、实例能力校验、工作负载、抓包和语义操作事件上报。
