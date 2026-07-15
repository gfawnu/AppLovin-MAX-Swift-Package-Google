# AppLovin MAX - Google Mediation Adapter (临时 SPM 代理)

> **Disclaimer / 声明**
>
> Unofficial temporary SPM proxy. **Not affiliated with AppLovin or Google.**
> Binaries are downloaded from official URLs at build time; this repository does not redistribute SDK binaries.
> Repository naming is for dependency identification only. Remove this repo when official SPM is available.
>
> 非官方临时代理包，与 AppLovin、Google 无任何关联。二进制仅在构建时从官方 URL 拉取，本仓库不上传 SDK 文件。官方发布 SPM 后请停用并改用官方包。

> **临时包**：AppLovin 官方 tag `13060000.0.0` 的 checksum 与 artifact 不一致，本包使用 master 上已修正的 checksum。官方修复 tag 后请改用 [AppLovin-MAX-Swift-Package-Google](https://github.com/AppLovin/AppLovin-MAX-Swift-Package-Google)。

## 原因

```text
官方 tag 13060000.0.0  manifest checksum: cab1dc4d...
实际 zip checksum:                  ea93ebaf...  ← 本包使用此值
```

## 安装

```swift
dependencies: [
    .package(url: "https://github.com/gfawnu/AppLovin-MAX-Swift-Package-Google.git", exact: "13060000.0.0"),
]
```

Product: `AppLovinMediationGoogleAdapter`

## 维护

```bash
bash scripts/update_checksums.sh
swift package resolve
```
