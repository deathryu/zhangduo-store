# 掌舵源（Zhangduo Source）

deathryu 自用的 iOS 分发源，托管掌舵（Zhangduo）控制台及其配套 Runner、亮度探针的未签名 IPA。
源码仓库保持私有，本仓只放分发产物（IPA + AltStore 格式清单）。

## 源地址

```
https://raw.githubusercontent.com/deathryu/zhangduo-store/main/apps.json
```

国内网络打不开 raw 时，换 jsDelivr 镜像（内容同一份，CDN 加速）：

```
https://cdn.jsdelivr.net/gh/deathryu/zhangduo-store@main/apps.json
```

- **BariStore**：Options / Sources 里导入源，粘贴上面的地址
- **LiveContainer**：Settings ￫ Sources ￫ + ，粘贴上面的地址
- **AltStore / SideStore**：Browse ￫ Sources ￫ + ，粘贴上面的地址

## 当前内容

| App | Bundle ID | 版本 |
| --- | --- | --- |
| 掌舵 | com.deathryu.zhangduo | 1.0.22 (23) |
| 掌舵 Runner | com.deathryu.zhangduo.uitests.xctrunner | 1.0.22 (23) |
| BrightnessProbe | com.deathryu.zhangduo.probe | 1.0.22 (23) |

IPA 需用自己的 Apple ID 签名安装，免费账号每 7 天续期一次。

## 手动下载

`ipa/` 目录按 `<app>_v<版本>_build<构建号>.ipa` 命名，清单里每组 versions 都带 `size` 与 `sha256`，可自行校验。
