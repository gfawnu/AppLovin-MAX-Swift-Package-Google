# ⚠️ 已废弃 / Deprecated

> **本仓库已废弃，请勿继续使用。**
>
> AppLovin MAX 官方已发布 Google AdMob mediation adapter 的 Swift Package，请改用官方仓库：
>
> **https://github.com/AppLovin/AppLovin-MAX-Swift-Package-Google**

---

This repository is **deprecated** and no longer maintained.

AppLovin has published the official Google AdMob mediation adapter for Swift Package Manager. Please migrate to:

**https://github.com/AppLovin/AppLovin-MAX-Swift-Package-Google**

## 迁移 / Migration

将 `Package.swift` 中的依赖替换为官方地址，并按 adapter 版本选择对应 tag（例如 adapter `13.7.0.0` → tag `13070000.0.0`）：

```swift
dependencies: [
    .package(
        url: "https://github.com/AppLovin/AppLovin-MAX-Swift-Package-Google.git",
        exact: "13070000.0.0"
    )
]
```

Product 名称不变：`AppLovinMediationGoogleAdapter`

## 官方文档

- [AppLovin MAX iOS Integration Guide](https://support.applovin.com/en/max/ios/overview/integration)
- [Preparing mediated networks (SPM repos)](https://support.applovin.com/en/max/ios/preparing-mediated-networks)

## 历史说明

本仓库曾为非官方临时代理包，用于在官方 tag checksum 异常期间提供可用的 Google adapter SPM 依赖。官方仓库已修复并持续维护，请迁移至官方包。
