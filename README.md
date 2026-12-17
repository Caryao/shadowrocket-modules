# Shadowrocket 去广告模块

小火箭从 URL 安装，开 HTTPS 解密信任证书；广告还在就卸载重装 App。

| 模块 | 作用 | 链接 |
| --- | --- | --- |
| 🎵 汽水音乐 | 去广告 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/qishui.sgmodule` |
| 🎧 酷狗音乐 | 去广告 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/kugou.sgmodule` |
| 🎧 酷狗概念版 | 去广告 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/kugou-concept.sgmodule` |
| ▶️ YouTube / Music | 去广告+画中画+后台 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/youtube.sgmodule` |
| 🚀 APP启动页去广告 | 全 App 开屏广告 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/startingad.sgmodule` |

## 简介

- 前四个是单 App 模块，只管自己那个 App，干净轻量。
- 「APP启动页去广告」是融合版（854 行），专打各 App 启动开屏广告，和单 App 模块不冲突，可一起开。

## 注意事项

- 都需要开 HTTPS 解密（MITM）并信任小火箭证书，否则不生效。
- 融合版 MITM 名单约 530 个域名，含银行/支付类；脚本为远程加载，作者更新即生效，介意隐私的慎开。
- 某个 App 打不开或异常，先关融合版试（配置 → 模块 → 右上角 ··· 勾选禁用）。
- YouTube 流量需走代理模块才生效。

来源：汽水/酷狗 [iKeLee](https://github.com/QingRex/LoonKissSurge)，YouTube [Maasea](https://github.com/Maasea/sgmodule)，启动页 [ddgksf2013 / yfamilys](https://yfamilys.com)，版权归原作者。
