# Shadowrocket 去广告模块

小火箭从 URL 安装，开 HTTPS 解密信任证书；广告还在就卸载重装 App。

| 模块 | 作用 | 链接 |
| --- | --- | --- |
| 🎵 汽水音乐 | 去广告 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/qishui.sgmodule` |
| 🎧 酷狗音乐 | 去广告 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/kugou.sgmodule` |
| 🎧 酷狗概念版 | 去广告 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/kugou-concept.sgmodule` |
| ▶️ YouTube / Music | 去广告+画中画+后台 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/youtube.sgmodule` |
| 🚀 APP去广告ultra+ | 全 App 广告融合版 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/adultraplus.sgmodule` |

## 简介

- 前四个是单 App 模块，只管自己那个 App，干净轻量。
- 「APP去广告ultra+」是融合版（5301 行）：2675 条广告域名拦截 + 2112 条开屏/弹窗重写 + 435 条脚本，覆盖最全。

## 注意事项

- 都需要开 HTTPS 解密（MITM）并信任小火箭证书，否则不生效。
- ultra+ 的 MITM 名单很大，含银行/支付类域名；脚本为远程加载，作者更新即生效，介意隐私的慎开。
- ultra+ 规则多，耗电和误杀概率高；某个 App 异常，先关它试（配置 → 模块 → 右上角 ··· 勾选禁用）。
- ultra+ 和单 App 模块功能重叠，别全叠开，留需要的就行。
- 汽水音乐装完广告还在的话，把汽水音乐卸载重新下载一次再打开（作者说明，亲测需要）。
- YouTube 流量需走代理模块才生效。

来源：汽水/酷狗 [iKeLee](https://github.com/QingRex/LoonKissSurge)，YouTube [Maasea](https://github.com/Maasea/sgmodule)，ultra+ [yfamilys](https://yfamilys.com)，版权归原作者。
