---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 2cfb786f1fc2125dfd730bb76ce0c7d1_b1236668043c11f2b7a2525400f8a581
    ReservedCode1: +KNl7UlEug8hHnue1CW9L3Kau3jAoazEcb9entYWmBQsPT//HIO2KwOAQXVoeq1D+Jn7HUrDDMV6GpgC0ODFaeSbniBp/VMT2KpTQT7g+ebJsGo68BzN6xB/jaJnpW+wmhl48ZkP22XuYhswY3nKWalRJw6+4b76CkcnXeGyWt7wCxHzYFeRevVRvMg=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 2cfb786f1fc2125dfd730bb76ce0c7d1_b1236668043c11f2b7a2525400f8a581
    ReservedCode2: +KNl7UlEug8hHnue1CW9L3Kau3jAoazEcb9entYWmBQsPT//HIO2KwOAQXVoeq1D+Jn7HUrDDMV6GpgC0ODFaeSbniBp/VMT2KpTQT7g+ebJsGo68BzN6xB/jaJnpW+wmhl48ZkP22XuYhswY3nKWalRJw6+4b76CkcnXeGyWt7wCxHzYFeRevVRvMg=
---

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
| 掌舵 | com.deathryu.zhangduo | 1.0.27 (28) |
| 掌舵 Runner | com.deathryu.zhangduo.uitests.xctrunner | 1.0.27 (28) |
| BrightnessProbe | com.deathryu.zhangduo.probe | 1.0.27 (28) |

IPA 需用自己的 Apple ID 签名安装，免费账号每 7 天续期一次。

## LiveContainer 安装注意

若 LiveContainer 的 Settings 里开了「不签名新 APP」（Don't sign new apps），
直接从本源安装后首次打开会报 `code signature invalid (errno=85)`。两种处理任选一种：

- 装完在 LiveContainer 里长按该 App ￫ Settings ￫ 强制重新签名（Force Re-sign），再打开；
- 或者先关掉「不签名新 APP」，再从源安装或用文件卡导入。

掌舵、Runner、BrightnessProbe 三个包都一样处理。

## 手动下载

`ipa/` 目录按 `<app>_v<版本>_build<构建号>.ipa` 命名，清单里每组 versions 都带 `size` 与 `sha256`，可自行校验。
*（内容由AI生成，仅供参考）*
