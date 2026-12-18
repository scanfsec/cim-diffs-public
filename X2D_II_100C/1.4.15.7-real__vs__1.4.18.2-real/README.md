# X2D II 100C: 1.4.15.7-real ➜ 1.4.18.2-real

> 生成时间: 2026-12-18T14:18:23 · CIM 日期: 2026-11-05 ➜ 2026-11-17 · 条目: 4 ➜ 4 · 源: `X2DII_100C_v1_4_15_7.cim` ➜ `X2DII_100C_v1_4_18_2.cim`

## Summary

文件树 +0/-0/~233；CIM 条目 +0/-0/~1；OTA 镜像 ~7 变更 / 0 未变；符号 +5/-2 funcs, +0/-0 objs；新增字符串 3904 条。

## CIM Items

| Name | Status | Old Size | New Size | Δ |
|---|---|---|---|---|
| `exMCU_hb722.cont` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 1.8 MB | 1.8 MB | +0 B |
| `hb722_charger.cont` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 167.1 KB | 167.1 KB | +0 B |
| `hbl-post-upgrade` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 27.8 KB | 27.8 KB | +0 B |
| `hbl-upgrade` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 10.8 KB | 10.8 KB | +0 B |

> ![ADDED](https://img.shields.io/badge/-ADDED-green) 0 · ![REMOVED](https://img.shields.io/badge/-REMOVED-red) 0 · ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) 1 · ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) 3

## OTA Images

| Image | Status | Old Size | New Size | Δ |
|---|---|---|---|---|
| `bootarea.img` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 544.0 KB | 544.0 KB | +0 B |
| `gimbal.img` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 403.9 KB | 403.9 KB | +0 B |
| `normal.img` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 22.1 MB | 22.1 MB | +0 B |
| `scp.img` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 81.7 KB | 81.7 KB | +0 B |
| `system.img` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 712.0 MB | 712.0 MB | +0 B |
| `tos.img` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 457.3 KB | 457.3 KB | +0 B |
| `vendor.img` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 91.8 MB | 91.8 MB | +0 B |

> ![ADDED](https://img.shields.io/badge/-ADDED-green) 0 · ![REMOVED](https://img.shields.io/badge/-REMOVED-red) 0 · ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) 7 · ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) 0

## Filesystem

按顶层目录聚合：

| Top Dir | ADDED | REMOVED | CHANGED | UNCHANGED | SUSPECT |
|---|---|---|---|---|---|
| `lib` | 0 | 0 | 137 | 0 | 0 |
| `lib64` | 0 | 0 | 28 | 351 | 0 |
| `etc` | 0 | 0 | 26 | 506 | 0 |
| `model` | 0 | 0 | 22 | 5 | 0 |
| `bin` | 0 | 0 | 11 | 467 | 0 |
| `firmware` | 0 | 0 | 4 | 13 | 0 |
| `(root)` | 0 | 0 | 3 | 3 | 0 |
| `ta` | 0 | 0 | 2 | 0 | 0 |
| `product` | 0 | 0 | 0 | 1 | 0 |
| `usr` | 0 | 0 | 0 | 15 | 0 |
| `xbin` | 0 | 0 | 0 | 10 | 0 |

明细 1604 行超过 200 行上限, 已挪至 [Appendix](#appendix)。

## ELF Symbols

全固件汇总: **+5 / −2** functions, **+0 / −0** objects（50 个变更 ELF, 另有 125 个未列出）。

### `/lib64/libaaa.so`

+4 / −0 functions · +0 / −0 objects

**New functions (4)**

| Symbol | Addr | Size |
|---|---|---|
| `_hb_kmean_cluster` | 0x294470 | 2840 |
| `__CortexA53843419_3B6004` | 0x77354c | 8 |
| `__CortexA53843419_3B4000` | 0x773554 | 8 |
| `__CortexA53843419_3B7008` | 0x77355c | 8 |

### `/lib64/libduml_async_remux.so`

+1 / −1 functions · +0 / −0 objects

**New functions (1)**

| Symbol | Addr | Size |
|---|---|---|
| `__CortexA53843419_80004` | 0x92e60 | 8 |

**Removed functions (1)**

| Symbol | Addr | Size |
|---|---|---|
| `__CortexA53843419_50008` | 0x92e50 | 8 |

### `/lib64/libcloud_ctrl.so`

+0 / −1 functions · +0 / −0 objects

**Removed functions (1)**

| Symbol | Addr | Size |
|---|---|---|
| `__CortexA53843419_2B008` | 0x3b8f8 | 8 |

### `/bin/camera-gui`

+0 / −0 functions · +0 / −0 objects

### `/bin/camera-upgrade`

+0 / −0 functions · +0 / −0 objects

### `/bin/nn_server`

+0 / −0 functions · +0 / −0 objects

### `/bin/plt_amt`

+0 / −0 functions · +0 / −0 objects

### `/bin/plt_blackbox`

+0 / −0 functions · +0 / −0 objects

### `/bin/plt_sec`

+0 / −0 functions · +0 / −0 objects

### `/bin/plt_sys`

+0 / −0 functions · +0 / −0 objects

### `/bin/test_heifdec`

+0 / −0 functions · +0 / −0 objects

### `/bin/test_hevc2heif`

+0 / −0 functions · +0 / −0 objects

### `/bin/test_mux`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/ads6401.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/as7341.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/ask_dsp_driver.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/atmel_mxt_ts.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/bcmdhd.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/bluetooth.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/cam_data_intf.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/cam_vreg.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/camecg_drv.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/cfg80211.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/cm32181.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/codec_jpeg2k.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/codec_jpegls_e2.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/codec_jpegxr.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/codec_ms_dec.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/codec_ms_enc.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/codec_prores_dec.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/codec_prores_enc.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/designware_i2s.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/drv2625.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/dwmac-dwc-qos-eth.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/e1000e.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/eagle_dsp.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/ecc.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/ecdh_generic.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/ecx337aa.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/focaltech_tp.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/fs_pil_clocksource.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/ftdi_sio.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/gpio_keys.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/gspca_main.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/hbl_dw_hdmi_i2s_audio.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/hci_uart.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/himax_tp.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/icc_chnl.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/inv-mpu-iio-i2c.ko`

+0 / −0 functions · +0 / −0 objects

### `/lib/modules/iptable_nat.ko`

+0 / −0 functions · +0 / −0 objects

## Strings

新增字符串共 **3904** 条（每组截断至 100 条, 已滤除长度<6 / 纯数字 / UUID 样式噪音）。

### `/lib/modules/kheaders.ko`

<details><summary>新增 3868 条字符串, 展示前 100 条</summary>

````text
 !SI/#Nu$
 #ohy:
 $9dSGf
 (rS]%t
 (sn{Q]W
 )B2m{
 ,RN)h
 -Bt8v@
 5bb|G
 7>GGP
 97F^pS
 :\L/kR
 @ai2*
 @n/N9
 A3#vL\x
 APH$_
 AR$E2R?
 B`IoR
 CbwoSr )DUQ
 D!xw,
 Dm49R
 EqXhb=
 F3Bxm
 F<#!Cn
 GasH/
 IC[f,
 In?3m
 Ir'LdG
 Jm9%/
 KA/G 5
 Ki*l#
 OKor&
 QG}Ps
 S=@m9
 SF)h\
 V'j9B
 YX@8Up
 Yf-SU
 _<bEML
 _w1ZA
 d2I1=
 drG=B
 e<dpiw
 eL=_9
 f)@&l
 fa rF
 faffxR
 iS7QJ
 j>Lx1
 kpuqPi
 m:4_f^^B$
 rcT@]
 reLbd
 u0yDs
 w`Jp@
 w{aa1
 yhAF]
 zUykV/
 ~hInbAz
!#cWg2eq
!,5P_.z
!/cnP=#
!0M1.1{3 
!1Pg,m
!7pjBV
!@%:.dO
!F)./$R
!FLr_(v
!J9FUm(
!NHoEj
!NNe<ey
!QsCLA]
!Xz/e"Q
!YM7pLQEN
!Z0y4T
!aZ,MAP
!dE{IgLQ
!gKwi/h
!gx9BA
!hOjH:
!izoO 
!j;j68,X
!rH_~RE
!rL_mp
!s14Ec
")N,XM
"/?nxmo6P~
"0cDA?:b
"3Pb15Mu
"6Nm*qPv@r<
"7xmh;oh
"9LhKYg
"B4QuZ
"P.9pgp"
"WygWr
"aNaX6O
"kkFII3
"m9Ueh
"qBC@)
"vq:h]j
````

</details>

> 其余 3768 条见 `result.json`。

### `/lib64/libduml_frwk.so`

````text
20:14:41
20:14:43
Nov 17 2026
iii iiiiiii+iiiiiiiiiiiiiii6"
````

### `/lib64/libduml_orte.so`

````text
20:16:46
Nov 17 2026
orte 0.3.4, compiled: Nov 17 2026 20:16:46
````

### `/bin/nn_server`

````text
20:18:22
Nov 17 2026
````

### `/bin/plt_amt`

````text
20:16:32
Nov 17 2026
````

### `/bin/plt_blackbox`

````text
20:16:32
Nov 17 2026
````

### `/bin/plt_sys`

````text
20:18:24
Nov 17 2026
````

### `/lib64/libDownloadDataTrans.so`

````text
20:16:36
Nov 17 2026
````

### `/lib64/libblackbox_test.so`

````text
20:16:52
Nov 17 2026
````

### `/lib64/libduml_async_remux.so`

````text
?PQRSTUVWXYZ[\]^_
pqrstuvwxyz{|}~
````

### `/lib64/libgip_duss.so`

````text
 "$&(*,.02) is larger than platform limitation(
N3GIP15DussFrameBufferE
````

### `/lib64/libgip_filter_statistics.so`

````text
FN3GIP9ParameterE
N3GIP6NumberINS_16TofScope3DFilter13interpolationEEE
````

### `/lib64/libproxy_nn_client.so`

````text
20:18:21
Nov 17 2026
````

### `/lib64/libwlm.so`

````text
20:14:39
Nov 17 2026
````

### `/lib64/gstreamer/libgstbase.so`

````text
>]gkgst_aggregator_set_src_caps
````

### `/lib64/libOmxPlayer.so`

````text
BuildAt:2026-11-17 20:33:34,ChangeId: Ic77b8702940491c513c97dff5a2b99d3baf60bc7
````

### `/lib64/libaaa.so`

````text
328ee83
````

### `/lib64/libcloud_ctrl.so`

````text
ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/
````

### `/lib64/libduml_util.so`

````text
[St12length_error
````

### `/lib64/librcam.so`

````text
P{"fst_configuration-v1.0": {"frame_sync": [{"sync_init_state": ["sync_idle_state","sync_available_state"]},{"sync_running_state": ["sync_frame_id_state","sync_frame_phase_state"]}]}}
````

### `/lib64/libsecure.so`

````text
ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/
````

### `/bin/camera-gui`

````text
````

### `/bin/camera-upgrade`

````text
````

### `/bin/plt_sec`

````text
````

### `/bin/test_heifdec`

````text
````

### `/bin/test_hevc2heif`

````text
````

### `/bin/test_mux`

````text
````

### `/lib/modules/ads6401.ko`

````text
````

### `/lib/modules/as7341.ko`

````text
````

### `/lib/modules/ask_dsp_driver.ko`

````text
````

### `/lib/modules/atmel_mxt_ts.ko`

````text
````

### `/lib/modules/bcmdhd.ko`

````text
````

### `/lib/modules/bluetooth.ko`

````text
````

### `/lib/modules/cam_data_intf.ko`

````text
````

### `/lib/modules/cam_vreg.ko`

````text
````

### `/lib/modules/camecg_drv.ko`

````text
````

### `/lib/modules/cfg80211.ko`

````text
````

### `/lib/modules/cm32181.ko`

````text
````

### `/lib/modules/codec_jpeg2k.ko`

````text
````

### `/lib/modules/codec_jpegls_e2.ko`

````text
````

### `/lib/modules/codec_jpegxr.ko`

````text
````

### `/lib/modules/codec_ms_dec.ko`

````text
````

### `/lib/modules/codec_ms_enc.ko`

````text
````

### `/lib/modules/codec_prores_dec.ko`

````text
````

### `/lib/modules/codec_prores_enc.ko`

````text
````

### `/lib/modules/designware_i2s.ko`

````text
````

### `/lib/modules/drv2625.ko`

````text
````

### `/lib/modules/dwmac-dwc-qos-eth.ko`

````text
````

### `/lib/modules/e1000e.ko`

````text
````

### `/lib/modules/eagle_dsp.ko`

````text
````

## Scripts & Config

共 4 个脚本/配置变更, 2000 行 unified diff（context=3, 预算上限 2000 行）。

### `/build.prop`

13 行

````diff
--- a//build.prop
+++ b//build.prop
@@ -1,7 +1,7 @@
 
-ro.vendor.build.date=Thu Nov 5 12:00:18 CST 2026
-ro.vendor.build.date.utc=1793851218
-ro.vendor.build.fingerprint=eagle2/eagle2_hb722/eagle2_hb722:9/PD1A.180720.031/351:userdebug/test-keys
+ro.vendor.build.date=Tue Nov 17 20:00:19 CST 2026
+ro.vendor.build.date.utc=1794916819
+ro.vendor.build.fingerprint=eagle2/eagle2_hb722/eagle2_hb722:9/PD1A.180720.031/355:userdebug/test-keys
 ro.vendor.build.security_patch=
 ro.vendor.product.cpu.abilist=arm64-v8a
 ro.vendor.product.cpu.abilist32=
````

### `/default.prop`

11 行

````diff
--- a//default.prop
+++ b//default.prop
@@ -4,7 +4,7 @@
 ro.vndk.version=28
 ro.vndk.lite=true
 persist.coredump.enabled=1
-ro.plt.build.version=10.00.12.01
+ro.plt.build.version=10.00.12.04
 persist.plt.storage.exportable=0
 persist.hbl.touchtest=0
 persist.hbl.first_time_guide_completed=0
````

### `/etc/aaa/ae/ae_ads6401.json`

776 行

````diff
--- a//etc/aaa/ae/ae_ads6401.json
+++ b//etc/aaa/ae/ae_ads6401.json
@@ -14,9 +14,6 @@
         }
     },
     "controller": {
-        "scene": {
-            "temp": 0
-        },
         "stat": {
             "stats_capability": {
                 "sensor_stats": "AAA_FALSE",
@@ -247,6 +244,9 @@
             "af_stats_enable": "AAA_FALSE",
             "dummy_stats_enable": "AAA_FALSE"
         },
+        "scene": {
+            "temp": 0
+        },
         "core": {
             "liveview_mode_vec": [
                 "AE_LIVEVIEW_MODE_STILL"
@@ -256,6 +256,375 @@
             ],
             "init_feature_mode": "AE_FEATURE_STILL",
             "expo_switch_type": "AE_EXPO_SWITCH_P_A_S_M",
+            "still": {
+                "liveview_mode": "AE_LIVEVIEW_MODE_STILL",
+                "color_mode_vec": [
+                    "AAA_COLOR_MODE_DEFAULT"
+                ],
+                "algo_type_vec": [
+                    "ALGO_NORMAL"
+                ],
+                "algo_vec": [
+                    {
+                        "color_mode": "AAA_COLOR_MODE_DEFAULT",
+                        "iso100_gain": 2.0,
+                        "simulation_gamma_enable": "AAA_FALSE",
+                        "simulation_dummy_enable": "AAA_FALSE",
+                        "simulation_lv_normal_enable": "AAA_FALSE",
+                        "real_ev_bias_enable": "AAA_FALSE",
+                        "ev_bias_clamp_enable": "AAA_FALSE",
+                        "changeble_lens": "AAA_FALSE",
+                        "live_min_av_enable": "AAA_FALSE",
+                        "use_still_manual_shu_cmd": "AAA_FALSE",
+                        "shu_config_no_limit_flag": "AAA_FALSE",
+                        "range_info": [
+                            {
+                                "range_type": "AE_RANGE_TYPE_AUTO",
+                                "video_type": "AE_VIDEO_TYPE_NORMAL",
+                                "still_type": "AE_STILL_TYPE_NORMAL",
+                                "fps_range":[0, 241],
+                                "expo_range": [
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
+                                        "fnum_range": {
+                                            "min": 4.0,
+                                            "max": 22.0
+                                        },
+                                        "shu_range": {
+                                            "min": 0.0001,
+                                            "max": 4080
+                                        },
+                                        "gain_range": {
+                                            "min": 1.0,
+                                            "max": 512
+                                        },
+                                        "nd_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
+                                        "fnum_range": {
+                                            "min": 4.0,
+                                            "max": 22.0
+                                        },
+                                        "shu_range": {
+                                            "min": 0.0001,
+                                            "max": 4080
+                                        },
+                                        "gain_range": {
+                                            "min": 1.0,
+                                            "max": 512
+                                        },
+                                        "nd_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
+                                        "fnum_range": {
+                                            "min": 4.0,
+                                            "max": 22.0
+                                        },
+                                        "shu_range": {
+                                            "min": 0.0001,
+                                            "max": 4080
+                                        },
+                                        "gain_range": {
+                                            "min": 1.0,
+                                            "max": 512
+                                        },
+                                        "nd_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        }
+                                    }
+                                    ],
+                                "gain_compo_range": [
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
+                                        "sensor_again_range": {
+                                            "min": 1.0,
+                                            "max": 239.378
+                                        },
+                                        "sensor_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        },
+                                        "isp_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 8.0
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
+                                        "sensor_again_range": {
+                                            "min": 1.0,
+                                            "max": 239.378
+                                        },
+                                        "sensor_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        },
+                                        "isp_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 8.0
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
+                                        "sensor_again_range": {
+                                            "min": 1.0,
+                                            "max": 239.378
+                                        },
+                                        "sensor_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        },
+                                        "isp_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 8.0
+                                        }
+                                    }
+                                ]
+                            },
+                            {
+                                "range_type": "AE_RANGE_TYPE_MANUAL",
+                                "video_type": "AE_VIDEO_TYPE_NORMAL",
+                                "still_type": "AE_STILL_TYPE_NORMAL",
+                                "fps_range":[0, 241],
+                                "expo_range": [
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
+                                        "fnum_range": {
+                                            "min": 4.0,
+                                            "max": 22.0
+                                        },
+                                        "shu_range": {
+                                            "min": 0.0001,
+                                            "max": 4080
+                                        },
+                                        "gain_range": {
+                                            "min": 1.0,
+                                            "max": 512
+                                        },
+                                        "nd_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
+                                        "fnum_range": {
+                                            "min": 4.0,
+                                            "max": 22.0
+                                        },
+                                        "shu_range": {
+                                            "min": 0.0001,
+                                            "max": 4080
+                                        },
+                                        "gain_range": {
+                                            "min": 1.0,
+                                            "max": 512
+                                        },
+                                        "nd_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
+                                        "fnum_range": {
+                                            "min": 4.0,
+                                            "max": 22.0
+                                        },
+                                        "shu_range": {
+                                            "min": 0.0001,
+                                            "max": 4080
+                                        },
+                                        "gain_range": {
+                                            "min": 1.0,
+                                            "max": 512
+                                        },
+                                        "nd_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        }
+                                    }
+                                    ],
+                                "gain_compo_range": [
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
+                                        "sensor_again_range": {
+                                            "min": 1.0,
+                                            "max": 239.378
+                                        },
+                                        "sensor_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        },
+                                        "isp_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 8.0
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
+                                        "sensor_again_range": {
+                                            "min": 1.0,
+                                            "max": 239.378
+                                        },
+                                        "sensor_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        },
+                                        "isp_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 8.0
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
+                                        "sensor_again_range": {
+                                            "min": 1.0,
+                                            "max": 239.378
+                                        },
+                                        "sensor_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        },
+                                        "isp_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 8.0
+                                        }
+                                    }
+                                ]
+                            }
+                        ],
+                        "expo_comp_info" :{
+                            "fnum_comp_type": "AE_EXPO_COMP_NONE",
+                            "shu_comp_type": "AE_EXPO_COMP_NONE",
+                            "sensor_again_comp_type": "AE_EXPO_COMP_NONE"
+                        },
+                        "normal": {
+                            "type": "ALGO_NORMAL",
+                            "expo_alloc_info": {
+                                "expo_kp_vec": [
+                                    { "fnum": 4.0, "shu": 4080.00, "gain": 512, "nd": 1.0 },
+                                    { "fnum": 4.0, "shu": 0.100000, "gain": 512, "nd": 1.0 },
+                                    { "fnum": 4.0, "shu": 0.100000, "gain": 64.0, "nd": 1.0 },
+                                    { "fnum": 4.0, "shu": 0.033333, "gain": 64.0, "nd": 1.0 },
+                                    { "fnum": 4.0, "shu": 0.033333, "gain": 1.0, "nd": 1.0 },
+                                    { "fnum": 4.0, "shu": 0.0001, "gain": 1.0, "nd": 1.0 },
+                                    { "fnum": 22.0, "shu": 0.0001, "gain": 1.0, "nd": 1.0 }
+                                ],
+                                "diagram_adjust_prio": [
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
+                                        "prio": []
+                                    }
+                                ],
+                                "anti_flk_info": {
+                                    "flk_50_param": {
+                                        "flk_tv_vec": [
+                                            6.6439, 5.6439, 5.0589, 4.6439, 4.3219, 4.0589, 3.8365, 3.6439, 3.4739, 3.3219,
+                                            3.1844, 3.0589, 2.9434, 2.8365, 2.7370, 2.6439, 2.5564, 2.4739, 2.3959, 2.3219,
+                                            2.2515, 2.1844, 2.1203, 2.0589, 2.0000
+                                        ],
+                                        "sv_range_vec": [
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 }
+                                        ]
+                                    },
+                                    "flk_60_param": {
+                                        "flk_tv_vec": [
+                                            6.9069, 5.9069, 5.3219, 4.9069, 4.5850, 4.3219, 4.0995, 3.9069, 3.7370, 3.5850,
+                                            3.4475, 3.3219, 3.2065, 3.0995, 3.0000, 2.9069, 2.8194, 2.7370, 2.6590, 2.5850,
+                                            2.5146, 2.4475, 2.3833, 2.3219, 2.2630, 2.2065, 2.1520, 2.0995, 2.0489, 2.0000
+                                        ],
+                                        "sv_range_vec": [
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 }
+                                        ]
+                                    }
+                                },
+                                "motion_blur_info": {
+                                    "ctrl_type": "AE_MOTION_BLUR_CTRL_REDUCE",
+                                    "blur_tv": {
+                                        "axis0_type": "MODULATION_AXIS_TYPE_MOTION",
+                                        "axis1_type": "MODULATION_AXIS_TYPE_EIS",
+                                        "axis0": [ 1, 3, 6 ],
+                                        "axis1": [ 1, 1, 1 ],
+                                        "value": [ 4.91, 4.91, 4.91,
+                                                   4.91, 4.91, 4.91,
+                                                   4.91, 4.91, 4.91]
+                                    },
+                                    "tv_comp_types": [
+                                    ],
+                                    "max_sv": {
+                                        "value": [ 10.0 ]
+                                    },
+                                    "sv_comp_types": [
+                                    ]
+                                }
+                            }
+                        }
+                    }
+                ]
+            },
             "liveview": [
                 {
                     "mode": "AE_LIVEVIEW_MODE_STILL",
@@ -787,376 +1156,7 @@
                         }
                     ]
                 }
-            ],
-            "still": {
-                "liveview_mode": "AE_LIVEVIEW_MODE_STILL",
-                "color_mode_vec": [
-                    "AAA_COLOR_MODE_DEFAULT"
-                ],
-                "algo_type_vec": [
-                    "ALGO_NORMAL"
-                ],
-                "algo_vec": [
-                    {
-                        "color_mode": "AAA_COLOR_MODE_DEFAULT",
-                        "iso100_gain": 2.0,
-                        "simulation_gamma_enable": "AAA_FALSE",
-                        "simulation_dummy_enable": "AAA_FALSE",
-                        "simulation_lv_normal_enable": "AAA_FALSE",
-                        "real_ev_bias_enable": "AAA_FALSE",
-                        "ev_bias_clamp_enable": "AAA_FALSE",
-                        "changeble_lens": "AAA_FALSE",
-                        "live_min_av_enable": "AAA_FALSE",
-                        "use_still_manual_shu_cmd": "AAA_FALSE",
-                        "shu_config_no_limit_flag": "AAA_FALSE",
-                        "range_info": [
-                            {
-                                "range_type": "AE_RANGE_TYPE_AUTO",
-                                "video_type": "AE_VIDEO_TYPE_NORMAL",
-                                "still_type": "AE_STILL_TYPE_NORMAL",
-                                "fps_range":[0, 241],
-                                "expo_range": [
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
-                                        "fnum_range": {
-                                            "min": 4.0,
-                                            "max": 22.0
-                                        },
-                                        "shu_range": {
-                                            "min": 0.0001,
-                                            "max": 4080
-                                        },
-                                        "gain_range": {
-                                            "min": 1.0,
-                                            "max": 512
-                                        },
-                                        "nd_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        }
-                                    },
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
-                                        "fnum_range": {
-                                            "min": 4.0,
-                                            "max": 22.0
-                                        },
-                                        "shu_range": {
-                                            "min": 0.0001,
-                                            "max": 4080
-                                        },
-                                        "gain_range": {
-                                            "min": 1.0,
-                                            "max": 512
-                                        },
-                                        "nd_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        }
-                                    },
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
-                                        "fnum_range": {
-                                            "min": 4.0,
-                                            "max": 22.0
-                                        },
-                                        "shu_range": {
-                                            "min": 0.0001,
-                                            "max": 4080
-                                        },
-                                        "gain_range": {
-                                            "min": 1.0,
-                                            "max": 512
-                                        },
-                                        "nd_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        }
-                                    }
-                                    ],
-                                "gain_compo_range": [
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
-                                        "sensor_again_range": {
-                                            "min": 1.0,
-                                            "max": 239.378
-                                        },
-                                        "sensor_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        },
-                                        "isp_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 8.0
-                                        }
-                                    },
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
-                                        "sensor_again_range": {
-                                            "min": 1.0,
-                                            "max": 239.378
-                                        },
-                                        "sensor_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        },
-                                        "isp_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 8.0
-                                        }
-                                    },
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
-                                        "sensor_again_range": {
-                                            "min": 1.0,
-                                            "max": 239.378
-                                        },
-                                        "sensor_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        },
-                                        "isp_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 8.0
-                                        }
-                                    }
-                                ]
-                            },
-                            {
-                                "range_type": "AE_RANGE_TYPE_MANUAL",
-                                "video_type": "AE_VIDEO_TYPE_NORMAL",
-                                "still_type": "AE_STILL_TYPE_NORMAL",
-                                "fps_range":[0, 241],
-                                "expo_range": [
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
-                                        "fnum_range": {
-                                            "min": 4.0,
-                                            "max": 22.0
-                                        },
-                                        "shu_range": {
-                                            "min": 0.0001,
-                                            "max": 4080
-                                        },
-                                        "gain_range": {
-                                            "min": 1.0,
-                                            "max": 512
-                                        },
-                                        "nd_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        }
-                                    },
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
-                                        "fnum_range": {
-                                            "min": 4.0,
-                                            "max": 22.0
-                                        },
-                                        "shu_range": {
-                                            "min": 0.0001,
-                                            "max": 4080
-                                        },
-                                        "gain_range": {
-                                            "min": 1.0,
-                                            "max": 512
-                                        },
-                                        "nd_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        }
-                                    },
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
-                                        "fnum_range": {
-                                            "min": 4.0,
-                                            "max": 22.0
-                                        },
-                                        "shu_range": {
-                                            "min": 0.0001,
-                                            "max": 4080
-                                        },
-                                        "gain_range": {
-                                            "min": 1.0,
-                                            "max": 512
-                                        },
-                                        "nd_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        }
-                                    }
-                                    ],
-                                "gain_compo_range": [
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
-                                        "sensor_again_range": {
-                                            "min": 1.0,
-                                            "max": 239.378
-                                        },
-                                        "sensor_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        },
-                                        "isp_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 8.0
-                                        }
-                                    },
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
-                                        "sensor_again_range": {
-                                            "min": 1.0,
-                                            "max": 239.378
-                                        },
-                                        "sensor_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        },
-                                        "isp_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 8.0
-                                        }
-                                    },
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
-                                        "sensor_again_range": {
-                                            "min": 1.0,
-                                            "max": 239.378
-                                        },
-                                        "sensor_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        },
-                                        "isp_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 8.0
-                                        }
-                                    }
-                                ]
-                            }
-                        ],
-                        "expo_comp_info" :{
-                            "fnum_comp_type": "AE_EXPO_COMP_NONE",
-                            "shu_comp_type": "AE_EXPO_COMP_NONE",
-                            "sensor_again_comp_type": "AE_EXPO_COMP_NONE"
-                        },
-                        "normal": {
-                            "type": "ALGO_NORMAL",
-                            "expo_alloc_info": {
-                                "expo_kp_vec": [
-                                    { "fnum": 4.0, "shu": 4080.00, "gain": 512, "nd": 1.0 },
-                                    { "fnum": 4.0, "shu": 0.100000, "gain": 512, "nd": 1.0 },
-                                    { "fnum": 4.0, "shu": 0.100000, "gain": 64.0, "nd": 1.0 },
-                                    { "fnum": 4.0, "shu": 0.033333, "gain": 64.0, "nd": 1.0 },
-                                    { "fnum": 4.0, "shu": 0.033333, "gain": 1.0, "nd": 1.0 },
-                                    { "fnum": 4.0, "shu": 0.0001, "gain": 1.0, "nd": 1.0 },
-                                    { "fnum": 22.0, "shu": 0.0001, "gain": 1.0, "nd": 1.0 }
-                                ],
-                                "diagram_adjust_prio": [
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
-                                        "prio": []
-                                    }
-                                ],
-                                "anti_flk_info": {
-                                    "flk_50_param": {
-                                        "flk_tv_vec": [
-                                            6.6439, 5.6439, 5.0589, 4.6439, 4.3219, 4.0589, 3.8365, 3.6439, 3.4739, 3.3219,
-                                            3.1844, 3.0589, 2.9434, 2.8365, 2.7370, 2.6439, 2.5564, 2.4739, 2.3959, 2.3219,
-                                            2.2515, 2.1844, 2.1203, 2.0589, 2.0000
-                                        ],
-                                        "sv_range_vec": [
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 }
-                                        ]
-                                    },
-                                    "flk_60_param": {
-                                        "flk_tv_vec": [
-                                            6.9069, 5.9069, 5.3219, 4.9069, 4.5850, 4.3219, 4.0995, 3.9069, 3.7370, 3.5850,
-                                            3.4475, 3.3219, 3.2065, 3.0995, 3.0000, 2.9069, 2.8194, 2.7370, 2.6590, 2.5850,
-                                            2.5146, 2.4475, 2.3833, 2.3219, 2.2630, 2.2065, 2.1520, 2.0995, 2.0489, 2.0000
-                                        ],
-                                        "sv_range_vec": [
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 },
-                                            { "min": 0.0, "max": 6.0 }
-                                        ]
-                                    }
-                                },
-                                "motion_blur_info": {
-                                    "ctrl_type": "AE_MOTION_BLUR_CTRL_REDUCE",
-                                    "blur_tv": {
-                                        "axis0_type": "MODULATION_AXIS_TYPE_MOTION",
-                                        "axis1_type": "MODULATION_AXIS_TYPE_EIS",
-                                        "axis0": [ 1, 3, 6 ],
-                                        "axis1": [ 1, 1, 1 ],
-                                        "value": [ 4.91, 4.91, 4.91,
-                                                   4.91, 4.91, 4.91,
-                                                   4.91, 4.91, 4.91]
-                                    },
-                                    "tv_comp_types": [
-                                    ],
-                                    "max_sv": {
-                                        "value": [ 10.0 ]
-                                    },
-                                    "sv_comp_types": [
-                                    ]
-                                }
-                            }
-                        }
-                    }
-                ]
-            }
+            ]
         }
     }
 }
````

### `/etc/aaa/ae/ae_imx861.json`

1465 行（截断）

````diff
--- a//etc/aaa/ae/ae_imx861.json
+++ b//etc/aaa/ae/ae_imx861.json
@@ -14,9 +14,6 @@
         }
     },
     "controller": {
-        "scene": {
-            "temp": 0
-        },
         "stat": {
             "stats_capability": {
                 "sensor_stats": "AAA_FALSE",
@@ -276,6 +273,9 @@
                 "max_mean_range": 61480
             }
         },
+        "scene": {
+            "temp": 0
+        },
         "core": {
             "liveview_mode_vec": [
                 "AE_LIVEVIEW_MODE_STILL"
@@ -285,6 +285,440 @@
             ],
             "init_feature_mode": "AE_FEATURE_STILL",
             "expo_switch_type": "AE_EXPO_SWITCH_P_A_S_M",
+            "still": {
+                "liveview_mode": "AE_LIVEVIEW_MODE_STILL",
+                "color_mode_vec": [
+                    "AAA_COLOR_MODE_DEFAULT"
+                ],
+                "algo_type_vec": [
+                    "ALGO_NORMAL"
+                ],
+                "algo_vec": [
+                    {
+                        "color_mode": "AAA_COLOR_MODE_DEFAULT",
+                        "iso100_gain": 2.0,
+                        "simulation_gamma_enable": "AAA_TRUE",
+                        "simulation_dummy_enable": "AAA_TRUE",
+                        "simulation_lv_normal_enable": "AAA_TRUE",
+                        "real_ev_bias_enable": "AAA_TRUE",
+                        "ev_bias_clamp_enable": "AAA_FALSE",
+                        "changeble_lens": "AAA_TRUE",
+                        "live_min_av_enable": "AAA_TRUE",
+                        "use_still_manual_shu_cmd": "AAA_TRUE",
+                        "shu_config_no_limit_flag": "AAA_TRUE",
+                        "use_adjust_aperture": "AAA_TRUE",
+                        "range_info": [
+                            {
+                                "range_type": "AE_RANGE_TYPE_AUTO",
+                                "video_type": "AE_VIDEO_TYPE_NORMAL",
+                                "still_type": "AE_STILL_TYPE_NORMAL",
+                                "fps_range":[0, 501],
+                                "expo_range": [
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
+                                        "fnum_range": {
+                                            "min": 4.0,
+                                            "max": 4.0
+                                        },
+                                        "shu_range": {
+                                            "min": 0.0001,
+                                            "max": 5000
+                                        },
+                                        "gain_range": {
+                                            "min": 1.0,
+                                            "max": 512
+                                        },
+                                        "nd_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
+                                        "fnum_range": {
+                                            "min": 4.0,
+                                            "max": 4.0
+                                        },
+                                        "shu_range": {
+                                            "min": 0.0001,
+                                            "max": 5000
+                                        },
+                                        "gain_range": {
+                                            "min": 1.0,
+                                            "max": 512
+                                        },
+                                        "nd_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
+                                        "fnum_range": {
+                                            "min": 4.0,
+                                            "max": 4.0
+                                        },
+                                        "shu_range": {
+                                            "min": 0.0001,
+                                            "max": 5000
+                                        },
+                                        "gain_range": {
+                                            "min": 1.0,
+                                            "max": 512
+                                        },
+                                        "nd_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        }
+                                    }
+                                    ],
+                                "gain_compo_range": [
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
+                                        "sensor_again_range": {
+                                            "min": 1.0,
+                                            "max": 239.3994
+                                        },
+                                        "sensor_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        },
+                                        "isp_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 24
+                                        },
+                                        "fixed_again_info": {
+                                            "fixed_again_enable": "AAA_TRUE",
+                                            "fixed_again_list": [1, 2, 4, 8, 16, 32, 64, 128, 256],
+                                            "fixed_again_comp_type" : "AE_FIXED_AGAIN_COMP_BY_ISP_DGAIN"
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
+                                        "sensor_again_range": {
+                                            "min": 1.0,
+                                            "max": 239.3994
+                                        },
+                                        "sensor_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        },
+                                        "isp_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 24
+                                        },
+                                        "fixed_again_info": {
+                                            "fixed_again_enable": "AAA_TRUE",
+                                            "fixed_again_list": [1, 2, 4, 8, 16, 32, 64, 128, 256],
+                                            "fixed_again_comp_type" : "AE_FIXED_AGAIN_COMP_BY_ISP_DGAIN"
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
+                                        "sensor_again_range": {
+                                            "min": 1.0,
+                                            "max": 239.3994
+                                        },
+                                        "sensor_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        },
+                                        "isp_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 24
+                                        },
+                                        "fixed_again_info": {
+                                            "fixed_again_enable": "AAA_TRUE",
+                                            "fixed_again_list": [1, 2, 4, 8, 16, 32, 64, 128, 256],
+                                            "fixed_again_comp_type" : "AE_FIXED_AGAIN_COMP_BY_ISP_DGAIN"
+                                        }
+                                    }
+                                ]
+                            },
+                            {
+                                "range_type": "AE_RANGE_TYPE_MANUAL",
+                                "video_type": "AE_VIDEO_TYPE_NORMAL",
+                                "still_type": "AE_STILL_TYPE_NORMAL",
+                                "fps_range":[0, 501],
+                                "expo_range": [
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
+                                        "fnum_range": {
+                                            "min": 4.0,
+                                            "max": 4.0
+                                        },
+                                        "shu_range": {
+                                            "min": 0.0001,
+                                            "max": 5000
+                                        },
+                                        "gain_range": {
+                                            "min": 1.0,
+                                            "max": 512
+                                        },
+                                        "nd_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
+                                        "fnum_range": {
+                                            "min": 4.0,
+                                            "max": 4.0
+                                        },
+                                        "shu_range": {
+                                            "min": 0.0001,
+                                            "max": 5000
+                                        },
+                                        "gain_range": {
+                                            "min": 1.0,
+                                            "max": 512
+                                        },
+                                        "nd_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
+                                        "fnum_range": {
+                                            "min": 4.0,
+                                            "max": 4.0
+                                        },
+                                        "shu_range": {
+                                            "min": 0.0001,
+                                            "max": 5000
+                                        },
+                                        "gain_range": {
+                                            "min": 1.0,
+                                            "max": 512
+                                        },
+                                        "nd_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        }
+                                    }
+                                    ],
+                                "gain_compo_range": [
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
+                                        "sensor_again_range": {
+                                            "min": 1.0,
+                                            "max": 239.3994
+                                        },
+                                        "sensor_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        },
+                                        "isp_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 24
+                                        },
+                                        "fixed_again_info": {
+                                            "fixed_again_enable": "AAA_TRUE",
+                                            "fixed_again_list": [1, 2, 4, 8, 16, 32, 64, 128, 256],
+                                            "fixed_again_comp_type" : "AE_FIXED_AGAIN_COMP_BY_ISP_DGAIN"
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
+                                        "sensor_again_range": {
+                                            "min": 1.0,
+                                            "max": 239.3994
+                                        },
+                                        "sensor_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        },
+                                        "isp_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 24
+                                        },
+                                        "fixed_again_info": {
+                                            "fixed_again_enable": "AAA_TRUE",
+                                            "fixed_again_list": [1, 2, 4, 8, 16, 32, 64, 128, 256],
+                                            "fixed_again_comp_type" : "AE_FIXED_AGAIN_COMP_BY_ISP_DGAIN"
+                                        }
+                                    },
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
+                                        "sensor_again_range": {
+                                            "min": 1.0,
+                                            "max": 239.3994
+                                        },
+                                        "sensor_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 1.0
+                                        },
+                                        "isp_dgain_range": {
+                                            "min": 1.0,
+                                            "max": 24
+                                        },
+                                        "fixed_again_info": {
+                                            "fixed_again_enable": "AAA_TRUE",
+                                            "fixed_again_list": [1, 2, 4, 8, 16, 32, 64, 128, 256],
+                                            "fixed_again_comp_type" : "AE_FIXED_AGAIN_COMP_BY_ISP_DGAIN"
+                                        }
+                                    }
+                                ]
+                            }
+                        ],
+                        "expo_comp_info" :{
+                            "fnum_comp_type": "AE_EXPO_COMP_NONE",
+                            "shu_comp_type": "AE_EXPO_COMP_NONE",
+                            "sensor_again_comp_type": "AE_EXPO_COMP_NONE"
+                        },
+                        "disp_info":{
+                            "disp_iso_vec":[50, 100, 200, 400, 800, 1600, 3200, 6400, 12800, 25600],
+                            "clip_iso_enable": "AAA_TRUE",
+                            "skip_clip_iso_m_mode_auto": "AAA_TRUE"
+                            },
+                        "normal": {
+                            "type": "ALGO_NORMAL",
+                            "expo_alloc_info": {
+                                "expo_kp_vec": [
+                                    { "fnum": 4.0, "shu": 5000.00, "gain": 512, "nd": 1.0 },
+                                    { "fnum": 4.0, "shu": 0.100000, "gain": 512, "nd": 1.0 },
+                                    { "fnum": 4.0, "shu": 0.100000, "gain": 64.0, "nd": 1.0 },
+                                    { "fnum": 4.0, "shu": 0.033333, "gain": 64.0, "nd": 1.0 },
+                                    { "fnum": 4.0, "shu": 0.033333, "gain": 1.0, "nd": 1.0 },
+                                    { "fnum": 4.0, "shu": 0.0001, "gain": 1.0, "nd": 1.0 },
+                                    { "fnum": 100.0, "shu": 0.0001, "gain": 1.0, "nd": 1.0 }
+                                ],
+                                "diagram_adjust_prio": [
+                                    {
+                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
+                                        "prio": ["DIAGRAM_ADJUST_PROGRAM_SHIFT", "DIAGRAM_ADJUST_FIXED_ISO" , "DIAGRAM_ADJUST_SAFE_SHU"]
+                                    }
+                                ],
+                                "anti_flk_info": {
+                                    "flk_50_param": {
+                                        "flk_tv_vec": [
+                                            6.6439, 5.6439, 5.0589, 4.6439, 4.3219, 4.0589, 3.8365, 3.6439, 3.4739, 3.3219,
+                                            3.1844, 3.0589, 2.9434, 2.8365, 2.7370, 2.6439, 2.5564, 2.4739, 2.3959, 2.3219,
+                                            2.2515, 2.1844, 2.1203, 2.0589, 2.0000
+                                        ],
+                                        "sv_range_vec": [
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 }
+                                        ]
+                                    },
+                                    "flk_60_param": {
+                                        "flk_tv_vec": [
+                                            6.9069, 5.9069, 5.3219, 4.9069, 4.5850, 4.3219, 4.0995, 3.9069, 3.7370, 3.5850,
+                                            3.4475, 3.3219, 3.2065, 3.0995, 3.0000, 2.9069, 2.8194, 2.7370, 2.6590, 2.5850,
+                                            2.5146, 2.4475, 2.3833, 2.3219, 2.2630, 2.2065, 2.1520, 2.0995, 2.0489, 2.0000
+                                        ],
+                                        "sv_range_vec": [
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 },
+                                            { "min": 0.0, "max": 6.0 }
+                                        ]
+                                    },
+                                    "tv_comp_types": [
+                                        "APEX_SV"
+                                    ]
+                                },
+                                "motion_blur_info": {
+                                    "ctrl_type": "AE_MOTION_BLUR_CTRL_REDUCE",
+                                    "blur_tv": {
+                                        "axis0_type": "MODULATION_AXIS_TYPE_MOTION",
+                                        "axis1_type": "MODULATION_AXIS_TYPE_EIS",
+                                        "axis0": [ 1, 3, 6 ],
+                                        "axis1": [ 1, 1, 1 ],
+                                        "value": [ 4.91, 4.91, 4.91,
+                                                   4.91, 4.91, 4.91,
+                                                   4.91, 4.91, 4.91]
+                                    },
+                                    "tv_comp_types": [
+                                        "APEX_SV",
+                                        "APEX_TV"
+                                    ],
+                                    "max_sv": {
+                                        "value": [ 10.0 ]
+                                    },
+                                    "sv_comp_types": [
+                                        "APEX_TV",
+                                        "APEX_SV"
+                                    ]
+                                },
+                                "program_shift_info": {
+                                    "av_comp_types": [
+                                        "APEX_TV"
+                                    ]
+                                },
+                                "fixed_iso_info": {
+                                    "skip_fixed_iso_m_mode_auto": "AAA_TRUE",
+                                    "fixed_iso_value": [50, 100, 200, 400, 800, 1600, 3200, 6400, 12800, 25600],
+                                    "sv_comp_types": [
+                                        "APEX_TV",
+                                        "APEX_AV",
+                                        "APEX_SV"
+                                    ],
+                                    "smooth_ak_high": 0.1,
+                                    "smooth_ak_low": 0.01
+                                },
+                                "safe_shu_info": {
+                                    "tv_comp_types": [
+                                        "APEX_SV",
+                                        "APEX_TV"
+                                    ]
+                                }
+                            }
+                        }
+                    }
+                ]
+            },
             "liveview": [
                 {
                     "mode": "AE_LIVEVIEW_MODE_STILL",
@@ -300,280 +734,6 @@
                     ],
                     "algo_vec": [
                         {
-                            "assist_af": {
-                                "type": "ALGO_ASSIST_AF",
-                                "assist_af_info": {
-                                    "enable": "AAA_TRUE",
-                                    "assist_af_waiting_frame": 3,
-                                    "assist_af_tar": 0.2,
-                                    "assist_af_ev_tbl": [-4.5, -0.8, 0.8, 4.5],
-                                    "assist_af_ev_clip_tbl": [-3.0, 0.0, 0.0, 3.0],
-                                    "af_done_frame": 5
-                                },
-                                "assist_af_led_info": {
-                                    "enable": "AAA_TRUE",
-                                    "af_done_frame": 5,
-                                    "led_intensity": 1.0,
-                                    "led_trigger_log_expo_high": 1.0,
-                                    "led_trigger_log_expo_low": 0.0,
-                                    "lens_cap_on_luma": 0.0028
-                                },
-                                "assist_af_pd_info": {
-                                    "enable": "AAA_TRUE",
-                                    "pd_tar": 0.18,
-                                    "pd_motion_tar": 0.15,
-                                    "tolerance_expo": 0.15,
-                                    "pd_max_shu_lv": [5.0, 6.0, 7.0, 8.0, 10.0],
-                                    "pd_max_shu_motion": [0, 1, 2],
-                                    "pd_max_shu": [
-                                        0.2, 0.2, 0.2,
-                                        0.2, 0.005, 0.0015,
-                                        0.2, 0.004, 0.0015,
-                                        0.2, 0.003, 0.0015,
-                                        0.2, 0.002, 0.0015
-                                    ],
-                                    "pd_diagram_kp_vec": [
-                                        { "fnum": 1.0, "shu": 0.200000, "gain": 15.1281, "nd": 1.0 },
-                                        { "fnum": 1.0, "shu": 0.200000, "gain": 1.0, "nd": 1.0 },
-                                        { "fnum": 1.0, "shu": 0.0001, "gain": 1.0, "nd": 1.0 }
-                                    ],
-                                    "pd_anti_flk_info": {
-                                        "flk_50_tv_vec": [
-                                                6.6439, 5.6439, 5.0589, 4.6439, 4.3219, 4.0589, 3.8365, 3.6439, 3.4739, 3.3219,
-                                                3.1844, 3.0589, 2.9434, 2.8365, 2.7370, 2.6439, 2.5564, 2.4739, 2.3959, 2.3219,
-                                                2.2515, 2.1844, 2.1203, 2.0589, 2.0000
-                                        ],
-                                        "flk_60_tv_vec": [
-                                                6.9069, 5.9069, 5.3219, 4.9069, 4.5850, 4.3219, 4.0995, 3.9069, 3.7370, 3.5850,
-                                                3.4475, 3.3219, 3.2065, 3.0995, 3.0000, 2.9069, 2.8194, 2.7370, 2.6590, 2.5850,
-                                                2.5146, 2.4475, 2.3833, 2.3219, 2.2630, 2.2065, 2.1520, 2.0995, 2.0489, 2.0000
-                                        ]
-                                    },
-                                    "sat_stat_weight": 3,
-                                    "sat_bin_range": [1.0, 1.0],
-                                    "sat_ratio": [0.01, 0.05, 0.15, 0.2],
-                                    "sat_comp_ev": [0.0, -0.3, -0.5, -0.8],
-                                    "cg_control": "AAA_FALSE",
-                                    "cg_ratio_for_pd": 3.8
-                                }
-                            },
-                            "face_metering": {
-                                "type": "ALGO_FACE_METERING",
-                                "enable": "AAA_TRUE",
-                                "hs_enable": "AAA_TRUE",
-                                "over_expo_coef": 1.0,
-                                "bg_info":{
-                                    "bg_hl_info":{
-                                        "enable": "AAA_FALSE",
-                                        "ratio_range": {
-                                            "min": 0.9,
-                                            "max": 0.975
-                                        },
-                                        "ref": {
-                                            "axis0_type": "MODULATION_AXIS_TYPE_LV",
-                                            "axis0": [ 8.0, 11.0 ],
-                                            "value": [ 0.4, 0.6 ]
-                                        },
-                                        "ref_adj_by_sat_contrast": {
-                                            "sat": [ 0.2, 0.4, 0.7 ],
-                                            "contrast": [ 0.13, 0.25 ],
-                                            "ratio": [
-                                                1.0, 1.0,
-                                                0.9, 0.9,
-                                                0.8, 0.7
-                                            ]
-                                        },
-                                        "min_hl_eb": {
-                                            "axis0_type": "MODULATION_AXIS_TYPE_LV",
-                                            "axis0": [ 10.0, 14.0 ],
-                                            "value": [ 0.0, -0.5 ]
-                                        }
-                                    },
-                                    "bg_ll_info": {
-                                        "enable": "AAA_FALSE",
-                                        "ratio_range": {
-                                            "min": 0.05,
-                                            "max": 0.35
-                                        },
-                                        "ref": {
-                                            "axis0_type": "MODULATION_AXIS_TYPE_LV",
-                                            "axis0": [ 8.0, 11.0, 13.0, 15.0, 17.0 ],
-                                            "value":[ 0.08, 0.105, 0.105, 0.125, 0.15 ]
-                                        },
-                                        "max_ll_eb": {
-                                            "axis0_type": "MODULATION_AXIS_TYPE_LV",
-                                            "axis0": [13.0, 14.0, 15.0, 16.0, 17.0],
-                                            "value": [0.55, 0.65, 0.75, 0.85, 0.95]
-                                        }
-                                    }
-                                },
-                                "roi_filter_param": {
-                                    "roi_expo_buf_len": 64,
-                                    "roi_expo_coef":  [1,1,1,1,1,1,1,1,1,1,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,
-                                                        0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0],
-                                    "roi_expo_coef_in":  [1,1,1,1,1,1,1,1,1,1,     1,1,1,1,1,1,1,1,1,1,     0,0,0,0,0,0,0,0,0,0,
-                                                        0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0],
-                                    "roi_expo_coef_out":  [0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,
-                                                        0,0,0,0,1,1,1,1,1,1,     1,1,1,1,1,1,1,1,1,1,     1,1,1,1,1,1,1,1,1,1,     1,1,1,1],
-                                    "roi_weight_coef_in":  [1,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,
-                                                        0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0],
-                                    "roi_weight_coef_out":  [0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,
-                                                        0,0,0,0,0,10,10,10,20,8,     8,8,8,6,6,6,6,4,4,4,     4,4,3,3,3,3,2,2,2,2,     1,1,1,1]
-                        
-                                },
-                                "motion_param": {
-                                    "appear_cnt": 0,
-                                    "waiting_disappear_cnt":  0,
-                                    "disappear_cnt":  0,
-                                    "move_cnt": 0,
-                                    "steady_cnt": 0,
-                                    "overlap_th":  0
-                                },
-                                "roi_info":[
-                                    {
-                                        "enum_array":["AAA_ROI_TYPE_FACE"],
-                                        "process_info": {
-                                            "shrink_param": {
-                                                "left": 0.16,
-                                                "right": 0.16,
-                                                "top": 0.16,
-                                                "bottom": 0.16
-                                            },
-                                            "weight_param": {
-                                                "size": 0.5,
-                                                "conf": 0.2,
-                                                "position": 0.3,
-                                                "min_weight": 0.01,
-                                                "af_detected_weight" : 1.3,
-                                                "af_non_detected_weight": 0.6
-                                            },
-                                            "weight_adj_by_pos": {
-                                                "distance": [0.4, 0.5, 0.7, 0.8, 0.9],
-                                                "ratio": [1.0, 0.9, 0.5, 0.2, 0.1]
-                                            },
-                                            "weight_adj_by_size": {
-                                                "size": [0.008, 0.016, 0.0234, 0.031, 0.035],
-                                                "ratio": [0.0, 0.3, 0.6, 0.8, 1.0]
-                                            },
-                                            "weight_adj_by_conf":{
-                                                "confidence": [0.0, 0.35, 0.45, 0.8, 1.0],
-                                                "ratio": [0.0, 0.4, 0.7, 0.9, 1.0]
-                                            },
-                                            "weight_adj_by_overlap":{
-                                                "overlap": [0,0.5,0.75,0.9,1.0],
-                                                "ratio": [1.0,1.0,1.0,1.0,1.0]
-                                            }
-                                        },
-                                        "metering_info": {
-                                            "base_param": {
-                                                "base_ref": {
-                                                    "ref": 0.13,
-                                                    "lv_vec":[
-                                                        -4.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0, 14.0
-                                                    ],
-                                                    "ev_bias_vec":[
-                                                        -0.5, -0.3, -0.2, -0.1, -0.1, 0.0, 0.0, 0.05, 0.1, 0.1, 0.1
-                                                    ]
-                                                },
-                                                "roi_bias": {
-                                                    "lv_vec": [-4.0, 6.0, 20.0],
-                                                    "max_ev_bias_vec":[1.0, 1.0, 1.0],
-                                                    "min_ev_bias_vec":[-1.0, -1.0, -1.0]
-                                                }
-                                            },
-                                            "short_param": {
-                                                "enable": "AAA_FALSE",
-                                                "size_th": 0.005,
-                                                "roi_ak_trigger_info":{
-                                                    "sat_ratio_range": {
-                                                        "min": 0.985,
-                                                        "max": 0.999
-                                                    },
-                                                    "sat_ref": {
-                                                        "axis0_type": "MODULATION_AXIS_TYPE_LV",
-                                                        "axis0": [ 5.0, 8.0, 11.0 ],
-                                                        "value": [ 0.3, 0.65, 0.7 ]
-                                                    },
-                                                    "hl_ratio_range": {
-                                                        "min": 0.94,
-                                                        "max": 0.985
-                                                    },
-                                                    "hl_ref": {
-                                                        "axis0_type": "MODULATION_AXIS_TYPE_LV",
-                                                        "axis0": [ 8.0, 11.0 ],
-                                                        "value": [ 0.52, 0.6 ]
-                                                    },
-                                                    "hl_ref_adj_by_sat_contrast": {
-                                                        "sat": [ 0.1, 0.3, 0.5 ],
-                                                        "contrast": [ 0.04, 0.1 ],
-                                                        "ratio": [
-                                                            1.0, 0.57,
-                                                            0.6, 0.57,
-                                                            0.57, 0.57
-                                                        ]
-                                                    }
-                                                },
-                                                "roi_ak_limit_info": {
-                                                    "ll_ratio_range": {
-                                                        "min": 0.1,
-                                                        "max": 0.4
-                                                    },
-                                                    "ll_ref": {
-                                                        "axis0_type": "MODULATION_AXIS_TYPE_LV",
-                                                        "axis0": [ 5.5, 7.5, 9.0 ],
-                                                        "value": [ 0.000001, 0.0008, 0.0017 ]
-                                                    },
-                                                    "non_lin_ref": {
-                                                        "axis0_type": "MODULATION_AXIS_TYPE_LV",
-                                                        "axis0": [],
-                                                        "value": [ 0.004 ]
-                                                    },
-                                                    "max_ak_eb": {
-                                                        "axis0_type": "MODULATION_AXIS_TYPE_LV",
-                                                        "axis0": [],
-                                                        "value": [ 2.0 ]
-                                                    },
-                                                    "max_drc_eb": {
-                                                        "axis0_type": "MODULATION_AXIS_TYPE_LV",
-                                                        "axis0": [],
-                                                        "value": [ 2.0 ]
-                                                    }
-                                                }
-                                            },
-                                            "ev_adj": {
-                                                "enable": "AAA_TRUE",
-                                                "roi_ev_in_vec":[-2.0, -1.5, -0.8, -0.2, 0.15, 0.9, 1.5, 2.1, 2.5],
-                                                "roi_ev_out_vec":[-1.6, -1.1, -0.3, 0.0, 0.0, 0.3, 0.8, 1.4, 1.8]
-                                            },
-                                            "weight_param": {
-                                                "enable":"AAA_FALSE",
-                                                "distance": [0.0, 0.9, 1.0],
-                                                "ratio": [1.0, 1.0, 1.0]
-                                            },
-                                            "expo_weight": {
-                                                "default_weight": 1000,
-                                                "size": [0.0, 0.002, 0.01, 0.05, 1.0],
-                                                "overlap": [0, 0.5,0.75,1.0],
-                                                "weight_bias": [ 0.0, 0.0, 0.0, 0.0,
-                                                        1.0, 1.0, 1.0, 1.0,
-                                                        1.0, 1.0, 1.0, 1.0,
-                                                        1.0, 1.0, 1.0, 1.0,
-                                                        1.0, 1.0, 1.0, 1.0]
-                                            },
-                                            "roi_luma_weight": {
-                                                "weak": 1.0,
-                                                "normal": 5.0,
-                                                "strong": 7.0
-                                            }
-                                        }
-                                    }
-                                ],
-                                "multi_roi_info": {
-                                    "max_delta_expo":  0.8,
-                                    "multi_roi_weight": [1.0, 0.7, 0.3, 0.1, 0, 0, 0, 0, 0, 0],
-                                    "extreme_multi_roi_weight": [1.0, 0.2, 0.1, 0.1, 0, 0, 0, 0, 0, 0]
-                                }
-                            },
                             "color_mode": "AAA_COLOR_MODE_DEFAULT",
                             "iso100_gain": 2.0,
                             "simulation_gamma_enable": "AAA_TRUE",
@@ -1452,445 +1612,285 @@
                                     "input": [1.1, 2.5, 6.0, 12.0, 20.0, 30.0],
                                     "weight": [1.3, 1.1, 1.0, 0.9, 0.7, 0.5]
                                 }
+                            },
+                            "face_metering": {
+                                "type": "ALGO_FACE_METERING",
+                                "enable": "AAA_TRUE",
+                                "hs_enable": "AAA_TRUE",
+                                "over_expo_coef": 1.0,
+                                "bg_info":{
+                                    "bg_hl_info":{
+                                        "enable": "AAA_FALSE",
+                                        "ratio_range": {
+                                            "min": 0.9,
+                                            "max": 0.975
+                                        },
+                                        "ref": {
+                                            "axis0_type": "MODULATION_AXIS_TYPE_LV",
+                                            "axis0": [ 8.0, 11.0 ],
+                                            "value": [ 0.4, 0.6 ]
+                                        },
+                                        "ref_adj_by_sat_contrast": {
+                                            "sat": [ 0.2, 0.4, 0.7 ],
+                                            "contrast": [ 0.13, 0.25 ],
+                                            "ratio": [
+                                                1.0, 1.0,
+                                                0.9, 0.9,
+                                                0.8, 0.7
+                                            ]
+                                        },
+                                        "min_hl_eb": {
+                                            "axis0_type": "MODULATION_AXIS_TYPE_LV",
+                                            "axis0": [ 10.0, 14.0 ],
+                                            "value": [ 0.0, -0.5 ]
+                                        }
+                                    },
+                                    "bg_ll_info": {
+                                        "enable": "AAA_FALSE",
+                                        "ratio_range": {
+                                            "min": 0.05,
+                                            "max": 0.35
+                                        },
+                                        "ref": {
+                                            "axis0_type": "MODULATION_AXIS_TYPE_LV",
+                                            "axis0": [ 8.0, 11.0, 13.0, 15.0, 17.0 ],
+                                            "value":[ 0.08, 0.105, 0.105, 0.125, 0.15 ]
+                                        },
+                                        "max_ll_eb": {
+                                            "axis0_type": "MODULATION_AXIS_TYPE_LV",
+                                            "axis0": [13.0, 14.0, 15.0, 16.0, 17.0],
+                                            "value": [0.55, 0.65, 0.75, 0.85, 0.95]
+                                        }
+                                    }
+                                },
+                                "roi_filter_param": {
+                                    "roi_expo_buf_len": 64,
+                                    "roi_expo_coef":  [1,1,1,1,1,1,1,1,1,1,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,
+                                                        0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0],
+                                    "roi_expo_coef_in":  [1,1,1,1,1,1,1,1,1,1,     1,1,1,1,1,1,1,1,1,1,     0,0,0,0,0,0,0,0,0,0,
+                                                        0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0],
+                                    "roi_expo_coef_out":  [0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,
+                                                        0,0,0,0,1,1,1,1,1,1,     1,1,1,1,1,1,1,1,1,1,     1,1,1,1,1,1,1,1,1,1,     1,1,1,1],
+                                    "roi_weight_coef_in":  [1,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,
+                                                        0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0],
+                                    "roi_weight_coef_out":  [0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,     0,0,0,0,0,0,0,0,0,0,
+                                                        0,0,0,0,0,10,10,10,20,8,     8,8,8,6,6,6,6,4,4,4,     4,4,3,3,3,3,2,2,2,2,     1,1,1,1]
+                        
+                                },
+                                "motion_param": {
+                                    "appear_cnt": 0,
+                                    "waiting_disappear_cnt":  0,
+                                    "disappear_cnt":  0,
+                                    "move_cnt": 0,
+                                    "steady_cnt": 0,
+                                    "overlap_th":  0
+                                },
+                                "roi_info":[
+                                    {
+                                        "enum_array":["AAA_ROI_TYPE_FACE"],
+                                        "process_info": {
+                                            "shrink_param": {
+                                                "left": 0.16,
+                                                "right": 0.16,
+                                                "top": 0.16,
+                                                "bottom": 0.16
+                                            },
+                                            "weight_param": {
+                                                "size": 0.5,
+                                                "conf": 0.2,
+                                                "position": 0.3,
+                                                "min_weight": 0.01,
+                                                "af_detected_weight" : 1.3,
+                                                "af_non_detected_weight": 0.6
+                                            },
+                                            "weight_adj_by_pos": {
+                                                "distance": [0.4, 0.5, 0.7, 0.8, 0.9],
+                                                "ratio": [1.0, 0.9, 0.5, 0.2, 0.1]
+                                            },
+                                            "weight_adj_by_size": {
+                                                "size": [0.008, 0.016, 0.0234, 0.031, 0.035],
+                                                "ratio": [0.0, 0.3, 0.6, 0.8, 1.0]
+                                            },
+                                            "weight_adj_by_conf":{
+                                                "confidence": [0.0, 0.35, 0.45, 0.8, 1.0],
+                                                "ratio": [0.0, 0.4, 0.7, 0.9, 1.0]
+                                            },
+                                            "weight_adj_by_overlap":{
+                                                "overlap": [0,0.5,0.75,0.9,1.0],
+                                                "ratio": [1.0,1.0,1.0,1.0,1.0]
+                                            }
+                                        },
+                                        "metering_info": {
+                                            "base_param": {
+                                                "base_ref": {
+                                                    "ref": 0.13,
+                                                    "lv_vec":[
+                                                        -4.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0, 14.0
+                                                    ],
+                                                    "ev_bias_vec":[
+                                                        -0.5, -0.3, -0.2, -0.1, -0.1, 0.0, 0.0, 0.05, 0.1, 0.1, 0.1
+                                                    ]
+                                                },
+                                                "roi_bias": {
+                                                    "lv_vec": [-4.0, 6.0, 20.0],
+                                                    "max_ev_bias_vec":[1.0, 1.0, 1.0],
+                                                    "min_ev_bias_vec":[-1.0, -1.0, -1.0]
+                                                }
+                                            },
+                                            "short_param": {
+                                                "enable": "AAA_FALSE",
+                                                "size_th": 0.005,
+                                                "roi_ak_trigger_info":{
+                                                    "sat_ratio_range": {
+                                                        "min": 0.985,
+                                                        "max": 0.999
+                                                    },
+                                                    "sat_ref": {
+                                                        "axis0_type": "MODULATION_AXIS_TYPE_LV",
+                                                        "axis0": [ 5.0, 8.0, 11.0 ],
+                                                        "value": [ 0.3, 0.65, 0.7 ]
+                                                    },
+                                                    "hl_ratio_range": {
+                                                        "min": 0.94,
+                                                        "max": 0.985
+                                                    },
+                                                    "hl_ref": {
+                                                        "axis0_type": "MODULATION_AXIS_TYPE_LV",
+                                                        "axis0": [ 8.0, 11.0 ],
+                                                        "value": [ 0.52, 0.6 ]
+                                                    },
+                                                    "hl_ref_adj_by_sat_contrast": {
+                                                        "sat": [ 0.1, 0.3, 0.5 ],
+                                                        "contrast": [ 0.04, 0.1 ],
+                                                        "ratio": [
+                                                            1.0, 0.57,
+                                                            0.6, 0.57,
+                                                            0.57, 0.57
+                                                        ]
+                                                    }
+                                                },
+                                                "roi_ak_limit_info": {
+                                                    "ll_ratio_range": {
+                                                        "min": 0.1,
+                                                        "max": 0.4
+                                                    },
+                                                    "ll_ref": {
+                                                        "axis0_type": "MODULATION_AXIS_TYPE_LV",
+                                                        "axis0": [ 5.5, 7.5, 9.0 ],
+                                                        "value": [ 0.000001, 0.0008, 0.0017 ]
+                                                    },
+                                                    "non_lin_ref": {
+                                                        "axis0_type": "MODULATION_AXIS_TYPE_LV",
+                                                        "axis0": [],
+                                                        "value": [ 0.004 ]
+                                                    },
+                                                    "max_ak_eb": {
+                                                        "axis0_type": "MODULATION_AXIS_TYPE_LV",
+                                                        "axis0": [],
+                                                        "value": [ 2.0 ]
+                                                    },
+                                                    "max_drc_eb": {
+                                                        "axis0_type": "MODULATION_AXIS_TYPE_LV",
+                                                        "axis0": [],
+                                                        "value": [ 2.0 ]
+                                                    }
+                                                }
+                                            },
+                                            "ev_adj": {
+                                                "enable": "AAA_TRUE",
+                                                "roi_ev_in_vec":[-2.0, -1.5, -0.8, -0.2, 0.15, 0.9, 1.5, 2.1, 2.5],
+                                                "roi_ev_out_vec":[-1.6, -1.1, -0.3, 0.0, 0.0, 0.3, 0.8, 1.4, 1.8]
+                                            },
+                                            "weight_param": {
+                                                "enable":"AAA_FALSE",
+                                                "distance": [0.0, 0.9, 1.0],
+                                                "ratio": [1.0, 1.0, 1.0]
+                                            },
+                                            "expo_weight": {
+                                                "default_weight": 1000,
+                                                "size": [0.0, 0.002, 0.01, 0.05, 1.0],
+                                                "overlap": [0, 0.5,0.75,1.0],
+                                                "weight_bias": [ 0.0, 0.0, 0.0, 0.0,
+                                                        1.0, 1.0, 1.0, 1.0,
+                                                        1.0, 1.0, 1.0, 1.0,
+                                                        1.0, 1.0, 1.0, 1.0,
+                                                        1.0, 1.0, 1.0, 1.0]
+                                            },
+                                            "roi_luma_weight": {
+                                                "weak": 1.0,
+                                                "normal": 5.0,
+                                                "strong": 7.0
+                                            }
+                                        }
+                                    }
+                                ],
+                                "multi_roi_info": {
+                                    "max_delta_expo":  0.8,
+                                    "multi_roi_weight": [1.0, 0.7, 0.3, 0.1, 0, 0, 0, 0, 0, 0],
+                                    "extreme_multi_roi_weight": [1.0, 0.2, 0.1, 0.1, 0, 0, 0, 0, 0, 0]
+                                }
+                            },
+                            "assist_af": {
+                                "type": "ALGO_ASSIST_AF",
+                                "assist_af_info": {
+                                    "enable": "AAA_TRUE",
+                                    "assist_af_waiting_frame": 3,
+                                    "assist_af_tar": 0.2,
+                                    "assist_af_ev_tbl": [-4.5, -0.8, 0.8, 4.5],
+                                    "assist_af_ev_clip_tbl": [-3.0, 0.0, 0.0, 3.0],
+                                    "af_done_frame": 5
+                                },
+                                "assist_af_led_info": {
+                                    "enable": "AAA_TRUE",
+                                    "af_done_frame": 5,
+                                    "led_intensity": 1.0,
+                                    "led_trigger_log_expo_high": 1.0,
+                                    "led_trigger_log_expo_low": 0.0,
+                                    "lens_cap_on_luma": 0.0028
+                                },
+                                "assist_af_pd_info": {
+                                    "enable": "AAA_TRUE",
+                                    "pd_tar": 0.18,
+                                    "pd_motion_tar": 0.15,
+                                    "tolerance_expo": 0.15,
+                                    "pd_max_shu_lv": [5.0, 6.0, 7.0, 8.0, 10.0],
+                                    "pd_max_shu_motion": [0, 1, 2],
+                                    "pd_max_shu": [
+                                        0.2, 0.2, 0.2,
+                                        0.2, 0.005, 0.0015,
+                                        0.2, 0.004, 0.0015,
+                                        0.2, 0.003, 0.0015,
+                                        0.2, 0.002, 0.0015
+                                    ],
+                                    "pd_diagram_kp_vec": [
+                                        { "fnum": 1.0, "shu": 0.200000, "gain": 15.1281, "nd": 1.0 },
+                                        { "fnum": 1.0, "shu": 0.200000, "gain": 1.0, "nd": 1.0 },
+                                        { "fnum": 1.0, "shu": 0.0001, "gain": 1.0, "nd": 1.0 }
+                                    ],
+                                    "pd_anti_flk_info": {
+                                        "flk_50_tv_vec": [
+                                                6.6439, 5.6439, 5.0589, 4.6439, 4.3219, 4.0589, 3.8365, 3.6439, 3.4739, 3.3219,
+                                                3.1844, 3.0589, 2.9434, 2.8365, 2.7370, 2.6439, 2.5564, 2.4739, 2.3959, 2.3219,
+                                                2.2515, 2.1844, 2.1203, 2.0589, 2.0000
+                                        ],
+                                        "flk_60_tv_vec": [
+                                                6.9069, 5.9069, 5.3219, 4.9069, 4.5850, 4.3219, 4.0995, 3.9069, 3.7370, 3.5850,
+                                                3.4475, 3.3219, 3.2065, 3.0995, 3.0000, 2.9069, 2.8194, 2.7370, 2.6590, 2.5850,
+                                                2.5146, 2.4475, 2.3833, 2.3219, 2.2630, 2.2065, 2.1520, 2.0995, 2.0489, 2.0000
+                                        ]
+                                    },
+                                    "sat_stat_weight": 3,
+                                    "sat_bin_range": [1.0, 1.0],
+                                    "sat_ratio": [0.01, 0.05, 0.15, 0.2],
+                                    "sat_comp_ev": [0.0, -0.3, -0.5, -0.8],
+                                    "cg_control": "AAA_FALSE",
+                                    "cg_ratio_for_pd": 3.8
+                                }
                             }
                         }
                     ]
                 }
-            ],
-            "still": {
-                "liveview_mode": "AE_LIVEVIEW_MODE_STILL",
-                "color_mode_vec": [
-                    "AAA_COLOR_MODE_DEFAULT"
-                ],
-                "algo_type_vec": [
-                    "ALGO_NORMAL"
-                ],
-                "algo_vec": [
-                    {
-                        "color_mode": "AAA_COLOR_MODE_DEFAULT",
-                        "iso100_gain": 2.0,
-                        "simulation_gamma_enable": "AAA_TRUE",
-                        "simulation_dummy_enable": "AAA_TRUE",
-                        "simulation_lv_normal_enable": "AAA_TRUE",
-                        "real_ev_bias_enable": "AAA_TRUE",
-                        "ev_bias_clamp_enable": "AAA_FALSE",
-                        "changeble_lens": "AAA_TRUE",
-                        "live_min_av_enable": "AAA_TRUE",
-                        "use_still_manual_shu_cmd": "AAA_TRUE",
-                        "shu_config_no_limit_flag": "AAA_TRUE",
-                        "use_adjust_aperture": "AAA_TRUE",
-                        "range_info": [
-                            {
-                                "range_type": "AE_RANGE_TYPE_AUTO",
-                                "video_type": "AE_VIDEO_TYPE_NORMAL",
-                                "still_type": "AE_STILL_TYPE_NORMAL",
-                                "fps_range":[0, 501],
-                                "expo_range": [
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
-                                        "fnum_range": {
-                                            "min": 4.0,
-                                            "max": 4.0
-                                        },
-                                        "shu_range": {
-                                            "min": 0.0001,
-                                            "max": 5000
-                                        },
-                                        "gain_range": {
-                                            "min": 1.0,
-                                            "max": 512
-                                        },
-                                        "nd_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        }
-                                    },
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
-                                        "fnum_range": {
-                                            "min": 4.0,
-                                            "max": 4.0
-                                        },
-                                        "shu_range": {
-                                            "min": 0.0001,
-                                            "max": 5000
-                                        },
-                                        "gain_range": {
-                                            "min": 1.0,
-                                            "max": 512
-                                        },
-                                        "nd_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        }
-                                    },
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
-                                        "fnum_range": {
-                                            "min": 4.0,
-                                            "max": 4.0
-                                        },
-                                        "shu_range": {
-                                            "min": 0.0001,
-                                            "max": 5000
-                                        },
-                                        "gain_range": {
-                                            "min": 1.0,
-                                            "max": 512
-                                        },
-                                        "nd_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        }
-                                    }
-                                    ],
-                                "gain_compo_range": [
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
-                                        "sensor_again_range": {
-                                            "min": 1.0,
-                                            "max": 239.3994
-                                        },
-                                        "sensor_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        },
-                                        "isp_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 24
-                                        },
-                                        "fixed_again_info": {
-                                            "fixed_again_enable": "AAA_TRUE",
-                                            "fixed_again_list": [1, 2, 4, 8, 16, 32, 64, 128, 256],
-                                            "fixed_again_comp_type" : "AE_FIXED_AGAIN_COMP_BY_ISP_DGAIN"
-                                        }
-                                    },
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_SHORT",
-                                        "sensor_again_range": {
-                                            "min": 1.0,
-                                            "max": 239.3994
-                                        },
-                                        "sensor_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        },
-                                        "isp_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 24
-                                        },
-                                        "fixed_again_info": {
-                                            "fixed_again_enable": "AAA_TRUE",
-                                            "fixed_again_list": [1, 2, 4, 8, 16, 32, 64, 128, 256],
-                                            "fixed_again_comp_type" : "AE_FIXED_AGAIN_COMP_BY_ISP_DGAIN"
-                                        }
-                                    },
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_HDR_MIDDLE",
-                                        "sensor_again_range": {
-                                            "min": 1.0,
-                                            "max": 239.3994
-                                        },
-                                        "sensor_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
-                                        },
-                                        "isp_dgain_range": {
-                                            "min": 1.0,
-                                            "max": 24
-                                        },
-                                        "fixed_again_info": {
-                                            "fixed_again_enable": "AAA_TRUE",
-                                            "fixed_again_list": [1, 2, 4, 8, 16, 32, 64, 128, 256],
-                                            "fixed_again_comp_type" : "AE_FIXED_AGAIN_COMP_BY_ISP_DGAIN"
-                                        }
-                                    }
-                                ]
-                            },
-                            {
-                                "range_type": "AE_RANGE_TYPE_MANUAL",
-                                "video_type": "AE_VIDEO_TYPE_NORMAL",
-                                "still_type": "AE_STILL_TYPE_NORMAL",
-                                "fps_range":[0, 501],
-                                "expo_range": [
-                                    {
-                                        "expo_type": "AAA_SENSOR_EXPO_PARAM_TYPE_NORMAL",
-                                        "fnum_range": {
-                                            "min": 4.0,
-                                            "max": 4.0
-                                        },
-                                        "shu_range": {
-                                            "min": 0.0001,
-                                            "max": 5000
-                                        },
-                                        "gain_range": {
-                                            "min": 1.0,
-                                            "max": 512
-                                        },
-                                        "nd_range": {
-                                            "min": 1.0,
-                                            "max": 1.0
````

## Lens Firmware

> 已跳过: 非 lens 固件（kind != lens）

## Appendix

<details><summary>Filesystem 详表（1604 行）</summary>

| Path | Status | Old Size | New Size | Δ | Tree |
|---|---|---|---|---|---|
| `/bin/Image_k2` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.9 MB | 4.9 MB | +0 B | system |
| `/bin/adb` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 MB | 1.2 MB | +0 B | system |
| `/bin/adbd` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.7 MB | 1.7 MB | +0 B | system |
| `/bin/ads6401_test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 715.7 KB | 715.7 KB | +0 B | system |
| `/bin/amt_test_cmd` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.3 KB | 8.3 KB | +0 B | system |
| `/bin/amt_util_test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.6 KB | 12.6 KB | +0 B | system |
| `/bin/as7341_link_test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.2 KB | 5.2 KB | +0 B | system |
| `/bin/as7341_spectrum_calibrate` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.8 KB | 5.8 KB | +0 B | system |
| `/bin/auto_analysis.py` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 10.8 KB | 10.8 KB | +0 B | system |
| `/bin/binderDriverInterfaceTest` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 264.5 KB | 264.5 KB | +0 B | system |
| `/bin/binderLibTest` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 329.2 KB | 329.2 KB | +0 B | system |
| `/bin/blkid` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.5 KB | 12.5 KB | +0 B | system |
| `/bin/blkparse` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 220.0 KB | 220.0 KB | +0 B | system |
| `/bin/blktrace` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 271.2 KB | 271.2 KB | +0 B | system |
| `/bin/boot_control` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 492.3 KB | 492.3 KB | +0 B | system |
| `/bin/boottime_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/bin/brdver_ddrtype.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 337 B | 337 B | +0 B | system |
| `/bin/brdver_hwrev.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 337 B | 337 B | +0 B | system |
| `/bin/brdver_prodtype.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 386 B | 386 B | +0 B | system |
| `/bin/bsa_server` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.7 MB | 1.7 MB | +0 B | system |
| `/bin/bt_bsa_app` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 427.4 KB | 427.4 KB | +0 B | system |
| `/bin/btt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 952.4 KB | 952.4 KB | +0 B | system |
| `/bin/busctl` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.2 KB | 7.2 KB | +0 B | system |
| `/bin/c2d_ut` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 48.5 KB | 48.5 KB | +0 B | system |
| `/bin/calib-tool` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 51.4 KB | 51.4 KB | +0 B | system |
| `/bin/cam_dt_cmdline` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 20.0 KB | 20.0 KB | +0 B | system |
| `/bin/cam_log_dump.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 KB | 1.2 KB | +0 B | system |
| `/bin/cam_logcat` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 68 B | 68 B | +0 B | system |
| `/bin/camera-expose` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.6 MB | 2.6 MB | +0 B | system |
| `/bin/camera-gui` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 64.7 MB | 64.7 MB | +0 B | system |
| `/bin/camera-service` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 13.1 MB | 13.1 MB | +0 B | system |
| `/bin/camera-storage` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.9 MB | 3.9 MB | +0 B | system |
| `/bin/camera-system` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.2 MB | 9.2 MB | +0 B | system |
| `/bin/camera-test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.2 MB | 3.2 MB | +0 B | system |
| `/bin/camera-upgrade` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.0 MB | 2.0 MB | +0 B | system |
| `/bin/cat_wifi_param.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1,017 B | 1,017 B | +0 B | system |
| `/bin/check_and_format.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 729 B | 729 B | +0 B | system |
| `/bin/check_ddr_density.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 688 B | 688 B | +0 B | system |
| `/bin/check_ddr_vendor.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 687 B | 687 B | +0 B | system |
| `/bin/check_emmc_brand.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 315 B | 315 B | +0 B | system |
| `/bin/check_secure_debug` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.5 KB | 4.5 KB | +0 B | system |
| `/bin/cmd` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 47.2 KB | 47.2 KB | +0 B | system |
| `/bin/collect_log.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.9 KB | 1.9 KB | +0 B | system |
| `/bin/collect_logs.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.0 KB | 7.0 KB | +0 B | system |
| `/bin/conn_network` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 883.3 KB | 883.3 KB | +0 B | system |
| `/bin/conn_sw_uav` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 49.8 KB | 49.8 KB | +0 B | system |
| `/bin/coredump_monitor` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 15.5 KB | 15.5 KB | +0 B | system |
| `/bin/cpu_dvfs.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.3 KB | 7.3 KB | +0 B | system |
| `/bin/cpu_hotplug.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | system |
| `/bin/crash_dump64` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 124.3 KB | 124.3 KB | +0 B | system |
| `/bin/create_partition.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.1 KB | 5.1 KB | +0 B | system |
| `/bin/custom_debug_1.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 689 B | 689 B | +0 B | system |
| `/bin/custom_debug_2.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 688 B | 688 B | +0 B | system |
| `/bin/custom_debug_3.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 374 B | 374 B | +0 B | system |
| `/bin/custom_debug_4.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 311 B | 311 B | +0 B | system |
| `/bin/data_fsck.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 KB | 1.0 KB | +0 B | system |
| `/bin/dbus-daemon` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 MB | 1.3 MB | +0 B | system |
| `/bin/dbus-send` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 19.6 KB | 19.6 KB | +0 B | system |
| `/bin/dcam_cam_crash_log.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.2 KB | 3.2 KB | +0 B | system |
| `/bin/dcam_cht` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.0 MB | 3.0 MB | +0 B | system |
| `/bin/dcam_fct` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 239.8 KB | 239.8 KB | +0 B | system |
| `/bin/dcam_ppt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 832.2 KB | 832.2 KB | +0 B | system |
| `/bin/ddr_dfs.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.1 KB | 5.1 KB | +0 B | system |
| `/bin/dds_loading_test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 217.1 KB | 217.1 KB | +0 B | system |
| `/bin/dds_memleak_test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 217.6 KB | 217.6 KB | +0 B | system |
| `/bin/dds_shell` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 42.6 KB | 42.6 KB | +0 B | system |
| `/bin/dds_top5test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 357.4 KB | 357.4 KB | +0 B | system |
| `/bin/dds_toptest_matching_reboot` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 134.8 KB | 134.8 KB | +0 B | system |
| `/bin/debug_gui_input.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.7 KB | 3.7 KB | +0 B | system |
| `/bin/debuggerd` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.8 KB | 8.8 KB | +0 B | system |
| `/bin/devpd_ctrl.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.1 KB | 3.1 KB | +0 B | system |
| `/bin/dhd` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.7 MB | 3.7 MB | +0 B | system |
| `/bin/dispalgo_gtest` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 587.8 KB | 587.8 KB | +0 B | system |
| `/bin/dnsmasq` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 331.4 KB | 331.4 KB | +0 B | system |
| `/bin/dsp_dma_test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.1 KB | 12.1 KB | +0 B | system |
| `/bin/dspf_clt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 50.6 KB | 50.6 KB | +0 B | system |
| `/bin/duml_googletest` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 925.5 KB | 925.5 KB | +0 B | system |
| `/bin/dump_reg.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 718 B | 718 B | +0 B | system |
| `/bin/dumpexfat` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 39.0 KB | 39.0 KB | +0 B | system |
| `/bin/dumpsys` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 39.7 KB | 39.7 KB | +0 B | system |
| `/bin/duss_shell` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 81.0 KB | 81.0 KB | +0 B | system |
| `/bin/e2_leakage.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.7 KB | 1.7 KB | +0 B | system |
| `/bin/e2fsck` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 221.0 KB | 221.0 KB | +0 B | system |
| `/bin/e2fsdroid` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 21.8 KB | 21.8 KB | +0 B | system |
| `/bin/eagle2_rpmb_inject.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 196 B | 196 B | +0 B | system |
| `/bin/eagle2_state_pro.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 776 B | 776 B | +0 B | system |
| `/bin/esdd_test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 241.0 KB | 241.0 KB | +0 B | system |
| `/bin/evf-diopter` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 96.7 KB | 96.7 KB | +0 B | system |
| `/bin/execute_f2f.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.6 KB | 2.6 KB | +0 B | system |
| `/bin/exfatfsck` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 45.7 KB | 45.7 KB | +0 B | system |
| `/bin/export_storage.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/bin/fastboot` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 602.5 KB | 602.5 KB | +0 B | system |
| `/bin/flatc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 391.9 KB | 391.9 KB | +0 B | system |
| `/bin/force_vold_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.3 KB | 4.3 KB | +0 B | system |
| `/bin/gather_on_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 447 B | 447 B | +0 B | system |
| `/bin/gip_tool` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 45.2 KB | 45.2 KB | +0 B | system |
| `/bin/gpio_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 524 B | 524 B | +0 B | system |
| `/bin/hbl_audio` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.0 KB | 7.0 KB | +0 B | system |
| `/bin/hbl_cst` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 413.8 KB | 413.8 KB | +0 B | system |
| `/bin/hex-writer` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.4 MB | 1.4 MB | +0 B | system |
| `/bin/hostapd` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 788.1 KB | 788.1 KB | +0 B | system |
| `/bin/i2c_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.2 KB | 2.2 KB | +0 B | system |
| `/bin/ibistool` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.4 MB | 1.4 MB | +0 B | system |
| `/bin/icc_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 594 B | 594 B | +0 B | system |
| `/bin/imgtool` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 977.3 KB | 977.3 KB | +0 B | system |
| `/bin/imx461tool` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 18.5 KB | 18.5 KB | +0 B | system |
| `/bin/imx861_hb_exmcu_test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 799.1 KB | 799.1 KB | +0 B | system |
| `/bin/imx861_test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 581.8 KB | 581.8 KB | +0 B | system |
| `/bin/inject-keypress` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 867.7 KB | 867.7 KB | +0 B | system |
| `/bin/input-test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 74.0 KB | 74.0 KB | +0 B | system |
| `/bin/insmod_eagle_dsp.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 54 B | 54 B | +0 B | system |
| `/bin/insmod_icc_channel.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 169 B | 169 B | +0 B | system |
| `/bin/iostat` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 768.0 KB | 768.0 KB | +0 B | system |
| `/bin/iotop` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 625.5 KB | 625.5 KB | +0 B | system |
| `/bin/ip` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 321.6 KB | 321.6 KB | +0 B | system |
| `/bin/ip6tables` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 396.1 KB | 396.1 KB | +0 B | system |
| `/bin/ip_dump.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.6 KB | 1.6 KB | +0 B | system |
| `/bin/iperf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 476.2 KB | 476.2 KB | +0 B | system |
| `/bin/iperf3` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 476.2 KB | 476.2 KB | +0 B | system |
| `/bin/iptables` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 383.5 KB | 383.5 KB | +0 B | system |
| `/bin/iriscfg` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 39.8 KB | 39.8 KB | +0 B | system |
| `/bin/irisdbgc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.6 KB | 6.6 KB | +0 B | system |
| `/bin/irisdbgd` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.7 KB | 8.7 KB | +0 B | system |
| `/bin/iw` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 273.3 KB | 273.3 KB | +0 B | system |
| `/bin/kexec` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 708.8 KB | 708.8 KB | +0 B | system |
| `/bin/keyrepo_upgrade.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 772 B | 772 B | +0 B | system |
| `/bin/ktop_parser` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 33.0 KB | 33.0 KB | +0 B | system |
| `/bin/light_perf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 28.6 KB | 28.6 KB | +0 B | system |
| `/bin/linker64` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 MB | 1.5 MB | +0 B | system |
| `/bin/linux_stress.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 405 B | 405 B | +0 B | system |
| `/bin/linux_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 125 B | 125 B | +0 B | system |
| `/bin/lmkd` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 21.4 KB | 21.4 KB | +0 B | system |
| `/bin/log_config.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 KB | 1.0 KB | +0 B | system |
| `/bin/log_sz_limit` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.8 KB | 6.8 KB | +0 B | system |
| `/bin/logcat` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.0 KB | 5.0 KB | +0 B | system |
| `/bin/logd` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 178.0 KB | 178.0 KB | +0 B | system |
| `/bin/logwrapper` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 13.0 KB | 13.0 KB | +0 B | system |
| `/bin/lpddr4x_mr_read.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.7 KB | 3.7 KB | +0 B | system |
| `/bin/make_f2fs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 35.7 KB | 35.7 KB | +0 B | system |
| `/bin/makedumpfile` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.6 MB | 1.6 MB | +0 B | system |
| `/bin/memory_monitor` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 14.4 KB | 14.4 KB | +0 B | system |
| `/bin/metricdatatool` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 290.7 KB | 290.7 KB | +0 B | system |
| `/bin/misc_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.9 KB | 5.9 KB | +0 B | system |
| `/bin/mke2fs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 64.8 KB | 64.8 KB | +0 B | system |
| `/bin/mkexfatfs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 34.0 KB | 34.0 KB | +0 B | system |
| `/bin/mmc_stress_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 KB | 1.5 KB | +0 B | system |
| `/bin/modify_product_sn.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 854 B | 854 B | +0 B | system |
| `/bin/monkey-test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 45.6 KB | 45.6 KB | +0 B | system |
| `/bin/mount_block_ext4.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 KB | 1.5 KB | +0 B | system |
| `/bin/mpstat` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 750.2 KB | 750.2 KB | +0 B | system |
| `/bin/msg2dbus` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.1 MB | 3.1 MB | +0 B | system |
| `/bin/nn_server` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 94.1 KB | 94.1 KB | +0 B | system |
| `/bin/nvme-cli` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 789.8 KB | 789.8 KB | +0 B | system |
| `/bin/odin-output` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 71.4 KB | 71.4 KB | +0 B | system |
| `/bin/odindb-send` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.4 MB | 4.4 MB | +0 B | system |
| `/bin/ota.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 KB | 1.1 KB | +0 B | system |
| `/bin/pcie_suspend_resume_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.8 KB | 2.8 KB | +0 B | system |
| `/bin/perf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.3 MB | 8.3 MB | +0 B | system |
| `/bin/perfetto` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.0 KB | 5.0 KB | +0 B | system |
| `/bin/phocus` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.5 MB | 4.5 MB | +0 B | system |
| `/bin/phocusv1tool` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 715.3 KB | 715.3 KB | +0 B | system |
| `/bin/pidstat` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 867.0 KB | 867.0 KB | +0 B | system |
| `/bin/ping` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 67.6 KB | 67.6 KB | +0 B | system |
| `/bin/pinmux` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 94.8 KB | 94.8 KB | +0 B | system |
| `/bin/plt_amt` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 87.8 KB | 87.8 KB | +0 B | system |
| `/bin/plt_blackbox` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 578.7 KB | 578.7 KB | +0 B | system |
| `/bin/plt_config_dhcp.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 KB | 1.1 KB | +0 B | system |
| `/bin/plt_config_net_route.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.9 KB | 1.9 KB | +0 B | system |
| `/bin/plt_config_store` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 314.1 KB | 314.1 KB | +0 B | system |
| `/bin/plt_crashdump.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 13.6 KB | 13.6 KB | +0 B | system |
| `/bin/plt_eagle2_platform_config.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.7 KB | 9.7 KB | +0 B | system |
| `/bin/plt_ftpd` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 47.3 KB | 47.3 KB | +0 B | system |
| `/bin/plt_fulldump` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.1 KB | 8.1 KB | +0 B | system |
| `/bin/plt_fw_load` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.5 KB | 6.5 KB | +0 B | system |
| `/bin/plt_fw_verify` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.5 KB | 7.5 KB | +0 B | system |
| `/bin/plt_kmemleak` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 17.2 KB | 17.2 KB | +0 B | system |
| `/bin/plt_kmsg` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 14.5 KB | 14.5 KB | +0 B | system |
| `/bin/plt_mb_ctrl` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 20.1 KB | 20.1 KB | +0 B | system |
| `/bin/plt_media_server` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 159.2 KB | 159.2 KB | +0 B | system |
| `/bin/plt_ml` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.1 MB | 4.1 MB | +0 B | system |
| `/bin/plt_pinmux_check` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 14.7 KB | 14.7 KB | +0 B | system |
| `/bin/plt_protect_lru` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 23.8 KB | 23.8 KB | +0 B | system |
| `/bin/plt_sec` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 48.7 KB | 48.7 KB | +0 B | system |
| `/bin/plt_sn_ops.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 497 B | 497 B | +0 B | system |
| `/bin/plt_sys` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 1.2 MB | 1.2 MB | -8 B | system |
| `/bin/plt_tombstone.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.1 KB | 9.1 KB | +0 B | system |
| `/bin/plt_upgrade` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 28.6 KB | 28.6 KB | +0 B | system |
| `/bin/prodconfig-tool` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 361.0 KB | 361.0 KB | +0 B | system |
| `/bin/product_config.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.9 KB | 3.9 KB | +0 B | system |
| `/bin/product_info` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.2 KB | 4.2 KB | +0 B | system |
| `/bin/program_nodes.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.6 KB | 4.6 KB | +0 B | system |
| `/bin/pvinsmod.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 100 B | 100 B | +0 B | system |
| `/bin/ramdisk_k2.img` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.6 MB | 1.6 MB | +0 B | system |
| `/bin/reboot` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.1 KB | 6.1 KB | +0 B | system |
| `/bin/report-camera-service-restarted` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 369 B | 369 B | +0 B | system |
| `/bin/returnstatus_defines.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 825 B | 825 B | +0 B | system |
| `/bin/returnstatus_to_string.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 874 B | 874 B | +0 B | system |
| `/bin/ro_storage.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | system |
| `/bin/rpmb_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.3 KB | 3.3 KB | +0 B | system |
| `/bin/rtos_debug` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.4 KB | 7.4 KB | +0 B | system |
| `/bin/sadc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 813.2 KB | 813.2 KB | +0 B | system |
| `/bin/sadf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.4 MB | 1.4 MB | +0 B | system |
| `/bin/sar` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 953.5 KB | 953.5 KB | +0 B | system |
| `/bin/save_lk_log.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/bin/schd-dbg` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 67.6 KB | 67.6 KB | +0 B | system |
| `/bin/schedtool` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 186.0 KB | 186.0 KB | +0 B | system |
| `/bin/scp_log.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.4 KB | 4.4 KB | +0 B | system |
| `/bin/secilc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 320.8 KB | 320.8 KB | +0 B | system |
| `/bin/send_fw` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 32.1 KB | 32.1 KB | +0 B | system |
| `/bin/service` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 34.3 KB | 34.3 KB | +0 B | system |
| `/bin/servicemanager` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 15.4 KB | 15.4 KB | +0 B | system |
| `/bin/setup_usb.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.0 KB | 3.0 KB | +0 B | system |
| `/bin/sgdisk` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 147.5 KB | 147.5 KB | +0 B | system |
| `/bin/sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 297.0 KB | 297.0 KB | +0 B | system |
| `/bin/shunit2` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 39.0 KB | 39.0 KB | +0 B | system |
| `/bin/simple_app` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 278.2 KB | 278.2 KB | +0 B | system |
| `/bin/simpleperf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.3 MB | 3.3 MB | +0 B | system |
| `/bin/sload_f2fs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 138.8 KB | 138.8 KB | +0 B | system |
| `/bin/spi_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 KB | 1.1 KB | +0 B | system |
| `/bin/ss` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 63.2 KB | 63.2 KB | +0 B | system |
| `/bin/ss_dsp_manager` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 130.8 KB | 130.8 KB | +0 B | system |
| `/bin/start_blackbox_logs.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.8 KB | 2.8 KB | +0 B | system |
| `/bin/start_bt.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 548 B | 548 B | +0 B | system |
| `/bin/start_hbl_test_mode.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 655 B | 655 B | +0 B | system |
| `/bin/start_plt_system.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 597 B | 597 B | +0 B | system |
| `/bin/start_plt_system_k2.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 490 B | 490 B | +0 B | system |
| `/bin/start_touchtest.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 838 B | 838 B | +0 B | system |
| `/bin/start_wifi.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 860 B | 860 B | +0 B | system |
| `/bin/startup_perfetto.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | system |
| `/bin/storage_analysis_tool_usage_example.bat` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 270 B | 270 B | +0 B | system |
| `/bin/storage_io` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 16.9 KB | 16.9 KB | +0 B | system |
| `/bin/storage_tracing` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 13.0 KB | 13.0 KB | +0 B | system |
| `/bin/store-log-encrypted` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 20.5 KB | 20.5 KB | +0 B | system |
| `/bin/strace` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 MB | 1.0 MB | +0 B | system |
| `/bin/stress_dds_test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.3 KB | 9.3 KB | +0 B | system |
| `/bin/stress_test_mb_benchmark_local` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.4 KB | 24.4 KB | +0 B | system |
| `/bin/stress_test_mb_publish_local` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 16.7 KB | 16.7 KB | +0 B | system |
| `/bin/stress_test_osal_msgq` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.4 KB | 8.4 KB | +0 B | system |
| `/bin/sync_time.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 496 B | 496 B | +0 B | system |
| `/bin/sys_perf_bandwidth.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.2 KB | 9.2 KB | +0 B | system |
| `/bin/sys_perf_monitor.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.4 KB | 9.4 KB | +0 B | system |
| `/bin/sysmode_client` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 22.5 KB | 22.5 KB | +0 B | system |
| `/bin/sysmode_rtc_wakelock.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.9 KB | 3.9 KB | +0 B | system |
| `/bin/sysmode_test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 17.0 KB | 17.0 KB | +0 B | system |
| `/bin/system_suspend_resume.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 341 B | 341 B | +0 B | system |
| `/bin/system_suspend_rtc_resume.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.9 KB | 2.9 KB | +0 B | system |
| `/bin/tcpdump` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 MB | 1.2 MB | +0 B | system |
| `/bin/tee-supplicant` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 36.5 KB | 36.5 KB | +0 B | system |
| `/bin/temperature_get_soc.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 KB | 1.1 KB | +0 B | system |
| `/bin/test_accelerometer_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 KB | 1.1 KB | +0 B | system |
| `/bin/test_ael_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 768 B | 768 B | +0 B | system |
| `/bin/test_af_mf_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 874 B | 874 B | +0 B | system |
| `/bin/test_afd_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 711 B | 711 B | +0 B | system |
| `/bin/test_audio` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 36.4 KB | 36.4 KB | +0 B | system |
| `/bin/test_audio_client` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 35.1 KB | 35.1 KB | +0 B | system |
| `/bin/test_audio_codec_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 KB | 1.2 KB | +0 B | system |
| `/bin/test_audio_pa_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 740 B | 740 B | +0 B | system |
| `/bin/test_back_thumbwheel_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 920 B | 920 B | +0 B | system |
| `/bin/test_back_thumbwheel_press_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 782 B | 782 B | +0 B | system |
| `/bin/test_battery_charger_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 736 B | 736 B | +0 B | system |
| `/bin/test_battery_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 735 B | 735 B | +0 B | system |
| `/bin/test_bb_all` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 MB | 1.1 MB | +0 B | system |
| `/bin/test_bt_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 984 B | 984 B | +0 B | system |
| `/bin/test_bulk_xfer.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.4 KB | 1.4 KB | +0 B | system |
| `/bin/test_button_backlight_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 KB | 1.0 KB | +0 B | system |
| `/bin/test_cam` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 113.5 KB | 113.5 KB | +0 B | system |
| `/bin/test_cfexpress_card_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 622 B | 622 B | +0 B | system |
| `/bin/test_check_battery_level.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 841 B | 841 B | +0 B | system |
| `/bin/test_check_cpld_version.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.0 KB | 2.0 KB | +0 B | system |
| `/bin/test_check_ibis_calib_status.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.4 KB | 1.4 KB | +0 B | system |
| `/bin/test_check_versions.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/bin/test_cnn` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 30.8 KB | 30.8 KB | +0 B | system |
| `/bin/test_common.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.9 KB | 9.9 KB | +0 B | system |
| `/bin/test_common_disk.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | system |
| `/bin/test_connect_bt.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 390 B | 390 B | +0 B | system |
| `/bin/test_dcam_camera_entrance.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 35.7 KB | 35.7 KB | +0 B | system |
| `/bin/test_dcam_cht.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 KB | 1.0 KB | +0 B | system |
| `/bin/test_dcam_cst.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 919 B | 919 B | +0 B | system |
| `/bin/test_dcam_cst_local.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 844 B | 844 B | +0 B | system |
| `/bin/test_dcam_fct.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 198 B | 198 B | +0 B | system |
| `/bin/test_dcam_imx861_hb_exmcu_sensor_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 723 B | 723 B | +0 B | system |
| `/bin/test_dcam_ppt.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 869 B | 869 B | +0 B | system |
| `/bin/test_ddr_e2.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.5 KB | 6.5 KB | +0 B | system |
| `/bin/test_ddr_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 695 B | 695 B | +0 B | system |
| `/bin/test_dds_env` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 997.2 KB | 997.2 KB | +0 B | system |
| `/bin/test_demux` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 34.8 KB | 34.8 KB | +0 B | system |
| `/bin/test_disp` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 544.4 KB | 544.4 KB | +0 B | system |
| `/bin/test_display1_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 899 B | 899 B | +0 B | system |
| `/bin/test_display2_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 899 B | 899 B | +0 B | system |
| `/bin/test_display3_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 899 B | 899 B | +0 B | system |
| `/bin/test_display4_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 899 B | 899 B | +0 B | system |
| `/bin/test_display_led_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/bin/test_display_temp_sensor_function.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 KB | 1.5 KB | +0 B | system |
| `/bin/test_display_temp_sensor_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1,011 B | 1,011 B | +0 B | system |
| `/bin/test_display_tilt_function.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 KB | 1.1 KB | +0 B | system |
| `/bin/test_dsp` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 488.4 KB | 488.4 KB | +0 B | system |
| `/bin/test_dsp2` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 18.4 KB | 18.4 KB | +0 B | system |
| `/bin/test_duss_vibrator` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.1 KB | 6.1 KB | +0 B | system |
| `/bin/test_ec1706_aperture_control.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.8 KB | 3.8 KB | +0 B | system |
| `/bin/test_ec1706_basic_exposure.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.1 KB | 2.1 KB | +0 B | system |
| `/bin/test_ec1706_basic_liveview.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 KB | 1.5 KB | +0 B | system |
| `/bin/test_ec1706_collect_logs.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.5 KB | 5.5 KB | +0 B | system |
| `/bin/test_ec1706_collect_logs_nightly.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.2 KB | 5.2 KB | +0 B | system |
| `/bin/test_ec1706_common.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 10.6 KB | 10.6 KB | +0 B | system |
| `/bin/test_ec1706_f2f.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 13.3 KB | 13.3 KB | +0 B | system |
| `/bin/test_ec1706_frame_dump.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.2 KB | 6.2 KB | +0 B | system |
| `/bin/test_ec1706_interval_exposure.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.2 KB | 4.2 KB | +0 B | system |
| `/bin/test_ec1706_long_exposure.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.0 KB | 3.0 KB | +0 B | system |
| `/bin/test_ec1706_mf_zoom.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.7 KB | 5.7 KB | +0 B | system |
| `/bin/test_ec1706_raw_playback.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.3 KB | 3.3 KB | +0 B | system |
| `/bin/test_ec1706_reset_all_settings.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.6 KB | 1.6 KB | +0 B | system |
| `/bin/test_ec1706_rtc_offset.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 KB | 1.5 KB | +0 B | system |
| `/bin/test_ec1706_temp_sensors.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.2 KB | 4.2 KB | +0 B | system |
| `/bin/test_ec2107_bifrost_attach.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.6 KB | 1.6 KB | +0 B | system |
| `/bin/test_ec2107_bifrost_detach.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 KB | 1.5 KB | +0 B | system |
| `/bin/test_ec2107_bifrost_upgrade.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.8 KB | 5.8 KB | +0 B | system |
| `/bin/test_ec2107_suspend_resume_on_spi_irq.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.4 KB | 4.4 KB | +0 B | system |
| `/bin/test_ec2107_vcamera_expose.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 KB | 1.5 KB | +0 B | system |
| `/bin/test_eld_ports.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.6 KB | 9.6 KB | +0 B | system |
| `/bin/test_enter_testing_state.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 860 B | 860 B | +0 B | system |
| `/bin/test_evf_configuration.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 802 B | 802 B | +0 B | system |
| `/bin/test_evf_diopter_function.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 KB | 1.2 KB | +0 B | system |
| `/bin/test_evf_function.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.0 KB | 2.0 KB | +0 B | system |
| `/bin/test_evf_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 990 B | 990 B | +0 B | system |
| `/bin/test_evf_optics_function.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.9 KB | 1.9 KB | +0 B | system |
| `/bin/test_exit_testing_state.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 732 B | 732 B | +0 B | system |
| `/bin/test_exmcu_ael_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 878 B | 878 B | +0 B | system |
| `/bin/test_exmcu_afd_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 878 B | 878 B | +0 B | system |
| `/bin/test_exmcu_back_middle_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 955 B | 955 B | +0 B | system |
| `/bin/test_exmcu_back_thumbwheel_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 704 B | 704 B | +0 B | system |
| `/bin/test_exmcu_back_thumbwheel_press_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 702 B | 702 B | +0 B | system |
| `/bin/test_exmcu_cable_release_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 904 B | 904 B | +0 B | system |
| `/bin/test_exmcu_expose_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 883 B | 883 B | +0 B | system |
| `/bin/test_exmcu_focusmode_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 890 B | 890 B | +0 B | system |
| `/bin/test_exmcu_front_thumbwheel_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 706 B | 706 B | +0 B | system |
| `/bin/test_exmcu_front_thumbwheel_press_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 892 B | 892 B | +0 B | system |
| `/bin/test_exmcu_ibis_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 722 B | 722 B | +0 B | system |
| `/bin/test_exmcu_iso_wb_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 699 B | 699 B | +0 B | system |
| `/bin/test_exmcu_joystick_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 KB | 1.1 KB | +0 B | system |
| `/bin/test_exmcu_m_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 690 B | 690 B | +0 B | system |
| `/bin/test_exmcu_power_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 881 B | 881 B | +0 B | system |
| `/bin/test_exposure_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 KB | 1.0 KB | +0 B | system |
| `/bin/test_fill_light_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.6 KB | 2.6 KB | +0 B | system |
| `/bin/test_fill_light_reliability.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.2 KB | 3.2 KB | +0 B | system |
| `/bin/test_flash_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 KB | 1.1 KB | +0 B | system |
| `/bin/test_flashin_flashout_elx_ports.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.2 KB | 2.2 KB | +0 B | system |
| `/bin/test_format_ssd.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 688 B | 688 B | +0 B | system |
| `/bin/test_front_thumbwheel_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 929 B | 929 B | +0 B | system |
| `/bin/test_get_serial.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 901 B | 901 B | +0 B | system |
| `/bin/test_gimbal_lock_aging.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.8 KB | 4.8 KB | +0 B | system |
| `/bin/test_gl_composing_1080p` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.7 KB | 7.7 KB | +0 B | system |
| `/bin/test_gpt_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 697 B | 697 B | +0 B | system |
| `/bin/test_gpu` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.1 MB | 7.1 MB | +0 B | system |
| `/bin/test_grip_down_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 729 B | 729 B | +0 B | system |
| `/bin/test_grip_up_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 727 B | 727 B | +0 B | system |
| `/bin/test_hal_mem` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 11.3 KB | 11.3 KB | +0 B | system |
| `/bin/test_hal_storage` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 13.6 KB | 13.6 KB | +0 B | system |
| `/bin/test_haptic_motor_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 945 B | 945 B | +0 B | system |
| `/bin/test_hb722_af_modes.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.2 KB | 2.2 KB | +0 B | system |
| `/bin/test_heifdec` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 32.8 KB | 32.8 KB | +8 B | system |
| `/bin/test_heifenc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 25.8 KB | 25.8 KB | +0 B | system |
| `/bin/test_hevc2heif` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 23.5 KB | 23.5 KB | -8 B | system |
| `/bin/test_i2c` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.3 KB | 9.3 KB | +0 B | system |
| `/bin/test_idec` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 17.8 KB | 17.8 KB | +0 B | system |
| `/bin/test_ienc_e2` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 22.0 KB | 22.0 KB | +0 B | system |
| `/bin/test_imu_fpc_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 KB | 1.2 KB | +0 B | system |
| `/bin/test_iso_wb_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 715 B | 715 B | +0 B | system |
| `/bin/test_jlsdec` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 21.8 KB | 21.8 KB | +0 B | system |
| `/bin/test_jlsenc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 50.4 KB | 50.4 KB | +0 B | system |
| `/bin/test_joystick_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 978 B | 978 B | +0 B | system |
| `/bin/test_lcd_backlight_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 794 B | 794 B | +0 B | system |
| `/bin/test_lcd_module_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 755 B | 755 B | +0 B | system |
| `/bin/test_lens_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.2 KB | 2.2 KB | +0 B | system |
| `/bin/test_light_sensor_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 940 B | 940 B | +0 B | system |
| `/bin/test_m_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 808 B | 808 B | +0 B | system |
| `/bin/test_mem` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 25.5 KB | 25.5 KB | +0 B | system |
| `/bin/test_mfi_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.7 KB | 1.7 KB | +0 B | system |
| `/bin/test_mic_function.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/bin/test_mipi_lvds_bridge_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.4 KB | 1.4 KB | +0 B | system |
| `/bin/test_msdec` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 43.9 KB | 43.9 KB | +0 B | system |
| `/bin/test_msenc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 60.2 KB | 60.2 KB | +0 B | system |
| `/bin/test_mux` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 223.9 KB | 223.9 KB | -40 B | system |
| `/bin/test_pldec` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.8 KB | 12.8 KB | +0 B | system |
| `/bin/test_plenc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 31.7 KB | 31.7 KB | +0 B | system |
| `/bin/test_power_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 724 B | 724 B | +0 B | system |
| `/bin/test_proximity_function.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.3 KB | 2.3 KB | +0 B | system |
| `/bin/test_proximity_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 960 B | 960 B | +0 B | system |
| `/bin/test_read_rear_panel_sn.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 724 B | 724 B | +0 B | system |
| `/bin/test_rear_panel_init.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 736 B | 736 B | +0 B | system |
| `/bin/test_recalibration.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | system |
| `/bin/test_release_cord_plug_detect.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.7 KB | 1.7 KB | +0 B | system |
| `/bin/test_releasebar_calibrate_start.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 751 B | 751 B | +0 B | system |
| `/bin/test_releasebar_calibrate_stop.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 749 B | 749 B | +0 B | system |
| `/bin/test_releasebar_function.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.8 KB | 4.8 KB | +0 B | system |
| `/bin/test_remux` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 45.5 KB | 45.5 KB | +0 B | system |
| `/bin/test_rtc_charge_voltage.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.4 KB | 1.4 KB | +0 B | system |
| `/bin/test_rtc_function.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/bin/test_runner` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.5 KB | 4.5 KB | +0 B | system |
| `/bin/test_sensor_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/bin/test_sensor_vrm.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/bin/test_set_serial.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | system |
| `/bin/test_sgbm` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 35.3 KB | 35.3 KB | +0 B | system |
| `/bin/test_speaker_function.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 KB | 1.0 KB | +0 B | system |
| `/bin/test_spectral_sensor_function.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.9 KB | 4.9 KB | +0 B | system |
| `/bin/test_spectral_sensor_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 729 B | 729 B | +0 B | system |
| `/bin/test_spi` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 15.3 KB | 15.3 KB | +0 B | system |
| `/bin/test_spk_function.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/bin/test_spk_mic_stop.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 947 B | 947 B | +0 B | system |
| `/bin/test_ssd_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 622 B | 622 B | +0 B | system |
| `/bin/test_stepper_motor_ctrl_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.7 KB | 1.7 KB | +0 B | system |
| `/bin/test_stop_down_button_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 729 B | 729 B | +0 B | system |
| `/bin/test_system_suspend_resume.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.7 KB | 4.7 KB | +0 B | system |
| `/bin/test_temp_sensor_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 760 B | 760 B | +0 B | system |
| `/bin/test_tof_dump_af_stats.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.6 KB | 3.6 KB | +0 B | system |
| `/bin/test_tof_dump_af_stats_only.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.9 KB | 3.9 KB | +0 B | system |
| `/bin/test_tof_extri_functions.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.0 KB | 4.0 KB | +0 B | system |
| `/bin/test_tof_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.9 KB | 1.9 KB | +0 B | system |
| `/bin/test_tof_offline.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/bin/test_tof_offline_calib.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/bin/test_tof_offline_functions.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 KB | 1.5 KB | +0 B | system |
| `/bin/test_tof_offset.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.1 KB | 3.1 KB | +0 B | system |
| `/bin/test_top_lcd_function.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.3 KB | 2.3 KB | +0 B | system |
| `/bin/test_touch_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 KB | 1.1 KB | +0 B | system |
| `/bin/test_usb_device_enumeration.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.2 KB | 7.2 KB | +0 B | system |
| `/bin/test_usb_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 746 B | 746 B | +0 B | system |
| `/bin/test_vcr` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.2 KB | 24.2 KB | +0 B | system |
| `/bin/test_vdec` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 34.3 KB | 34.3 KB | +0 B | system |
| `/bin/test_venc_e2` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 55.4 KB | 55.4 KB | +0 B | system |
| `/bin/test_wifi_bt_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 991 B | 991 B | +0 B | system |
| `/bin/test_wifi_link.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.7 KB | 1.7 KB | +0 B | system |
| `/bin/tinycap` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.8 KB | 8.8 KB | +0 B | system |
| `/bin/tinymix` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.1 KB | 12.1 KB | +0 B | system |
| `/bin/tinypcminfo` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.4 KB | 7.4 KB | +0 B | system |
| `/bin/tinyplay` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 11.0 KB | 11.0 KB | +0 B | system |
| `/bin/tombstoned` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 144.3 KB | 144.3 KB | +0 B | system |
| `/bin/toolbox` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 96.4 KB | 96.4 KB | +0 B | system |
| `/bin/toybox` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 387.1 KB | 387.1 KB | +0 B | system |
| `/bin/trace-cmd` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.6 MB | 1.6 MB | +0 B | system |
| `/bin/trace_mmc.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 739 B | 739 B | +0 B | system |
| `/bin/trace_processor_shell_strip` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.7 MB | 9.7 MB | +0 B | system |
| `/bin/traced` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.9 KB | 4.9 KB | +0 B | system |
| `/bin/traced_probes` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.9 KB | 4.9 KB | +0 B | system |
| `/bin/tree` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 63.3 KB | 63.3 KB | +0 B | system |
| `/bin/trigger_perfetto` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.0 KB | 5.0 KB | +0 B | system |
| `/bin/uart_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 KB | 1.2 KB | +0 B | system |
| `/bin/ufs_rpmb_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.0 KB | 3.0 KB | +0 B | system |
| `/bin/unrd` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.9 KB | 12.9 KB | +0 B | system |
| `/bin/upgrade_peripheral.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.8 KB | 3.8 KB | +0 B | system |
| `/bin/usb_bulk_ptp` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.1 KB | 6.1 KB | +0 B | system |
| `/bin/usb_bulk_raw` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.6 KB | 6.6 KB | +0 B | system |
| `/bin/usb_bulk_raw_1ep` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.5 KB | 6.5 KB | +0 B | system |
| `/bin/usb_bulk_raw_4ep` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.7 KB | 6.7 KB | +0 B | system |
| `/bin/usb_bulk_raw_hbl` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.9 KB | 9.9 KB | +0 B | system |
| `/bin/usb_bulk_xfer_test_v2` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 17.4 KB | 17.4 KB | +0 B | system |
| `/bin/usb_hub_check.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 806 B | 806 B | +0 B | system |
| `/bin/usb_hub_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 KB | 1.5 KB | +0 B | system |
| `/bin/usbtop` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 407.4 KB | 407.4 KB | +0 B | system |
| `/bin/v1_memleak_test` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 223.1 KB | 223.1 KB | +0 B | system |
| `/bin/vmtouch` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 25.1 KB | 25.1 KB | +0 B | system |
| `/bin/vold` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 452.7 KB | 452.7 KB | +0 B | system |
| `/bin/vold_prepare_subdirs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 27.2 KB | 27.2 KB | +0 B | system |
| `/bin/vold_test.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.2 KB | 4.2 KB | +0 B | system |
| `/bin/wait_for_keymaster` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 21.3 KB | 21.3 KB | +0 B | system |
| `/bin/weston` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.4 KB | 8.4 KB | +0 B | system |
| `/bin/wifi_bt_bss_mgmt.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 33.3 KB | 33.3 KB | +0 B | system |
| `/bin/wifi_certification.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.2 KB | 2.2 KB | +0 B | system |
| `/bin/wifi_download_opt.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.4 KB | 1.4 KB | +0 B | system |
| `/bin/wifi_pingtest.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 424 B | 424 B | +0 B | system |
| `/bin/wifi_test_start.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 182 B | 182 B | +0 B | system |
| `/bin/wifi_user_config.sh` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.5 KB | 3.5 KB | +0 B | system |
| `/bin/wl` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.4 MB | 5.4 MB | +0 B | system |
| `/bin/wmstool` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 MB | 1.2 MB | +0 B | system |
| `/bin/x2bursttest` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 14.2 KB | 14.2 KB | +0 B | system |
| `/bin/x2exmcuinput` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 10.2 KB | 10.2 KB | +0 B | system |
| `/bin/x2lenstest` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 42.3 KB | 42.3 KB | +0 B | system |
| `/bin/x2loopback` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 10.3 KB | 10.3 KB | +0 B | system |
| `/bin/x2pingpong` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 11.0 KB | 11.0 KB | +0 B | system |
| `/bin/x2pingrecv` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.7 KB | 9.7 KB | +0 B | system |
| `/build.prop` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 1.8 KB | 1.8 KB | +0 B | system/vendor |
| `/compatibility_matrix.xml` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 99.7 KB | 99.7 KB | +0 B | system |
| `/default.prop` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 335 B | 335 B | +0 B | vendor |
| `/etc/80percent.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.0 KB | 12.0 KB | +0 B | system |
| `/etc/NOTICE.xml.gz` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 90.4 KB | 90.4 KB | +0 B | system/vendor |
| `/etc/VERSION` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 9 B | 9 B | +0 B | system |
| `/etc/aaa/ae/ae_ads6401.json` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 63.9 KB | 63.9 KB | +0 B | system |
| `/etc/aaa/ae/ae_imx861.json` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 110.0 KB | 110.0 KB | +0 B | system |
| `/etc/aaa/ae_ads6401.bin` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 8.0 KB | 8.0 KB | +0 B | system |
| `/etc/aaa/ae_config.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 59.4 KB | 59.4 KB | +0 B | system |
| `/etc/aaa/ae_imx861.bin` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 16.1 KB | 16.2 KB | +4 B | system |
| `/etc/aaa/af/af_ads6401.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/etc/aaa/af/af_imx861.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 492.7 KB | 492.7 KB | +0 B | system |
| `/etc/aaa/af_ads6401.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 116 B | 116 B | +0 B | system |
| `/etc/aaa/af_config.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 144.0 KB | 144.0 KB | +0 B | system |
| `/etc/aaa/af_imx861.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 106.0 KB | 106.0 KB | +0 B | system |
| `/etc/aaa/awb/awb_ads6401.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 108.0 KB | 108.0 KB | +0 B | system |
| `/etc/aaa/awb/awb_imx861.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 368.0 KB | 368.0 KB | +0 B | system |
| `/etc/aaa/awb_ads6401.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 15.8 KB | 15.8 KB | +0 B | system |
| `/etc/aaa/awb_config.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 59.0 KB | 59.0 KB | +0 B | system |
| `/etc/aaa/awb_imx861.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 65.2 KB | 65.2 KB | +0 B | system |
| `/etc/aaa/dcam_aaa.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 735 B | 735 B | +0 B | system |
| `/etc/ac_config.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.2 KB | 3.2 KB | +0 B | system |
| `/etc/adapsdepthsettings.xml` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 KB | 1.1 KB | +0 B | system |
| `/etc/adj/adj_config.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 544 B | 544 B | +0 B | system |
| `/etc/adj/cap31_fast_preview_rltm_param_imx861bqr.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 172.1 KB | 172.1 KB | +0 B | system |
| `/etc/adj/cap31_rltm_param_imx861bqr.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 173.0 KB | 173.0 KB | +0 B | system |
| `/etc/adj/grain_param_imx861bqr.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.6 KB | 12.6 KB | +0 B | system |
| `/etc/ads6401_hb722.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.4 KB | 3.4 KB | +0 B | system |
| `/etc/ads6401_hb722.sp` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 KB | 1.2 KB | +0 B | system |
| `/etc/ads6401_sensor_link_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 640 B | 640 B | +0 B | system |
| `/etc/ads6401_sensor_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 601 B | 601 B | +0 B | system |
| `/etc/ahead_sys_perf.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 364 B | 364 B | +0 B | system |
| `/etc/ai_cap3/ai_cap3_default_module_params.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 26.1 KB | 26.1 KB | +0 B | system |
| `/etc/audio.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.1 KB | 2.1 KB | +0 B | system |
| `/etc/audio_insmod_tab` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 636 B | 636 B | +0 B | system |
| `/etc/auto_analysis_desc.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.0 KB | 3.0 KB | +0 B | system |
| `/etc/blackbox.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.9 KB | 1.9 KB | +0 B | system |
| `/etc/boottime.cfg` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 392 B | 392 B | +0 B | vendor |
| `/etc/cam_debrand_enforce.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 19 B | 19 B | +0 B | system |
| `/etc/cam_log_format.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.7 KB | 1.7 KB | +0 B | system |
| `/etc/cam_log_strategy.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.0 KB | 3.0 KB | +0 B | system |
| `/etc/cam_stream.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.3 KB | 3.3 KB | +0 B | system |
| `/etc/cgroups.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 373 B | 373 B | +0 B | system |
| `/etc/cht_cases.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 748 B | 748 B | +0 B | system |
| `/etc/dbus.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | system |
| `/etc/dcam_camera.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.8 KB | 2.8 KB | +0 B | system |
| `/etc/dcam_camera.tsf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 967 B | 967 B | +0 B | system |
| `/etc/dcam_camera_codec_bps.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.7 KB | 9.7 KB | +0 B | system |
| `/etc/dds.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1,007 B | 1,007 B | +0 B | system |
| `/etc/device_table.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 849 B | 849 B | +0 B | system |
| `/etc/dispalgo/ab_evf.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 80.6 KB | 80.6 KB | +0 B | system |
| `/etc/dispalgo/ab_evf_pb.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 80.6 KB | 80.6 KB | +0 B | system |
| `/etc/dispalgo/ab_mp.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 71.0 KB | 71.0 KB | +0 B | system |
| `/etc/dispalgo/ab_mp_pb.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 71.0 KB | 71.0 KB | +0 B | system |
| `/etc/dispalgo/cm_evf_lv_sdr_fastpre.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.0 KB | 24.0 KB | +0 B | system |
| `/etc/dispalgo/cm_evf_lv_sdr_fastpre.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 339 B | 339 B | +0 B | system |
| `/etc/dispalgo/cm_evf_lv_ui.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.0 KB | 24.0 KB | +0 B | system |
| `/etc/dispalgo/cm_evf_lv_ui.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 332 B | 332 B | +0 B | system |
| `/etc/dispalgo/cm_evf_pb_fastpre.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 120.0 KB | 120.0 KB | +0 B | system |
| `/etc/dispalgo/cm_evf_pb_fastpre.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 352 B | 352 B | +0 B | system |
| `/etc/dispalgo/cm_evf_pb_hdr.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 643.1 KB | 643.1 KB | +0 B | system |
| `/etc/dispalgo/cm_evf_pb_hdr.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 348 B | 348 B | +0 B | system |
| `/etc/dispalgo/cm_evf_pb_hdr_thumb.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 643.1 KB | 643.1 KB | +0 B | system |
| `/etc/dispalgo/cm_evf_pb_hdr_thumb.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 354 B | 354 B | +0 B | system |
| `/etc/dispalgo/cm_evf_pb_sdr.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 643.1 KB | 643.1 KB | +0 B | system |
| `/etc/dispalgo/cm_evf_pb_sdr.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 333 B | 333 B | +0 B | system |
| `/etc/dispalgo/cm_evf_pb_ui.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 120.0 KB | 120.0 KB | +0 B | system |
| `/etc/dispalgo/cm_evf_pb_ui.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 347 B | 347 B | +0 B | system |
| `/etc/dispalgo/cm_mp_lv_sdr_fastpre.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.0 KB | 24.0 KB | +0 B | system |
| `/etc/dispalgo/cm_mp_lv_sdr_fastpre.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 338 B | 338 B | +0 B | system |
| `/etc/dispalgo/cm_mp_lv_ui.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 144.0 KB | 144.0 KB | +0 B | system |
| `/etc/dispalgo/cm_mp_lv_ui.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 352 B | 352 B | +0 B | system |
| `/etc/dispalgo/cm_mp_pb_fastpre.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 144.0 KB | 144.0 KB | +0 B | system |
| `/etc/dispalgo/cm_mp_pb_fastpre.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 357 B | 357 B | +0 B | system |
| `/etc/dispalgo/cm_mp_pb_hdr.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 771.8 KB | 771.8 KB | +0 B | system |
| `/etc/dispalgo/cm_mp_pb_hdr.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 353 B | 353 B | +0 B | system |
| `/etc/dispalgo/cm_mp_pb_hdr_thumb.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 771.8 KB | 771.8 KB | +0 B | system |
| `/etc/dispalgo/cm_mp_pb_hdr_thumb.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 359 B | 359 B | +0 B | system |
| `/etc/dispalgo/cm_mp_pb_sdr.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 771.8 KB | 771.8 KB | +0 B | system |
| `/etc/dispalgo/cm_mp_pb_sdr.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 353 B | 353 B | +0 B | system |
| `/etc/dispalgo/cm_mp_pb_ui.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 144.0 KB | 144.0 KB | +0 B | system |
| `/etc/dispalgo/cm_mp_pb_ui.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 352 B | 352 B | +0 B | system |
| `/etc/dnsmasq_wlan0.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 KB | 1.1 KB | +0 B | system |
| `/etc/dspf/json/dspf_icc_chnl_cfg.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.0 KB | 4.0 KB | +0 B | system |
| `/etc/et_product_whitelist.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.7 KB | 3.7 KB | +0 B | system |
| `/etc/event-log-tags` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.0 KB | 4.0 KB | +0 B | system |
| `/etc/fbuf_test.txt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 48 B | 48 B | +0 B | system |
| `/etc/file_contexts` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 32.9 KB | 32.9 KB | +0 B | vendor |
| `/etc/firmware/LMSAV2.4.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 700.0 KB | 700.0 KB | +0 B | system |
| `/etc/firmware/aw87519_drcv.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 42 B | 42 B | +0 B | system |
| `/etc/firmware/aw87519_hvload.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 42 B | 42 B | +0 B | system |
| `/etc/firmware/aw87519_kspk.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 42 B | 42 B | +0 B | system |
| `/etc/firmware/aw88166_acf.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 72.1 KB | 72.1 KB | +0 B | system |
| `/etc/firmware/aw8896_cfg.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 124 B | 124 B | +0 B | system |
| `/etc/firmware/aw8896_fw_d.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 368 B | 368 B | +0 B | system |
| `/etc/firmware/aw8896_fw_e.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 412 B | 412 B | +0 B | system |
| `/etc/firmware/aw8896_reg.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 76 B | 76 B | +0 B | system |
| `/etc/firmware/exMCU_hb722.cont` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 1.8 MB | 1.8 MB | +0 B | system |
| `/etc/firmware/exMCUloader.cont` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 14.8 KB | 14.8 KB | +0 B | system |
| `/etc/firmware/hb722_charger.cont` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 167.1 KB | 167.1 KB | +0 B | system |
| `/etc/firmware/json_database.tar.gz` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 16.5 MB | 16.5 MB | -22.8 KB | system |
| `/etc/firmware/regulatory.db` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.4 KB | 4.4 KB | +0 B | system |
| `/etc/firmware/regulatory.db.p7s` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 KB | 1.2 KB | +0 B | system |
| `/etc/firmware/rgx.fw.24.66.54.204` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 204.0 KB | 204.0 KB | +0 B | system |
| `/etc/firmware/rgx.sh.24.66.54.204` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 162.1 KB | 162.1 KB | +0 B | system |
| `/etc/fstab.eagle2` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 KB | 1.5 KB | +0 B | vendor |
| `/etc/hb_exmcu_sensor_link_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 427 B | 427 B | +0 B | system |
| `/etc/hb_exmcu_sensor_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.6 KB | 2.6 KB | +0 B | system |
| `/etc/hbl_cst_cases.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 42.5 KB | 42.5 KB | +0 B | system |
| `/etc/hlg_display_lut_10bit.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.0 KB | 24.0 KB | +0 B | system |
| `/etc/hostapd.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 320 B | 320 B | +0 B | system |
| `/etc/hosts` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 56 B | 56 B | +0 B | system |
| `/etc/imx861_sensor_evaluate.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | system |
| `/etc/imx861_sensor_link_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 465 B | 465 B | +0 B | system |
| `/etc/imx861_sensor_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.6 KB | 1.6 KB | +0 B | system |
| `/etc/imx861bqr_hb722.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 135.9 KB | 135.9 KB | +0 B | system |
| `/etc/imx861bqr_hb722.sp` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 142.1 KB | 142.1 KB | +0 B | system |
| `/etc/init/cam_log_dump.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 191 B | 191 B | +0 B | system |
| `/etc/init/camera-gui.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.4 KB | 1.4 KB | +0 B | system |
| `/etc/init/camera-service.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 202 B | 202 B | +0 B | system |
| `/etc/init/camera-storage.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 136 B | 136 B | +0 B | system |
| `/etc/init/camera-system.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 639 B | 639 B | +0 B | system |
| `/etc/init/camera-test.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 118 B | 118 B | +0 B | system |
| `/etc/init/camera-upgrade.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 157 B | 157 B | +0 B | system |
| `/etc/init/dbus.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 235 B | 235 B | +0 B | system |
| `/etc/init/hbl_audio.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 202 B | 202 B | +0 B | system |
| `/etc/init/init.coredump.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 605 B | 605 B | +0 B | system |
| `/etc/init/init.eagle2.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.6 KB | 1.6 KB | +0 B | system |
| `/etc/init/init.eagle2.usb.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.6 KB | 7.6 KB | +0 B | system |
| `/etc/init/init.log.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 770 B | 770 B | +0 B | system |
| `/etc/init/init.services.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.2 KB | 5.2 KB | +0 B | system |
| `/etc/init/irisdbgd.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 291 B | 291 B | +0 B | system |
| `/etc/init/lmkd.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 183 B | 183 B | +0 B | system |
| `/etc/init/logd.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 596 B | 596 B | +0 B | system |
| `/etc/init/logtagd.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 291 B | 291 B | +0 B | system |
| `/etc/init/msg2dbus.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 165 B | 165 B | +0 B | system |
| `/etc/init/phocus.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 108 B | 108 B | +0 B | system |
| `/etc/init/plt_amt.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 190 B | 190 B | +0 B | system |
| `/etc/init/plt_blackbox.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 461 B | 461 B | +0 B | system |
| `/etc/init/plt_ftpd.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 196 B | 196 B | +0 B | system |
| `/etc/init/plt_media_server.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 228 B | 228 B | +0 B | system |
| `/etc/init/plt_sec.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 190 B | 190 B | +0 B | system |
| `/etc/init/plt_system.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 196 B | 196 B | +0 B | system |
| `/etc/init/plt_upgrade.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 252 B | 252 B | +0 B | system |
| `/etc/init/pltconfigstore.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 226 B | 226 B | +0 B | system |
| `/etc/init/report-camera-service-restarted.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 123 B | 123 B | +0 B | system |
| `/etc/init/servicemanager.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 520 B | 520 B | +0 B | system |
| `/etc/init/test-mode.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 188 B | 188 B | +0 B | system |
| `/etc/init/tombstoned.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 399 B | 399 B | +0 B | system |
| `/etc/init/traced.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 91 B | 91 B | +0 B | system |
| `/etc/init/traced_probes.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 105 B | 105 B | +0 B | system |
| `/etc/init/vold.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 360 B | 360 B | +0 B | system |
| `/etc/init/wait_for_keymaster.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 127 B | 127 B | +0 B | system |
| `/etc/init/weston.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 262 B | 262 B | +0 B | system |
| `/etc/inparm/inParm1.txt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | vendor |
| `/etc/inparm/inParm2.txt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | vendor |
| `/etc/inparm/inParm3.txt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | vendor |
| `/etc/inparm/inParm4.txt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | vendor |
| `/etc/inparm/inParm5.txt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | vendor |
| `/etc/inparm/inParm6.txt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | vendor |
| `/etc/inparm/mcf.txt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 820 B | 820 B | +0 B | vendor |
| `/etc/inparm/mcfCheck.txt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 225 B | 225 B | +0 B | vendor |
| `/etc/inparm/pxlw_iris6.mcf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 106 B | 106 B | +0 B | vendor |
| `/etc/ip_regs.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 981 B | 981 B | +0 B | system |
| `/etc/iq/hb722_ads6401_config.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 17.2 KB | 17.2 KB | +0 B | system |
| `/etc/iq/hb722_config.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.0 MB | 8.0 MB | +0 B | system |
| `/etc/iq/rcam.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 487 B | 487 B | +0 B | system |
| `/etc/lensdb/basedata.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 800 B | 800 B | +0 B | system |
| `/etc/lensdb/breathing.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 710 B | 710 B | +0 B | system |
| `/etc/lensdb/distortion.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 986 B | 986 B | +0 B | system |
| `/etc/lensdb/focuserror.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 738 B | 738 B | +0 B | system |
| `/etc/lensdb/lateralcolor.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 KB | 1.1 KB | +0 B | system |
| `/etc/lensdb/lens.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 KB | 1.5 KB | +0 B | system |
| `/etc/lensdb/opticaldata.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 988 B | 988 B | +0 B | system |
| `/etc/lensdb/pdaf.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/etc/lensdb/relativeillumination.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 KB | 1.1 KB | +0 B | system |
| `/etc/lensdb/stroke.fbs` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 712 B | 712 B | +0 B | system |
| `/etc/light_perf.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 429 B | 429 B | +0 B | system |
| `/etc/logutil_pubkey_label_id.cfg` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 52 B | 52 B | +0 B | system |
| `/etc/logutil_rsa.pub` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 451 B | 451 B | +0 B | system |
| `/etc/memory_mon.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 174 B | 174 B | +0 B | system |
| `/etc/microphone.apu` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.0 KB | 4.0 KB | +0 B | system |
| `/etc/mke2fs.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 KB | 1.2 KB | +0 B | system |
| `/etc/mkshrc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.2 KB | 2.2 KB | +0 B | system |
| `/etc/ml/afc_tracking.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.5 KB | 5.5 KB | +0 B | vendor |
| `/etc/ml/app_cfg.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.5 KB | 2.5 KB | +0 B | vendor |
| `/etc/ml/arbitrary_tracking_sub_graph.prototxt.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.0 KB | 4.0 KB | +0 B | vendor |
| `/etc/ml/cnntk.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 1.8 KB | 1.8 KB | +0 B | vendor |
| `/etc/ml/dynamic_roi.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 1.1 KB | 1.1 KB | +0 B | vendor |
| `/etc/ml/facereid.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 992 B | 992 B | +0 B | vendor |
| `/etc/ml/feature_check_sub_graph.prototxt.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.3 KB | 2.3 KB | +0 B | vendor |
| `/etc/ml/kpt_tk.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.3 KB | 2.3 KB | +0 B | vendor |
| `/etc/ml/pose3d.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 928 B | 928 B | +0 B | vendor |
| `/etc/ml/reid.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 3.0 KB | 3.0 KB | +0 B | vendor |
| `/etc/ml/reid_sub_graph.prototxt.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.3 KB | 2.3 KB | +0 B | vendor |
| `/etc/ml/tracking_sub_graph.prototxt.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 11.7 KB | 11.7 KB | +0 B | vendor |
| `/etc/ml/vpf_cfg.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 7.4 KB | 7.4 KB | +0 B | vendor |
| `/etc/ml/vpf_cfg_gtest.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.4 KB | 2.4 KB | +0 B | vendor |
| `/etc/ml/vpf_frame_manager.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 1.2 KB | 1.2 KB | +0 B | vendor |
| `/etc/ml/vpf_storage.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.2 KB | 4.2 KB | +0 B | vendor |
| `/etc/ml/yolov8.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.3 KB | 2.3 KB | +0 B | vendor |
| `/etc/ml_input_frame.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 243.0 KB | 243.0 KB | +0 B | system |
| `/etc/ml_insmod_tab` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 195 B | 195 B | +0 B | system |
| `/etc/module_insmod_tab` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 711 B | 711 B | +0 B | system |
| `/etc/mount/init.mount.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.9 KB | 1.9 KB | +0 B | system |
| `/etc/mystrace_compress.cfg` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.0 KB | 3.0 KB | +0 B | system |
| `/etc/network_insmod_tab` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/perception/json/dspf/dspf_icc_chnl_cfg.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.0 KB | 4.0 KB | +0 B | system |
| `/etc/plt.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 59.0 KB | 59.0 KB | +0 B | system |
| `/etc/plugins.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 37.7 KB | 37.7 KB | +0 B | system |
| `/etc/powervr.ini` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 41 B | 41 B | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_hdr-0_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.6 KB | 2.6 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_hdr-0_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.6 KB | 2.6 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_hdr-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.6 KB | 2.6 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_hdr_hr-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.8 KB | 2.8 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_night-0_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.9 KB | 2.9 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_night-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.9 KB | 2.9 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_night_hr-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_normal-0_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_normal-0_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_normal-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_normal_hr-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_normal_hr-1_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_normal_hr-2_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_normal_hr-3_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_sdr-0_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_sdr-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_sdr_hr-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_sdr_hr-2_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.6 KB | 2.6 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_sdr_hr-2_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_simulong-0_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-in_simulong-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-module_params-0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.3 KB | 2.3 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-module_params-1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.6 KB | 5.6 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-module_params-2.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.6 KB | 5.6 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX272-module_params-3.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.7 KB | 5.7 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX586-in_hdr-0_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX586-in_hdr-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX586-in_night-0_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.9 KB | 2.9 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX586-in_night-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.9 KB | 2.9 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX586-in_normal-0_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX586-in_normal-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX586-in_sdr-0_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX586-in_sdr-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX586-in_simulong-0_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX586-in_simulong-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX586-module_params-0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.3 KB | 3.3 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-IMX586-module_params-1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.4 KB | 8.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_hdr_nn-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.8 KB | 2.8 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_night_hr-5_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.2 KB | 3.2 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_night_nn-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_night_nn-4_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.8 KB | 2.8 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_normal_dt-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_normal_dt-1_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_normal_dt-2_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_normal_dt-3_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_normal_dt-3_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_normal_dt-3_2.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_normal_dt-3_3.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_normal_dt-5_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_normal_nn-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_normal_nn-1_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_normal_nn-2_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_normal_nn-2_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_normal_nn-2_2.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_sdr_nn-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_sdr_nn-1_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_sdr_nn-1_2.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_sdr_nn-5_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.8 KB | 2.8 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_simulong20-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-in_simulong20-1_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 KB | 2.7 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-module_params-0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.0 KB | 4.0 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-module_params-1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.8 KB | 4.8 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-module_params-2.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.3 KB | 6.3 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-module_params-3.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.0 KB | 5.0 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-module_params-4.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.1 KB | 5.1 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV48C40-module_params-5.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.4 KB | 5.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV50E40-in_ll_zsl-0_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV50E40-in_ll_zsl-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.4 KB | 2.4 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV50E40-in_lowlight-0_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.8 KB | 2.8 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV50E40-in_lowlight-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.8 KB | 2.8 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV50E40-in_raw_sr-0_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.6 KB | 2.6 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV50E40-in_raw_sr-1_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.6 KB | 2.6 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV50E40-module_params-0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.9 KB | 4.9 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-OV50E40-module_params-1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 11.6 KB | 11.6 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-parsing_compatible0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.2 KB | 2.2 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-parsing_compatible1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-parsing_compatible2.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.1 KB | 2.1 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-parsing_compatible3.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.2 KB | 2.2 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-parsing_compatible4.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.3 KB | 2.3 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-parsing_compatible5.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.3 KB | 2.3 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-parsing_compatible6.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-parsing_compatible7.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.1 KB | 2.1 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-parsing_compatible8.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.2 KB | 2.2 KB | +0 B | system |
| `/etc/ppt/ai_cap3_auto_mode-parsing_compatible9.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.2 KB | 2.2 KB | +0 B | system |
| `/etc/ppt/cap3_fusion17-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 27.3 KB | 27.3 KB | +0 B | system |
| `/etc/ppt/cap3_fusion17-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 656 B | 656 B | +0 B | system |
| `/etc/ppt/cap3_fusion17-data_set_1-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.7 KB | 9.7 KB | +0 B | system |
| `/etc/ppt/cap3_fusion17-data_set_1-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 654 B | 654 B | +0 B | system |
| `/etc/ppt/cap3_fusion17-data_set_2-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.8 KB | 9.8 KB | +0 B | system |
| `/etc/ppt/cap3_fusion17-data_set_2-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 654 B | 654 B | +0 B | system |
| `/etc/ppt/cap3_rdns-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.5 KB | 3.5 KB | +0 B | system |
| `/etc/ppt/cap3_rdns-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 KB | 1.2 KB | +0 B | system |
| `/etc/ppt/cap3_rdns-data_set_1-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.5 KB | 3.5 KB | +0 B | system |
| `/etc/ppt/cap3_rdns-data_set_1-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 KB | 1.2 KB | +0 B | system |
| `/etc/ppt/cap3_rdns-data_set_2-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.6 KB | 3.6 KB | +0 B | system |
| `/etc/ppt/cap3_rdns-data_set_2-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 KB | 1.2 KB | +0 B | system |
| `/etc/ppt/cap3_rdns-data_set_3-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 83.5 KB | 83.5 KB | +0 B | system |
| `/etc/ppt/cap3_rdns-data_set_3-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 KB | 1.2 KB | +0 B | system |
| `/etc/ppt/cap3_rfuse-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 76.0 KB | 76.0 KB | +0 B | system |
| `/etc/ppt/cap3_rfuse-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1,011 B | 1,011 B | +0 B | system |
| `/etc/ppt/cap3_rfuse-data_set_1-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 66.4 KB | 66.4 KB | +0 B | system |
| `/etc/ppt/cap3_rfuse-data_set_1-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 868 B | 868 B | +0 B | system |
| `/etc/ppt/cap3_rfuse-data_set_2-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 76.2 KB | 76.2 KB | +0 B | system |
| `/etc/ppt/cap3_rfuse-data_set_2-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1,011 B | 1,011 B | +0 B | system |
| `/etc/ppt/cap3_rltm-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 32.8 KB | 32.8 KB | +0 B | system |
| `/etc/ppt/cap3_rltm-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 709 B | 709 B | +0 B | system |
| `/etc/ppt/cap3_rltm-data_set_1-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 32.8 KB | 32.8 KB | +0 B | system |
| `/etc/ppt/cap3_rltm-data_set_1-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 709 B | 709 B | +0 B | system |
| `/etc/ppt/cap3_rltm-data_set_2-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 32.8 KB | 32.8 KB | +0 B | system |
| `/etc/ppt/cap3_rltm-data_set_2-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 709 B | 709 B | +0 B | system |
| `/etc/ppt/cap3_rltm-data_set_3-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 32.8 KB | 32.8 KB | +0 B | system |
| `/etc/ppt/cap3_rltm-data_set_3-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 815 B | 815 B | +0 B | system |
| `/etc/ppt/cdaf-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.3 KB | 3.3 KB | +0 B | system |
| `/etc/ppt/cdaf-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 439 B | 439 B | +0 B | system |
| `/etc/ppt/color_fusion-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 25.6 KB | 25.6 KB | +0 B | system |
| `/etc/ppt/color_fusion-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 615 B | 615 B | +0 B | system |
| `/etc/ppt/dcp_dehaze-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 858 B | 858 B | +0 B | system |
| `/etc/ppt/dcp_dehaze-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 435 B | 435 B | +0 B | system |
| `/etc/ppt/dma_copy-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 226 B | 226 B | +0 B | system |
| `/etc/ppt/dma_copy-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 342 B | 342 B | +0 B | system |
| `/etc/ppt/dma_copy-data_set_1-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 226 B | 226 B | +0 B | system |
| `/etc/ppt/dma_copy-data_set_1-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 342 B | 342 B | +0 B | system |
| `/etc/ppt/dr_metering-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 523 B | 523 B | +0 B | system |
| `/etc/ppt/dr_metering-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 503 B | 503 B | +0 B | system |
| `/etc/ppt/e2_subp_sim-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.2 KB | 2.2 KB | +0 B | system |
| `/etc/ppt/e2_subp_sim-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 496 B | 496 B | +0 B | system |
| `/etc/ppt/elldn-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 KB | 1.0 KB | +0 B | system |
| `/etc/ppt/fill_pole01-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 382 B | 382 B | +0 B | system |
| `/etc/ppt/fill_pole01-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 482 B | 482 B | +0 B | system |
| `/etc/ppt/final_crop_roi-mesh_set_0-param.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 580 B | 580 B | +0 B | system |
| `/etc/ppt/final_crop_roi-mesh_set_1-param.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 581 B | 581 B | +0 B | system |
| `/etc/ppt/format_convert-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 218 B | 218 B | +0 B | system |
| `/etc/ppt/format_convert-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 390 B | 390 B | +0 B | system |
| `/etc/ppt/gamma-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.1 KB | 2.1 KB | +0 B | system |
| `/etc/ppt/gamma-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 385 B | 385 B | +0 B | system |
| `/etc/ppt/gamma_reverse-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.1 KB | 2.1 KB | +0 B | system |
| `/etc/ppt/gamma_reverse-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 446 B | 446 B | +0 B | system |
| `/etc/ppt/gftt-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 506 B | 506 B | +0 B | system |
| `/etc/ppt/gftt-data_set_0-stress_param_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 505 B | 505 B | +0 B | system |
| `/etc/ppt/gftt-data_set_0-stress_param_2.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 506 B | 506 B | +0 B | system |
| `/etc/ppt/gftt-data_set_0-stress_param_3.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 503 B | 503 B | +0 B | system |
| `/etc/ppt/gftt-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 424 B | 424 B | +0 B | system |
| `/etc/ppt/gftt-data_set_1-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 505 B | 505 B | +0 B | system |
| `/etc/ppt/gftt-data_set_1-stress_param_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 506 B | 506 B | +0 B | system |
| `/etc/ppt/gftt-data_set_1-stress_param_2.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 506 B | 506 B | +0 B | system |
| `/etc/ppt/gftt-data_set_1-stress_param_3.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 506 B | 506 B | +0 B | system |
| `/etc/ppt/gftt-data_set_1-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 424 B | 424 B | +0 B | system |
| `/etc/ppt/gftt-data_set_2-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 505 B | 505 B | +0 B | system |
| `/etc/ppt/gftt-data_set_2-stress_param_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 505 B | 505 B | +0 B | system |
| `/etc/ppt/gftt-data_set_2-stress_param_2.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 506 B | 506 B | +0 B | system |
| `/etc/ppt/gftt-data_set_2-stress_param_3.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 505 B | 505 B | +0 B | system |
| `/etc/ppt/gftt-data_set_2-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 422 B | 422 B | +0 B | system |
| `/etc/ppt/gftt-data_set_3-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 506 B | 506 B | +0 B | system |
| `/etc/ppt/gftt-data_set_3-stress_param_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 506 B | 506 B | +0 B | system |
| `/etc/ppt/gftt-data_set_3-stress_param_2.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 506 B | 506 B | +0 B | system |
| `/etc/ppt/gftt-data_set_3-stress_param_3.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 506 B | 506 B | +0 B | system |
| `/etc/ppt/gftt-data_set_3-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 422 B | 422 B | +0 B | system |
| `/etc/ppt/gftt-data_set_4-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 506 B | 506 B | +0 B | system |
| `/etc/ppt/gftt-data_set_4-stress_param_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 505 B | 505 B | +0 B | system |
| `/etc/ppt/gftt-data_set_4-stress_param_2.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 506 B | 506 B | +0 B | system |
| `/etc/ppt/gftt-data_set_4-stress_param_3.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 506 B | 506 B | +0 B | system |
| `/etc/ppt/gftt-data_set_4-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 431 B | 431 B | +0 B | system |
| `/etc/ppt/grain-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 441 B | 441 B | +0 B | system |
| `/etc/ppt/grain-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 450 B | 450 B | +0 B | system |
| `/etc/ppt/haze_detect-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 19.9 KB | 19.9 KB | +0 B | system |
| `/etc/ppt/haze_detect-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 438 B | 438 B | +0 B | system |
| `/etc/ppt/homo2flow-data_set_0-param_ds.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 451 B | 451 B | +0 B | system |
| `/etc/ppt/homo2flow-data_set_0-param_homo.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 464 B | 464 B | +0 B | system |
| `/etc/ppt/homo2flow-data_set_1-param_ds.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 431 B | 431 B | +0 B | system |
| `/etc/ppt/homo2flow-data_set_1-param_homo.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 462 B | 462 B | +0 B | system |
| `/etc/ppt/hyperlapse_ae_v2-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 987 B | 987 B | +0 B | system |
| `/etc/ppt/hyperlapse_ae_v2-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 398 B | 398 B | +0 B | system |
| `/etc/ppt/hyperlapse_eis-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 590 B | 590 B | +0 B | system |
| `/etc/ppt/hyperlapse_eis-data_set_0-stress_param_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 590 B | 590 B | +0 B | system |
| `/etc/ppt/hyperlapse_eis-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 391 B | 391 B | +0 B | system |
| `/etc/ppt/image_warp-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 376 B | 376 B | +0 B | system |
| `/etc/ppt/image_warp-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 466 B | 466 B | +0 B | system |
| `/etc/ppt/klt-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.9 KB | 2.9 KB | +0 B | system |
| `/etc/ppt/klt-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 855 B | 855 B | +0 B | system |
| `/etc/ppt/klt-data_set_1-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.1 KB | 12.1 KB | +0 B | system |
| `/etc/ppt/klt-data_set_1-stress_param_1.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.1 KB | 12.1 KB | +0 B | system |
| `/etc/ppt/klt-data_set_1-stress_param_2.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.1 KB | 12.1 KB | +0 B | system |
| `/etc/ppt/klt-data_set_1-stress_param_3.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.1 KB | 12.1 KB | +0 B | system |
| `/etc/ppt/klt-data_set_1-stress_param_4.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.1 KB | 12.1 KB | +0 B | system |
| `/etc/ppt/klt-data_set_1-stress_param_5.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.1 KB | 12.1 KB | +0 B | system |
| `/etc/ppt/klt-data_set_1-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 KB | 1.0 KB | +0 B | system |
| `/etc/ppt/klt-data_set_2-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 29.8 KB | 29.8 KB | +0 B | system |
| `/etc/ppt/klt-data_set_2-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 KB | 1.0 KB | +0 B | system |
| `/etc/ppt/klt-data_set_3-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 52.1 KB | 52.1 KB | +0 B | system |
| `/etc/ppt/klt-data_set_3-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 KB | 1.0 KB | +0 B | system |
| `/etc/ppt/llf15-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 29.2 KB | 29.2 KB | +0 B | system |
| `/etc/ppt/llf15-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 430 B | 430 B | +0 B | system |
| `/etc/ppt/llf_fusion-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.6 KB | 24.6 KB | +0 B | system |
| `/etc/ppt/llf_fusion-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 584 B | 584 B | +0 B | system |
| `/etc/ppt/mask_refine-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.0 KB | 3.0 KB | +0 B | system |
| `/etc/ppt/mask_refine-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 772 B | 772 B | +0 B | system |
| `/etc/ppt/mavd_dsp-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 527 B | 527 B | +0 B | system |
| `/etc/ppt/mavd_dsp-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 437 B | 437 B | +0 B | system |
| `/etc/ppt/mee-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/etc/ppt/mee-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 459 B | 459 B | +0 B | system |
| `/etc/ppt/mee-data_set_1-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/etc/ppt/mee-data_set_1-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 443 B | 443 B | +0 B | system |
| `/etc/ppt/mee-data_set_2-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/etc/ppt/mee-data_set_2-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 452 B | 452 B | +0 B | system |
| `/etc/ppt/mee-data_set_3-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/etc/ppt/mee-data_set_3-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 482 B | 482 B | +0 B | system |
| `/etc/ppt/mee-data_set_4-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/etc/ppt/mee-data_set_4-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 447 B | 447 B | +0 B | system |
| `/etc/ppt/mee-data_set_5-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/etc/ppt/mee-data_set_5-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 514 B | 514 B | +0 B | system |
| `/etc/ppt/mee-data_set_6-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/etc/ppt/mee-data_set_6-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 531 B | 531 B | +0 B | system |
| `/etc/ppt/mee-data_set_7-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/etc/ppt/mee-data_set_7-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 461 B | 461 B | +0 B | system |
| `/etc/ppt/mee_eis-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.7 KB | 7.7 KB | +0 B | system |
| `/etc/ppt/mee_eis-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 350 B | 350 B | +0 B | system |
| `/etc/ppt/motion_mask-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | system |
| `/etc/ppt/motion_mask-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 459 B | 459 B | +0 B | system |
| `/etc/ppt/motion_mask_tiny-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 515 B | 515 B | +0 B | system |
| `/etc/ppt/motion_mask_tiny-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 540 B | 540 B | +0 B | system |
| `/etc/ppt/mtf-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.1 KB | 4.1 KB | +0 B | system |
| `/etc/ppt/mtf-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 885 B | 885 B | +0 B | system |
| `/etc/ppt/mtf-data_set_1-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.1 KB | 4.1 KB | +0 B | system |
| `/etc/ppt/mtf-data_set_1-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 844 B | 844 B | +0 B | system |
| `/etc/ppt/pano_3x1-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 18.4 KB | 18.4 KB | +0 B | system |
| `/etc/ppt/pano_3x1-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 369 B | 369 B | +0 B | system |
| `/etc/ppt/pano_3x3-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 19.0 KB | 19.0 KB | +0 B | system |
| `/etc/ppt/pano_3x3-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 369 B | 369 B | +0 B | system |
| `/etc/ppt/pano_3x7-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 20.2 KB | 20.2 KB | +0 B | system |
| `/etc/ppt/pano_3x7-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 369 B | 369 B | +0 B | system |
| `/etc/ppt/pano_sph-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 21.2 KB | 21.2 KB | +0 B | system |
| `/etc/ppt/pano_sph-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 369 B | 369 B | +0 B | system |
| `/etc/ppt/pdaf22-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.8 KB | 5.8 KB | +0 B | system |
| `/etc/ppt/pdaf22-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 668 B | 668 B | +0 B | system |
| `/etc/ppt/pdaf30-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.0 KB | 6.0 KB | +0 B | system |
| `/etc/ppt/pdaf30-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 791 B | 791 B | +0 B | system |
| `/etc/ppt/pdaf30-data_set_1-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.4 KB | 5.4 KB | +0 B | system |
| `/etc/ppt/pdaf30-data_set_1-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 791 B | 791 B | +0 B | system |
| `/etc/ppt/planet-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.1 KB | 9.1 KB | +0 B | system |
| `/etc/ppt/planet-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 351 B | 351 B | +0 B | system |
| `/etc/ppt/rdns-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 620 B | 620 B | +0 B | system |
| `/etc/ppt/rdns-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 456 B | 456 B | +0 B | system |
| `/etc/ppt/scap2_fusion17-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.1 KB | 2.1 KB | +0 B | system |
| `/etc/ppt/scap2_fusion17-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 552 B | 552 B | +0 B | system |
| `/etc/ppt/scap2_stack-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.0 KB | 6.0 KB | +0 B | system |
| `/etc/ppt/scap2_stack-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 714 B | 714 B | +0 B | system |
| `/etc/ppt/scap2_stack-data_set_1-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 KB | 2.5 KB | +0 B | system |
| `/etc/ppt/scap2_stack-data_set_1-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 KB | 1.0 KB | +0 B | system |
| `/etc/ppt/test_dma-data_set_0-stress_param_0.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 293 B | 293 B | +0 B | system |
| `/etc/ppt/test_dma-data_set_0-stress_test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 372 B | 372 B | +0 B | system |
| `/etc/ppt_cases.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 250 B | 250 B | +0 B | system |
| `/etc/pre_insmod_tab` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 534 B | 534 B | +0 B | system |
| `/etc/process.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 33.8 KB | 33.8 KB | +0 B | system |
| `/etc/prop.default` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 483 B | 484 B | +1 B | system |
| `/etc/protect_file.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 79 B | 79 B | +0 B | system |
| `/etc/rand_grain_8bit_part1.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 74.9 MB | 74.9 MB | +0 B | system |
| `/etc/rand_grain_8bit_part2.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 22.2 MB | 22.2 MB | +0 B | system |
| `/etc/recovery.fstab` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 970 B | 970 B | +0 B | system |
| `/etc/sdr_display_lut_10bit.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.0 KB | 24.0 KB | +0 B | system |
| `/etc/security/otacerts.zip` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 KB | 1.0 KB | +0 B | system |
| `/etc/selftest-ci` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 766 B | 766 B | +0 B | system |
| `/etc/selinux/mapping/28.0.cil` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 123.7 KB | 123.7 KB | +0 B | system |
| `/etc/selinux/plat_and_mapping_sepolicy.cil.sha256` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 65 B | 65 B | +0 B | system |
| `/etc/selinux/plat_file_contexts` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 23.4 KB | 23.4 KB | +0 B | system |
| `/etc/selinux/plat_hwservice_contexts` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.0 KB | 7.0 KB | +0 B | system |
| `/etc/selinux/plat_mac_permissions.xml` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.9 KB | 4.9 KB | +0 B | system |
| `/etc/selinux/plat_property_contexts` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.9 KB | 6.9 KB | +0 B | system |
| `/etc/selinux/plat_pub_versioned.cil` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 710.7 KB | 710.7 KB | +0 B | vendor |
| `/etc/selinux/plat_seapp_contexts` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.3 KB | 1.3 KB | +0 B | system |
| `/etc/selinux/plat_sepolicy.cil` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 MB | 1.1 MB | +0 B | system |
| `/etc/selinux/plat_sepolicy_vers.txt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5 B | 5 B | +0 B | vendor |
| `/etc/selinux/plat_service_contexts` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 14.2 KB | 14.2 KB | +0 B | system |
| `/etc/selinux/precompiled_sepolicy` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 447.4 KB | 447.4 KB | +0 B | vendor |
| `/etc/selinux/precompiled_sepolicy.plat_and_mapping.sha256` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 65 B | 65 B | +0 B | vendor |
| `/etc/selinux/selinux_denial_metadata` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | system |
| `/etc/selinux/vendor_file_contexts` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.3 KB | 6.3 KB | +0 B | vendor |
| `/etc/selinux/vendor_hwservice_contexts` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 0 B | 0 B | +0 B | vendor |
| `/etc/selinux/vendor_mac_permissions.xml` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 101 B | 101 B | +0 B | vendor |
| `/etc/selinux/vendor_property_contexts` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 219 B | 219 B | +0 B | vendor |
| `/etc/selinux/vendor_seapp_contexts` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 0 B | 0 B | +0 B | vendor |
| `/etc/selinux/vendor_sepolicy.cil` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 229.1 KB | 229.1 KB | +0 B | vendor |
| `/etc/selinux/vndservice_contexts` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 65 B | 65 B | +0 B | vendor |
| `/etc/sensor_angular_response.cali` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.5 MB | 4.5 MB | +0 B | system |
| `/etc/sepolicy.dbg` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 454.2 KB | 454.2 KB | +0 B | system |
| `/etc/sepolicy_tests` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 0 B | 0 B | +0 B | system |
| `/etc/speaker.apu` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.0 KB | 4.0 KB | +0 B | system |
| `/etc/startup_trace.cfg` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.9 KB | 1.9 KB | +0 B | system |
| `/etc/sw_uav.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 900 B | 900 B | +0 B | system |
| `/etc/sysctl.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 637 B | 637 B | +0 B | system |
| `/etc/sysmode_param_manager.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 KB | 1.0 KB | +0 B | system |
| `/etc/task_profiles.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.7 KB | 1.7 KB | +0 B | system |
| `/etc/test.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 22.3 KB | 22.3 KB | +0 B | system |
| `/etc/test_blackbox_v2.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 18.4 KB | 18.4 KB | +0 B | system |
| `/etc/test_group_cht.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 135 B | 135 B | +0 B | system |
| `/etc/test_group_cst.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 133 B | 133 B | +0 B | system |
| `/etc/test_group_imx861_hb_exmcu_sensor_test.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 158 B | 158 B | +0 B | system |
| `/etc/test_group_ppt.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 241 B | 241 B | +0 B | system |
| `/etc/thread_desc.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.6 KB | 6.6 KB | +0 B | system |
| `/etc/trace_sql/af_libaf_run_dur.sql` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 268 B | 268 B | +0 B | system |
| `/etc/trace_sql/max_pdaf_frame_lost.sql` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 375 B | 375 B | +0 B | system |
| `/etc/trace_sql/ml_process_dur.sql` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 265 B | 265 B | +0 B | system |
| `/etc/trace_sql/pdaf_dur.sql` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 272 B | 272 B | +0 B | system |
| `/etc/trace_sql/sof_to_af_trigger_delay.sql` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 473 B | 473 B | +0 B | system |
| `/etc/trace_sql/sof_to_ml_img_send.sql` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 474 B | 474 B | +0 B | system |
| `/etc/udhcpd_rndis.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.0 KB | 4.0 KB | +0 B | system |
| `/etc/udhcpd_wlan0.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.0 KB | 4.0 KB | +0 B | system |
| `/etc/vintf/compatibility_matrix.1.xml` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 70.1 KB | 70.1 KB | +0 B | system |
| `/etc/vintf/compatibility_matrix.2.xml` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 72.3 KB | 72.3 KB | +0 B | system |
| `/etc/vintf/compatibility_matrix.3.xml` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 86.6 KB | 86.6 KB | +0 B | system |
| `/etc/vintf/compatibility_matrix.device.xml` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 380 B | 380 B | +0 B | system |
| `/etc/vintf/compatibility_matrix.legacy.xml` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 70.1 KB | 70.1 KB | +0 B | system |
| `/etc/vintf/compatibility_matrix.xml` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 KB | 1.8 KB | +0 B | vendor |
| `/etc/vintf/manifest.xml` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.7 KB | 3.7 KB | +0 B | system/vendor |
| `/etc/vmtouch.files` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 81 B | 81 B | +0 B | system |
| `/etc/weston.ini` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 80 B | 80 B | +0 B | system |
| `/etc/whitelist_cht.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 21 B | 21 B | +0 B | system |
| `/etc/whitelist_cst.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 21 B | 21 B | +0 B | system |
| `/etc/whitelist_imx861_hb_exmcu_sensor_test.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 278 B | 278 B | +0 B | system |
| `/etc/whitelist_ppt.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 21 B | 21 B | +0 B | system |
| `/etc/wms.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 971 B | 971 B | +0 B | system |
| `/etc/wms_feature.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.4 KB | 1.4 KB | +0 B | system |
| `/etc/wpa_supplicant.conf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 92 B | 92 B | +0 B | system |
| `/etc/xtables.lock` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 0 B | 0 B | +0 B | system |
| `/firmware/BCM43752_001.003.006.0035.0045.hcd` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 85.5 KB | 85.5 KB | +0 B | vendor |
| `/firmware/bcmdhd_clm.blob` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 28.5 KB | 28.5 KB | +0 B | vendor |
| `/firmware/clm_bcm43752a2_ag.blob` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 28.5 KB | 28.5 KB | +0 B | vendor |
| `/firmware/dspf/ask_dsp.img` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 137.6 KB | 137.6 KB | +0 B | vendor |
| `/firmware/dspf/ss_dsp0.fw` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.8 MB | 5.8 MB | +0 B | vendor |
| `/firmware/dspf/ss_dsp1.fw` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.6 MB | 5.6 MB | +0 B | vendor |
| `/firmware/dspf/ss_dsp2.fw` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.6 MB | 5.6 MB | +0 B | vendor |
| `/firmware/fw_bcm43752a2_ag_mfg.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 760.4 KB | 760.4 KB | +0 B | vendor |
| `/firmware/fw_bcmdhd.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 702.5 KB | 702.5 KB | +0 B | vendor |
| `/firmware/iris/iris6.fw` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 55.9 KB | 55.9 KB | +0 B | vendor |
| `/firmware/iris/iris6_ccf1.fw` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 138.2 KB | 138.2 KB | +0 B | vendor |
| `/firmware/iris/iris6_ccf2.fw` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.1 KB | 3.1 KB | +0 B | vendor |
| `/firmware/iris/iris6_ccf3.fw` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 798 B | 798 B | +0 B | vendor |
| `/firmware/iris/p0_iris6_ccf1b.fw` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 138.2 KB | 138.2 KB | +0 B | vendor |
| `/firmware/iris/p0_iris6_ccf2b.fw` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.1 KB | 3.1 KB | +0 B | vendor |
| `/firmware/iris/p0_iris6_ccf3b.fw` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 830 B | 830 B | +0 B | vendor |
| `/firmware/nvram.txt` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.7 KB | 9.7 KB | +0 B | vendor |
| `/lib/modules/ads6401.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 55.5 KB | 55.5 KB | +0 B | system |
| `/lib/modules/as7341.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 39.8 KB | 39.8 KB | +0 B | system |
| `/lib/modules/ask_dsp_driver.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 47.1 KB | 47.1 KB | +0 B | system |
| `/lib/modules/atmel_mxt_ts.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 50.7 KB | 50.7 KB | +0 B | system |
| `/lib/modules/bcmdhd.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.2 MB | 2.2 MB | +0 B | system |
| `/lib/modules/bluetooth.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 1,004.1 KB | 1,004.1 KB | +0 B | system |
| `/lib/modules/cam_data_intf.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 113.8 KB | 113.8 KB | +0 B | system |
| `/lib/modules/cam_vreg.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 66.5 KB | 66.5 KB | +0 B | system |
| `/lib/modules/camecg_drv.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 16.4 KB | 16.4 KB | +0 B | system |
| `/lib/modules/cfg80211.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 524.8 KB | 524.8 KB | +0 B | system |
| `/lib/modules/cm32181.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 22.5 KB | 22.5 KB | +0 B | system |
| `/lib/modules/codec_jpeg2k.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 29.8 KB | 29.8 KB | +0 B | system |
| `/lib/modules/codec_jpegls_e2.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 34.1 KB | 34.1 KB | +0 B | system |
| `/lib/modules/codec_jpegxr.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 23.1 KB | 23.1 KB | +0 B | system |
| `/lib/modules/codec_ms_dec.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 27.4 KB | 27.4 KB | +0 B | system |
| `/lib/modules/codec_ms_enc.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 25.9 KB | 25.9 KB | +0 B | system |
| `/lib/modules/codec_prores_dec.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 25.9 KB | 25.9 KB | +0 B | system |
| `/lib/modules/codec_prores_enc.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 37.7 KB | 37.7 KB | +0 B | system |
| `/lib/modules/designware_i2s.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 32.1 KB | 32.1 KB | +0 B | system |
| `/lib/modules/drv2625.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 16.6 KB | 16.6 KB | +0 B | system |
| `/lib/modules/dwmac-dwc-qos-eth.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 24.2 KB | 24.2 KB | +0 B | system |
| `/lib/modules/e1000e.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 440.1 KB | 440.1 KB | +0 B | system |
| `/lib/modules/eagle_dsp.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 51.4 KB | 51.4 KB | +0 B | system |
| `/lib/modules/ecc.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 29.1 KB | 29.1 KB | +0 B | system |
| `/lib/modules/ecdh_generic.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 7.6 KB | 7.6 KB | +0 B | system |
| `/lib/modules/ecx337aa.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 14.4 KB | 14.4 KB | +0 B | system |
| `/lib/modules/focaltech_tp.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 562.6 KB | 562.6 KB | +0 B | system |
| `/lib/modules/fs_pil_clocksource.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 6.7 KB | 6.7 KB | +0 B | system |
| `/lib/modules/ftdi_sio.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 148.4 KB | 148.4 KB | +0 B | system |
| `/lib/modules/gpio_keys.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 24.4 KB | 24.4 KB | +0 B | system |
| `/lib/modules/gspca_main.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 34.9 KB | 34.9 KB | +0 B | system |
| `/lib/modules/hbl_dw_hdmi_i2s_audio.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 22.4 KB | 22.4 KB | +0 B | system |
| `/lib/modules/hci_uart.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 57.0 KB | 57.0 KB | +0 B | system |
| `/lib/modules/himax_tp.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 201.9 KB | 201.9 KB | +0 B | system |
| `/lib/modules/icc_chnl.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 311.5 KB | 311.5 KB | +0 B | system |
| `/lib/modules/inv-mpu-iio-i2c.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 17.0 KB | 17.0 KB | +0 B | system |
| `/lib/modules/iptable_nat.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 6.2 KB | 6.2 KB | +0 B | system |
| `/lib/modules/kheaders.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 3.6 MB | 3.6 MB | -1.1 KB | system |
| `/lib/modules/l3ej03110a.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 14.3 KB | 14.3 KB | +0 B | system |
| `/lib/modules/mac80211.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 885.9 KB | 885.9 KB | +0 B | system |
| `/lib/modules/mmc_test.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 65.1 KB | 65.1 KB | +0 B | system |
| `/lib/modules/nf_conncount.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 31.1 KB | 31.1 KB | +0 B | system |
| `/lib/modules/nf_conntrack.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 254.8 KB | 254.8 KB | +0 B | system |
| `/lib/modules/nf_conntrack_amanda.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 9.8 KB | 9.8 KB | +0 B | system |
| `/lib/modules/nf_conntrack_broadcast.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.1 KB | 4.1 KB | +0 B | system |
| `/lib/modules/nf_conntrack_ftp.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 27.0 KB | 27.0 KB | +0 B | system |
| `/lib/modules/nf_conntrack_h323.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 96.7 KB | 96.7 KB | +0 B | system |
| `/lib/modules/nf_conntrack_irc.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 15.8 KB | 15.8 KB | +0 B | system |
| `/lib/modules/nf_conntrack_netbios_ns.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.9 KB | 5.9 KB | +0 B | system |
| `/lib/modules/nf_conntrack_netlink.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 53.2 KB | 53.2 KB | +0 B | system |
| `/lib/modules/nf_conntrack_pptp.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 25.9 KB | 25.9 KB | +0 B | system |
| `/lib/modules/nf_conntrack_sane.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 13.6 KB | 13.6 KB | +0 B | system |
| `/lib/modules/nf_conntrack_tftp.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 13.3 KB | 13.3 KB | +0 B | system |
| `/lib/modules/nf_defrag_ipv4.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 6.2 KB | 6.2 KB | +0 B | system |
| `/lib/modules/nf_nat.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 44.8 KB | 44.8 KB | +0 B | system |
| `/lib/modules/nf_nat_amanda.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 6.4 KB | 6.4 KB | +0 B | system |
| `/lib/modules/nf_nat_ftp.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 9.4 KB | 9.4 KB | +0 B | system |
| `/lib/modules/nf_nat_h323.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 21.1 KB | 21.1 KB | +0 B | system |
| `/lib/modules/nf_nat_irc.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 8.4 KB | 8.4 KB | +0 B | system |
| `/lib/modules/nf_nat_pptp.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 13.8 KB | 13.8 KB | +0 B | system |
| `/lib/modules/nf_nat_tftp.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.6 KB | 5.6 KB | +0 B | system |
| `/lib/modules/plt_mctf.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 260.8 KB | 260.8 KB | +0 B | system |
| `/lib/modules/plt_ycc.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 171.8 KB | 171.8 KB | +0 B | system |
| `/lib/modules/proresenc_mod.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 34.5 KB | 34.5 KB | +0 B | system |
| `/lib/modules/pvrsrvkm.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.4 MB | 2.4 MB | +0 B | system |
| `/lib/modules/r8152.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 88.0 KB | 88.0 KB | +0 B | system |
| `/lib/modules/realtek.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 22.9 KB | 22.9 KB | +0 B | system |
| `/lib/modules/rfkill.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 32.9 KB | 32.9 KB | +0 B | system |
| `/lib/modules/snd-hwdep.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 21.5 KB | 21.5 KB | +0 B | system |
| `/lib/modules/snd-rawmidi.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 49.0 KB | 49.0 KB | +0 B | system |
| `/lib/modules/snd-soc-ak7755.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 124.7 KB | 124.7 KB | +0 B | system |
| `/lib/modules/snd-soc-aw87519.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 38.4 KB | 38.4 KB | +0 B | system |
| `/lib/modules/snd-soc-aw883xx.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 328.4 KB | 328.4 KB | +0 B | system |
| `/lib/modules/snd-soc-aw8896.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 95.6 KB | 95.6 KB | +0 B | system |
| `/lib/modules/snd-soc-cs47l35.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.7 MB | 2.7 MB | +0 B | system |
| `/lib/modules/snd-soc-nau8821.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 73.5 KB | 73.5 KB | +0 B | system |
| `/lib/modules/snd-soc-nau8825.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 74.3 KB | 74.3 KB | +0 B | system |
| `/lib/modules/snd-soc-pcm1863.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 14.5 KB | 14.5 KB | +0 B | system |
| `/lib/modules/snd-soc-plt-dummy-codec.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 6.3 KB | 6.3 KB | +0 B | system |
| `/lib/modules/snd-soc-simple-card-utils.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 18.6 KB | 18.6 KB | +0 B | system |
| `/lib/modules/snd-soc-simple-card.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 19.6 KB | 19.6 KB | +0 B | system |
| `/lib/modules/snd-soc-tlv320aic31xx.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 73.0 KB | 73.0 KB | +0 B | system |
| `/lib/modules/snd-usb-audio.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 414.2 KB | 414.2 KB | +0 B | system |
| `/lib/modules/snd-usbmidi-lib.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 43.9 KB | 43.9 KB | +0 B | system |
| `/lib/modules/tc358749.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 103.9 KB | 103.9 KB | +0 B | system |
| `/lib/modules/test_bitmap.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 24.1 KB | 24.1 KB | +0 B | system |
| `/lib/modules/test_bpf.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 1.6 MB | 1.6 MB | +0 B | system |
| `/lib/modules/test_firmware.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 26.8 KB | 26.8 KB | +0 B | system |
| `/lib/modules/test_printf.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 24.5 KB | 24.5 KB | +0 B | system |
| `/lib/modules/test_static_key_base.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 6.6 KB | 6.6 KB | +0 B | system |
| `/lib/modules/test_static_keys.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 9.8 KB | 9.8 KB | +0 B | system |
| `/lib/modules/test_user_copy.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 21.8 KB | 21.8 KB | +0 B | system |
| `/lib/modules/tmp102.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 13.1 KB | 13.1 KB | +0 B | system |
| `/lib/modules/tmp103.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 9.7 KB | 9.7 KB | +0 B | system |
| `/lib/modules/ts_bm.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.9 KB | 5.9 KB | +0 B | system |
| `/lib/modules/ts_fsm.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 7.4 KB | 7.4 KB | +0 B | system |
| `/lib/modules/ts_kmp.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.9 KB | 5.9 KB | +0 B | system |
| `/lib/modules/usbmon.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 46.1 KB | 46.1 KB | +0 B | system |
| `/lib/modules/vc_decoder.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 89.1 KB | 89.1 KB | +0 B | system |
| `/lib/modules/vc_encoder.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 54.6 KB | 54.6 KB | +0 B | system |
| `/lib/modules/vc_encoder_pm_h26x_core0.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 18.4 KB | 18.4 KB | +0 B | system |
| `/lib/modules/vc_encoder_pm_h26x_core1.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 18.4 KB | 18.4 KB | +0 B | system |
| `/lib/modules/vc_encoder_pm_jpeg.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 23.5 KB | 23.5 KB | +0 B | system |
| `/lib/modules/vcam_driver.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 3.0 MB | 3.0 MB | +0 B | system |
| `/lib/modules/vision_cnn.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 71.4 KB | 71.4 KB | +0 B | system |
| `/lib/modules/vision_sgbm.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 31.2 KB | 31.2 KB | +0 B | system |
| `/lib/modules/vision_vcr.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 63.6 KB | 63.6 KB | +0 B | system |
| `/lib/modules/xt_CLASSIFY.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.8 KB | 4.8 KB | +0 B | system |
| `/lib/modules/xt_CT.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 10.2 KB | 10.2 KB | +0 B | system |
| `/lib/modules/xt_MASQUERADE.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 7.2 KB | 7.2 KB | +0 B | system |
| `/lib/modules/xt_NETMAP.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 8.2 KB | 8.2 KB | +0 B | system |
| `/lib/modules/xt_NFLOG.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.6 KB | 5.6 KB | +0 B | system |
| `/lib/modules/xt_NFQUEUE.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 10.9 KB | 10.9 KB | +0 B | system |
| `/lib/modules/xt_REDIRECT.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 7.1 KB | 7.1 KB | +0 B | system |
| `/lib/modules/xt_TCPMSS.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 7.8 KB | 7.8 KB | +0 B | system |
| `/lib/modules/xt_TPROXY.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 9.1 KB | 9.1 KB | +0 B | system |
| `/lib/modules/xt_TRACE.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.0 KB | 5.0 KB | +0 B | system |
| `/lib/modules/xt_comment.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.6 KB | 4.6 KB | +0 B | system |
| `/lib/modules/xt_connlimit.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.9 KB | 5.9 KB | +0 B | system |
| `/lib/modules/xt_connmark.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 7.7 KB | 7.7 KB | +0 B | system |
| `/lib/modules/xt_conntrack.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 7.8 KB | 7.8 KB | +0 B | system |
| `/lib/modules/xt_hashlimit.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 25.0 KB | 25.0 KB | +0 B | system |
| `/lib/modules/xt_helper.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.8 KB | 5.8 KB | +0 B | system |
| `/lib/modules/xt_iprange.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 8.8 KB | 8.8 KB | +0 B | system |
| `/lib/modules/xt_length.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.9 KB | 4.9 KB | +0 B | system |
| `/lib/modules/xt_limit.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 8.1 KB | 8.1 KB | +0 B | system |
| `/lib/modules/xt_mac.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.6 KB | 4.6 KB | +0 B | system |
| `/lib/modules/xt_nat.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 9.4 KB | 9.4 KB | +0 B | system |
| `/lib/modules/xt_pkttype.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.7 KB | 4.7 KB | +0 B | system |
| `/lib/modules/xt_policy.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 6.8 KB | 6.8 KB | +0 B | system |
| `/lib/modules/xt_quota.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 6.0 KB | 6.0 KB | +0 B | system |
| `/lib/modules/xt_socket.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 9.0 KB | 9.0 KB | +0 B | system |
| `/lib/modules/xt_state.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.7 KB | 5.7 KB | +0 B | system |
| `/lib/modules/xt_statistic.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.4 KB | 5.4 KB | +0 B | system |
| `/lib/modules/xt_string.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.2 KB | 5.2 KB | +0 B | system |
| `/lib/modules/xt_time.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 7.4 KB | 7.4 KB | +0 B | system |
| `/lib/modules/xt_u32.ko` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 6.3 KB | 6.3 KB | +0 B | system |
| `/lib64/android.hardware.keymaster@3.0.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 164.3 KB | 164.3 KB | +0 B | system |
| `/lib64/android.hardware.keymaster@4.0.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 193.9 KB | 193.9 KB | +0 B | system |
| `/lib64/camera/plugins/2d/libdcam_2d_hw.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 20.4 KB | 20.4 KB | +0 B | system |
| `/lib64/camera/plugins/2d/libdcam_null_2d.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.6 KB | 7.6 KB | +0 B | system |
| `/lib64/camera/plugins/adj/libdcam_cp_adj.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 589.8 KB | 589.8 KB | +0 B | system |
| `/lib64/camera/plugins/cnn_eng/libdcam_cnn_process_eng.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.2 KB | 12.2 KB | +0 B | system |
| `/lib64/camera/plugins/disp/libdcam_disp_e2_lcdc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 204.7 KB | 204.7 KB | +0 B | system |
| `/lib64/camera/plugins/disp/libdcam_disp_null.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 17.3 KB | 17.3 KB | +0 B | system |
| `/lib64/camera/plugins/disp/libdcam_disp_wayland.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 256.4 KB | 256.4 KB | +0 B | system |
| `/lib64/camera/plugins/disp/libdcam_disp_wayland_preview.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 196.5 KB | 196.5 KB | +0 B | system |
| `/lib64/camera/plugins/fcali/libdcam_fcali_loader_extri_compatible_fct_test_only.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 42.7 KB | 42.7 KB | +0 B | system |
| `/lib64/camera/plugins/fcali/libdcam_fcali_loader_extri_per_unit_fct_test_only.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 41.3 KB | 41.3 KB | +0 B | system |
| `/lib64/camera/plugins/fcali/libdcam_fcali_loader_imu_fct_test_only.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 26.5 KB | 26.5 KB | +0 B | system |
| `/lib64/camera/plugins/fcali/libdcam_fcali_loader_intri_compatible_fct_test_only.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 43.8 KB | 43.8 KB | +0 B | system |
| `/lib64/camera/plugins/fcali/libdcam_fcali_loader_intri_golden_fct_test_only.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 34.1 KB | 34.1 KB | +0 B | system |
| `/lib64/camera/plugins/fcali/libdcam_fcali_loader_intri_per_unit_fct_test_only.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 35.7 KB | 35.7 KB | +0 B | system |
| `/lib64/camera/plugins/hal/libdcam_cam_info_e2_hb722.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 92.7 KB | 92.7 KB | +0 B | system |
| `/lib64/camera/plugins/ienc/libdcam_ienc_jls.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 44.2 KB | 44.2 KB | +0 B | system |
| `/lib64/camera/plugins/ienc/libdcam_ienc_jpeg.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 25.5 KB | 25.5 KB | +0 B | system |
| `/lib64/camera/plugins/ienc/libdcam_ienc_sw.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 23.2 KB | 23.2 KB | +0 B | system |
| `/lib64/camera/plugins/libdcam_dsp_manager.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 20.3 KB | 20.3 KB | +0 B | system |
| `/lib64/camera/plugins/libdcam_plugins_AIO.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.9 MB | 3.9 MB | +0 B | system |
| `/lib64/camera/plugins/link_node/libdcam_container_cache_link_node.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 26.0 KB | 26.0 KB | +0 B | system |
| `/lib64/camera/plugins/pp_algo/libdcam_pp_e2_hiso.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 169.2 KB | 169.2 KB | +0 B | system |
| `/lib64/camera/plugins/pp_algo/libdcam_pp_rdns_grain.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 32.8 KB | 32.8 KB | +0 B | system |
| `/lib64/camera/plugins/shooter/libdcam_shooter_raw_reprocess.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 141.1 KB | 141.1 KB | +0 B | system |
| `/lib64/camera/plugins/shooter/libdcam_shooter_still_common.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 504.9 KB | 504.9 KB | +0 B | system |
| `/lib64/camera/plugins/shooter/libdcam_shooter_still_general.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 102.7 KB | 102.7 KB | +0 B | system |
| `/lib64/camera/plugins/shooter/libdcam_shooter_still_rawonly.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 101.2 KB | 101.2 KB | +0 B | system |
| `/lib64/camera/plugins/shooter/libdcam_shooter_still_x2d.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 363.6 KB | 363.6 KB | +0 B | system |
| `/lib64/camera/plugins/shooter/libdcam_shooter_video_single.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 231.2 KB | 231.2 KB | +0 B | system |
| `/lib64/camera/plugins/stream_filter/libdcam_dng_md_pack_stream_filter.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 41.4 KB | 41.4 KB | +0 B | system |
| `/lib64/camera/plugins/stream_filter/libdcam_dsp_pre_process_calib_stream_filter.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 64.6 KB | 64.6 KB | +0 B | system |
| `/lib64/camera/plugins/stream_filter/libdcam_meta_convert_stream_filter.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 23.9 KB | 23.9 KB | +0 B | system |
| `/lib64/camera/plugins/stream_filter/libdcam_pdaf_stream_filter.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.3 KB | 24.3 KB | +0 B | system |
| `/lib64/camera/plugins/stream_filter/libdcam_x2d_ml_stream_filter.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 68.4 KB | 68.4 KB | +0 B | system |
| `/lib64/camera/plugins/stream_filter/libdcam_x2dii_tof_stream_filter.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 92.2 KB | 92.2 KB | +0 B | system |
| `/lib64/camera/plugins/stream_filter/libptp_lv_eng.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 39.1 KB | 39.1 KB | +0 B | system |
| `/lib64/camera/plugins/venc/libdcam_venc_h26x.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 87.4 KB | 87.4 KB | +0 B | system |
| `/lib64/camera/plugins/venc/libdcam_venc_prores.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 82.4 KB | 82.4 KB | +0 B | system |
| `/lib64/camera/plugins/venc/libdcam_venc_proresraw.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 130.4 KB | 130.4 KB | +0 B | system |
| `/lib64/camera/plugins/writer/libdcam_dng_file_writer.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 167.9 KB | 167.9 KB | +0 B | system |
| `/lib64/camera/plugins/writer/libdcam_jpeg_file_writer.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 131.0 KB | 131.0 KB | +0 B | system |
| `/lib64/gstreamer/libgstbase.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 481.5 KB | 481.5 KB | -8 B | system |
| `/lib64/gstreamer/libgstmemory.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 15.0 KB | 15.0 KB | +0 B | system |
| `/lib64/gstreamer/libgstreamer.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 1.3 MB | 1.3 MB | +0 B | system |
| `/lib64/gstreamer/libgstvideo.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 896.6 KB | 896.6 KB | +0 B | system |
| `/lib64/ld-android.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.5 KB | 3.5 KB | +0 B | system |
| `/lib64/libAACdec.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 539.2 KB | 539.2 KB | +0 B | system |
| `/lib64/libAACenc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 593.8 KB | 593.8 KB | +0 B | system |
| `/lib64/libDownloadDataTrans.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 39.7 KB | 39.7 KB | +0 B | system |
| `/lib64/libEGL_POWERVR_ROGUE.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 65.6 KB | 65.6 KB | +0 B | system |
| `/lib64/libGLESv2_POWERVR_ROGUE.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.3 MB | 3.3 MB | +0 B | system |
| `/lib64/libIMGegl.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 514.3 KB | 514.3 KB | +0 B | system |
| `/lib64/libMediaBase.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 153.0 KB | 153.0 KB | +0 B | system |
| `/lib64/libMediaPipeBuilder.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 194.5 KB | 194.5 KB | +0 B | system |
| `/lib64/libMediaServerCommon.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 602.2 KB | 602.2 KB | +0 B | system |
| `/lib64/libMessageTransport.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 41.0 KB | 41.0 KB | +0 B | system |
| `/lib64/libOmxCore.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 232.1 KB | 232.1 KB | +0 B | system |
| `/lib64/libOmxDuss.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 97.6 KB | 97.6 KB | +0 B | system |
| `/lib64/libOmxGraph.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 95.4 KB | 95.4 KB | +0 B | system |
| `/lib64/libOmxPlayer.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 681.2 KB | 681.2 KB | +0 B | system |
| `/lib64/libPltMediaPlayer.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 99.8 KB | 99.8 KB | +0 B | system |
| `/lib64/libPltMediaPlayerServer.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 108.1 KB | 108.1 KB | +0 B | system |
| `/lib64/libQt6Concurrent.so.6` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 18.8 KB | 18.8 KB | +0 B | system |
| `/lib64/libQt6Core.so.6` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.2 MB | 6.2 MB | +0 B | system |
| `/lib64/libQt6DBus.so.6` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 772.9 KB | 772.9 KB | +0 B | system |
| `/lib64/libQt6HttpServer.so.6` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 139.2 KB | 139.2 KB | +0 B | system |
| `/lib64/libQt6Network.so.6` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 MB | 1.5 MB | +0 B | system |
| `/lib64/libQt6SerialPort.so.6` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 123.6 KB | 123.6 KB | +0 B | system |
| `/lib64/libQt6StateMachine.so.6` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 312.7 KB | 312.7 KB | +0 B | system |
| `/lib64/libQt6WebSockets.so.6` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 180.8 KB | 180.8 KB | +0 B | system |
| `/lib64/lib_cam_acc_base.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 27.5 KB | 27.5 KB | +0 B | system |
| `/lib64/lib_eigen.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 93.9 KB | 93.9 KB | +0 B | system |
| `/lib64/lib_frog_hal.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 482.2 KB | 482.2 KB | +0 B | system |
| `/lib64/lib_gdc_creategrid.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 36.9 KB | 36.9 KB | +0 B | system |
| `/lib64/lib_hal_dcam_gdc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 50.0 KB | 50.0 KB | +0 B | system |
| `/lib64/lib_hal_dcam_ycc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.4 KB | 24.4 KB | +0 B | system |
| `/lib64/lib_hal_gdc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 13.6 KB | 13.6 KB | +0 B | system |
| `/lib64/lib_hal_hardlink.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 29.4 KB | 29.4 KB | +0 B | system |
| `/lib64/lib_hal_mctf.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 45.8 KB | 45.8 KB | +0 B | system |
| `/lib64/lib_hal_stitch.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 52.6 KB | 52.6 KB | +0 B | system |
| `/lib64/lib_j2kenc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 25.7 KB | 25.7 KB | +0 B | system |
| `/lib64/lib_ljcodec.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 26.3 KB | 26.3 KB | +0 B | system |
| `/lib64/lib_mdev.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 88.6 KB | 88.6 KB | +0 B | system |
| `/lib64/lib_mediactl.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 33.4 KB | 33.4 KB | +0 B | system |
| `/lib64/lib_msdec.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 17.8 KB | 17.8 KB | +0 B | system |
| `/lib64/lib_msenc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 65.1 KB | 65.1 KB | +0 B | system |
| `/lib64/lib_prores_enc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 31.9 KB | 31.9 KB | +0 B | system |
| `/lib64/lib_usb_transfer.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 172.8 KB | 172.8 KB | +0 B | system |
| `/lib64/lib_vc_decoder.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 543.1 KB | 543.1 KB | +0 B | system |
| `/lib64/lib_vc_encoder.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 583.8 KB | 583.8 KB | +0 B | system |
| `/lib64/libaaa.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 7.5 MB | 7.5 MB | +928 B | system |
| `/lib64/libadaps_swift_decode.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 400.4 KB | 400.4 KB | +0 B | system |
| `/lib64/libadev_interface.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 78.4 KB | 78.4 KB | +0 B | system |
| `/lib64/libadj_base.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 43.9 KB | 43.9 KB | +0 B | system |
| `/lib64/libadsb_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.1 KB | 8.1 KB | +0 B | system |
| `/lib64/libaio.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.5 KB | 6.5 KB | +0 B | system |
| `/lib64/libalgo_share.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 738.0 KB | 738.0 KB | +0 B | system |
| `/lib64/libamt_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 75.2 KB | 75.2 KB | +0 B | system |
| `/lib64/libapuapi.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.0 KB | 6.0 KB | +0 B | system |
| `/lib64/libaudioclient.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 57.0 KB | 57.0 KB | +0 B | system |
| `/lib64/libaudioservice.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 331.9 KB | 331.9 KB | +0 B | system |
| `/lib64/libavcodec.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.7 MB | 2.7 MB | +0 B | system |
| `/lib64/libavfilter.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 178.5 KB | 178.5 KB | +0 B | system |
| `/lib64/libavformat.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 600.1 KB | 600.1 KB | +0 B | system |
| `/lib64/libavutil.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 293.1 KB | 293.1 KB | +0 B | system |
| `/lib64/libbacktrace.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 94.2 KB | 94.2 KB | +0 B | system |
| `/lib64/libbase.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 62.8 KB | 62.8 KB | +0 B | system |
| `/lib64/libbinder.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 598.1 KB | 598.1 KB | +0 B | system |
| `/lib64/libblackbox_test.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 685.8 KB | 685.8 KB | +8 B | system |
| `/lib64/libbufferque.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.7 KB | 24.7 KB | +0 B | system |
| `/lib64/libc++.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 848.6 KB | 848.6 KB | +0 B | system |
| `/lib64/libc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 MB | 1.1 MB | +0 B | system |
| `/lib64/libc2d_eng.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 11.1 KB | 11.1 KB | +0 B | system |
| `/lib64/libcairo.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1,002.4 KB | 1,002.4 KB | +0 B | system |
| `/lib64/libcam_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 40.6 KB | 40.6 KB | +0 B | system |
| `/lib64/libcap.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 18.3 KB | 18.3 KB | +0 B | system |
| `/lib64/libcgroup_hal.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 17.3 KB | 17.3 KB | +0 B | system |
| `/lib64/libcgrouprc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 10.5 KB | 10.5 KB | +0 B | system |
| `/lib64/libclang_rt.asan-aarch64-android.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 792.4 KB | 792.4 KB | +0 B | system |
| `/lib64/libclang_rt.ubsan_standalone-aarch64-android.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 871.0 KB | 871.0 KB | +0 B | system |
| `/lib64/libcloud_ctrl.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 247.2 KB | 247.1 KB | -32 B | system |
| `/lib64/libcnntk_cbb.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 850.6 KB | 850.6 KB | +0 B | system |
| `/lib64/libcodec_debug_hub.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 86.3 KB | 86.3 KB | +0 B | system |
| `/lib64/libcodec_heif.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 127.3 KB | 127.3 KB | +0 B | system |
| `/lib64/libcrypto.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 MB | 1.1 MB | +0 B | system |
| `/lib64/libcrypto_lib.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 394.0 KB | 394.0 KB | +0 B | system |
| `/lib64/libcrypto_utils.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.9 KB | 6.9 KB | +0 B | system |
| `/lib64/libcurl.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 350.2 KB | 350.2 KB | +0 B | system |
| `/lib64/libcutils.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 70.1 KB | 70.1 KB | +0 B | system |
| `/lib64/libdbus.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 513.1 KB | 513.1 KB | +0 B | system |
| `/lib64/libdcam_adj_product.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.1 KB | 5.1 KB | +0 B | system |
| `/lib64/libdcam_audio_frwk.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 399.3 KB | 399.3 KB | +0 B | system |
| `/lib64/libdcam_base.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.9 MB | 1.9 MB | +0 B | system |
| `/lib64/libdcam_base_test_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.2 KB | 7.2 KB | +0 B | system |
| `/lib64/libdcam_capture_strategy.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 73.8 KB | 73.8 KB | +0 B | system |
| `/lib64/libdcam_chip_port.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 18.0 KB | 18.0 KB | +0 B | system |
| `/lib64/libdcam_cs_cbb.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 676.4 KB | 676.4 KB | +0 B | system |
| `/lib64/libdcam_ddr_trace.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 15.1 KB | 15.1 KB | +0 B | system |
| `/lib64/libdcam_demuxer.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 63.8 KB | 63.8 KB | +0 B | system |
| `/lib64/libdcam_dump_register.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 36.9 KB | 36.9 KB | +0 B | system |
| `/lib64/libdcam_duss_protocol_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 507.6 KB | 507.6 KB | +0 B | system |
| `/lib64/libdcam_e2_idm.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 23.0 KB | 23.0 KB | +0 B | system |
| `/lib64/libdcam_event_client_pool.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 28.8 KB | 28.8 KB | +0 B | system |
| `/lib64/libdcam_extention_node_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 32.9 KB | 32.9 KB | +0 B | system |
| `/lib64/libdcam_fcali.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.8 MB | 3.8 MB | +0 B | system |
| `/lib64/libdcam_fcali_base.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.3 MB | 2.3 MB | +0 B | system |
| `/lib64/libdcam_fnm.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 100.0 KB | 100.0 KB | +0 B | system |
| `/lib64/libdcam_fnm_ent2.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 MB | 1.2 MB | +0 B | system |
| `/lib64/libdcam_frwk.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.4 MB | 3.4 MB | +0 B | system |
| `/lib64/libdcam_hook.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 71.7 KB | 71.7 KB | +0 B | system |
| `/lib64/libdcam_image_file_writer_base.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 350.9 KB | 350.9 KB | +0 B | system |
| `/lib64/libdcam_iq_module.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 126.3 KB | 126.3 KB | +0 B | system |
| `/lib64/libdcam_liveview_transmit_ctrl.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 157.9 KB | 157.9 KB | +0 B | system |
| `/lib64/libdcam_media.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 74.4 KB | 74.4 KB | +0 B | system |
| `/lib64/libdcam_media_file_mgr.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 163.1 KB | 163.1 KB | +0 B | system |
| `/lib64/libdcam_media_file_mgr_service.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 237.1 KB | 237.1 KB | +0 B | system |
| `/lib64/libdcam_meta_convert.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 82.1 KB | 82.1 KB | +0 B | system |
| `/lib64/libdcam_metadata_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 44.7 KB | 44.7 KB | +0 B | system |
| `/lib64/libdcam_muxer.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 867.2 KB | 867.2 KB | +0 B | system |
| `/lib64/libdcam_muxer_engine.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 57.7 KB | 57.7 KB | +0 B | system |
| `/lib64/libdcam_observer.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 26.2 KB | 26.2 KB | +0 B | system |
| `/lib64/libdcam_pbdev.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 139.8 KB | 139.8 KB | +0 B | system |
| `/lib64/libdcam_pdmonitor.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 70.9 KB | 70.9 KB | +0 B | system |
| `/lib64/libdcam_pp.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.5 MB | 2.5 MB | +0 B | system |
| `/lib64/libdcam_pp_base.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 564.4 KB | 564.4 KB | +0 B | system |
| `/lib64/libdcam_product_filter_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.5 KB | 12.5 KB | +0 B | system |
| `/lib64/libdcam_protobuf_dbginfo.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 197.4 KB | 197.4 KB | +0 B | system |
| `/lib64/libdcam_protobuf_metadata.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 347.8 KB | 347.8 KB | +0 B | system |
| `/lib64/libdcam_remuxer.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 25.5 KB | 25.5 KB | +0 B | system |
| `/lib64/libdcam_resource_package_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 232.6 KB | 232.6 KB | +0 B | system |
| `/lib64/libdcam_scap_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 127.0 KB | 127.0 KB | +0 B | system |
| `/lib64/libdcam_shooter_base_still.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 238.9 KB | 238.9 KB | +0 B | system |
| `/lib64/libdcam_simu_vreg_loader.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 21.3 KB | 21.3 KB | +0 B | system |
| `/lib64/libdcam_storage.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 91.6 KB | 91.6 KB | +0 B | system |
| `/lib64/libdcam_unit_test_template.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 153.6 KB | 153.6 KB | +0 B | system |
| `/lib64/libdcam_usm_v2.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 472.2 KB | 472.2 KB | +0 B | system |
| `/lib64/libdcamecg_process.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 14.9 KB | 14.9 KB | +0 B | system |
| `/lib64/libdebuggerd_client.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 16.9 KB | 16.9 KB | +0 B | system |
| `/lib64/libdfb_utils.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.4 KB | 12.4 KB | +0 B | system |
| `/lib64/libdiskconfig.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 17.8 KB | 17.8 KB | +0 B | system |
| `/lib64/libdisp_eng.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 25.4 KB | 25.4 KB | +0 B | system |
| `/lib64/libdisplay-server.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 134.8 KB | 134.8 KB | +0 B | system |
| `/lib64/libdl.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.7 KB | 9.7 KB | +0 B | system |
| `/lib64/libdmabufheap.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 38.2 KB | 38.2 KB | +0 B | system |
| `/lib64/libdsp_frwk.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 157.3 KB | 157.3 KB | +0 B | system |
| `/lib64/libduml_async_remux.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 614.0 KB | 614.0 KB | -8 B | system |
| `/lib64/libduml_audio.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 266.9 KB | 266.9 KB | +0 B | system |
| `/lib64/libduml_bb_struct.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.6 KB | 6.6 KB | +0 B | system |
| `/lib64/libduml_databuffer.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 118.0 KB | 118.0 KB | +0 B | system |
| `/lib64/libduml_dn.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.9 KB | 9.9 KB | +0 B | system |
| `/lib64/libduml_dsocket.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 13.1 KB | 13.1 KB | +0 B | system |
| `/lib64/libduml_f2d.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.1 KB | 7.1 KB | +0 B | system |
| `/lib64/libduml_fastrtps.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.4 MB | 6.4 MB | +0 B | system |
| `/lib64/libduml_fb.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 46.1 KB | 46.1 KB | +0 B | system |
| `/lib64/libduml_ffremux.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 37.2 KB | 37.2 KB | +0 B | system |
| `/lib64/libduml_frwk.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.6 MB | 2.6 MB | +0 B | system |
| `/lib64/libduml_frwk_v1_struct.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.4 KB | 8.4 KB | +0 B | system |
| `/lib64/libduml_hal.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 930.4 KB | 930.4 KB | +0 B | system |
| `/lib64/libduml_hal_cam.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 MB | 1.5 MB | +0 B | system |
| `/lib64/libduml_mux_databuffer.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 26.2 KB | 26.2 KB | +0 B | system |
| `/lib64/libduml_orte.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 155.8 KB | 155.8 KB | +0 B | system |
| `/lib64/libduml_osal.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 91.6 KB | 91.6 KB | +0 B | system |
| `/lib64/libduml_payload.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 23.1 KB | 23.1 KB | +0 B | system |
| `/lib64/libduml_ptp.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 73.3 KB | 73.3 KB | +0 B | system |
| `/lib64/libduml_rpc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 32.6 KB | 32.6 KB | +0 B | system |
| `/lib64/libduml_shineIO.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 135.9 KB | 135.9 KB | +0 B | system |
| `/lib64/libduml_util.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 843.5 KB | 843.5 KB | +0 B | system |
| `/lib64/libduml_vcodec.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 354.4 KB | 354.4 KB | +0 B | system |
| `/lib64/libdynamic_roi_cbb.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 814.5 KB | 814.5 KB | +0 B | system |
| `/lib64/libeglimage.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 19.0 KB | 19.0 KB | +0 B | system |
| `/lib64/libevdev.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 72.2 KB | 72.2 KB | +0 B | system |
| `/lib64/libewbsp_usbeng.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 13.9 KB | 13.9 KB | +0 B | system |
| `/lib64/libexec_weston.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.2 MB | 3.2 MB | +0 B | system |
| `/lib64/libext2_blkid.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 46.3 KB | 46.3 KB | +0 B | system |
| `/lib64/libext2_com_err.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 10.7 KB | 10.7 KB | +0 B | system |
| `/lib64/libext2_e2p.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 29.2 KB | 29.2 KB | +0 B | system |
| `/lib64/libext2_misc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 15.5 KB | 15.5 KB | +0 B | system |
| `/lib64/libext2_quota.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 56.1 KB | 56.1 KB | +0 B | system |
| `/lib64/libext2_uuid.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 13.7 KB | 13.7 KB | +0 B | system |
| `/lib64/libext2fs.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 281.9 KB | 281.9 KB | +0 B | system |
| `/lib64/libext4_utils.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 20.0 KB | 20.0 KB | +0 B | system |
| `/lib64/libf2fs_sparseblock.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 15.5 KB | 15.5 KB | +0 B | system |
| `/lib64/libfacex_cbb.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 746.5 KB | 746.5 KB | +0 B | system |
| `/lib64/libfast2d.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 40.0 KB | 40.0 KB | +0 B | system |
| `/lib64/libfast2d_utils.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 35.6 KB | 35.6 KB | +0 B | system |
| `/lib64/libflow_trace.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 32.1 KB | 32.1 KB | +0 B | system |
| `/lib64/libfw_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 15.4 KB | 15.4 KB | +0 B | system |
| `/lib64/libfw_util_ca.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 14.1 KB | 14.1 KB | +0 B | system |
| `/lib64/libfw_verify_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 11.3 KB | 11.3 KB | +0 B | system |
| `/lib64/libgbm.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 114.5 KB | 114.5 KB | +0 B | system |
| `/lib64/libgip.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 1,023.2 KB | 1,023.2 KB | -8 B | system |
| `/lib64/libgip_duss.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 40.3 KB | 40.3 KB | +0 B | system |
| `/lib64/libgip_filter_lab.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 69.4 KB | 69.4 KB | +8 B | system |
| `/lib64/libgip_filter_statistics.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 345.5 KB | 345.5 KB | -16 B | system |
| `/lib64/libgles_utils.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 17.5 KB | 17.5 KB | +0 B | system |
| `/lib64/libglib.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 MB | 1.1 MB | +0 B | system |
| `/lib64/libglslcompiler.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.6 MB | 1.6 MB | +0 B | system |
| `/lib64/libgmodule.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.5 KB | 12.5 KB | +0 B | system |
| `/lib64/libgobject.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 305.5 KB | 305.5 KB | +0 B | system |
| `/lib64/libhardware.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.1 KB | 7.1 KB | +0 B | system |
| `/lib64/libhardware_legacy.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.1 KB | 8.1 KB | +0 B | system |
| `/lib64/libheif.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 MB | 1.0 MB | +0 B | system |
| `/lib64/libhidlbase.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 131.9 KB | 131.9 KB | +0 B | system |
| `/lib64/libhidltransport.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 437.2 KB | 437.2 KB | +0 B | system |
| `/lib64/libhwbinder.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 149.2 KB | 149.2 KB | +0 B | system |
| `/lib64/libimu_cali_fusion.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 45.9 KB | 45.9 KB | +0 B | system |
| `/lib64/libinterconnect_static_cap.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.8 KB | 6.8 KB | +0 B | system |
| `/lib64/libion.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 10.1 KB | 10.1 KB | +0 B | system |
| `/lib64/libiprouteutil.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 109.4 KB | 109.4 KB | +0 B | system |
| `/lib64/libjnigraphics.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 4.9 KB | 4.9 KB | +0 B | system |
| `/lib64/libjpeg.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 241.4 KB | 241.4 KB | +0 B | system |
| `/lib64/libjxr.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 48.1 KB | 48.1 KB | +0 B | system |
| `/lib64/libjxr_container.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 36.3 KB | 36.3 KB | +0 B | system |
| `/lib64/libkcapi.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 33.7 KB | 33.7 KB | +0 B | system |
| `/lib64/libkeymaster4support.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 160.6 KB | 160.6 KB | +0 B | system |
| `/lib64/libkeystore-engine.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 67.4 KB | 67.4 KB | +0 B | system |
| `/lib64/libkeystore_aidl.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 137.9 KB | 137.9 KB | +0 B | system |
| `/lib64/libkeystore_binder.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 135.5 KB | 135.5 KB | +0 B | system |
| `/lib64/libkeystore_parcelables.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 69.0 KB | 69.0 KB | +0 B | system |
| `/lib64/libkeyutils.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.1 KB | 5.1 KB | +0 B | system |
| `/lib64/libkpt_tk_cbb.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 338.5 KB | 338.5 KB | +0 B | system |
| `/lib64/liblog.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 96.5 KB | 96.5 KB | +0 B | system |
| `/lib64/liblog_denied.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.9 KB | 7.9 KB | +0 B | system |
| `/lib64/liblog_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 63.2 KB | 63.2 KB | +0 B | system |
| `/lib64/liblogcat.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 57.5 KB | 57.5 KB | +0 B | system |
| `/lib64/liblogwrap.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 11.5 KB | 11.5 KB | +0 B | system |
| `/lib64/liblw_compositor.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 128.4 KB | 128.4 KB | +0 B | system |
| `/lib64/liblz4.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 89.1 KB | 89.1 KB | +0 B | system |
| `/lib64/liblzma.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 160.9 KB | 160.9 KB | +0 B | system |
| `/lib64/libm.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 230.4 KB | 230.4 KB | +0 B | system |
| `/lib64/libmctf_comm.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 20.4 KB | 20.4 KB | +0 B | system |
| `/lib64/libmedia_player_remote.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 21.8 KB | 21.8 KB | +0 B | system |
| `/lib64/libmedia_player_service.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 89.7 KB | 89.7 KB | +0 B | system |
| `/lib64/libmediabinder.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 141.2 KB | 141.2 KB | +0 B | system |
| `/lib64/libmemunreachable.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 177.5 KB | 177.5 KB | +0 B | system |
| `/lib64/libmot_cbb.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.8 MB | 1.8 MB | +0 B | system |
| `/lib64/libnanopb-proto3-32bit.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.3 KB | 24.3 KB | +0 B | system |
| `/lib64/libnetlink.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 23.1 KB | 23.1 KB | +0 B | system |
| `/lib64/libnl.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 130.9 KB | 130.9 KB | +0 B | system |
| `/lib64/libnn_framework.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.7 MB | 1.7 MB | +0 B | system |
| `/lib64/libopencv_java3.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 17.9 MB | 17.9 MB | +0 B | system |
| `/lib64/libopencv_world.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 16.1 MB | 16.1 MB | +0 B | system |
| `/lib64/liborc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 253.5 KB | 253.5 KB | +0 B | system |
| `/lib64/libpackagelistparser.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.8 KB | 7.8 KB | +0 B | system |
| `/lib64/libpagemap.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 14.0 KB | 14.0 KB | +0 B | system |
| `/lib64/libpcre.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 112.6 KB | 112.6 KB | +0 B | system |
| `/lib64/libpcre2.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 138.1 KB | 138.1 KB | +0 B | system |
| `/lib64/libpcrecpp.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 31.4 KB | 31.4 KB | +0 B | system |
| `/lib64/libperf_trace.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 82.4 KB | 82.4 KB | +0 B | system |
| `/lib64/libperfetto_c.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.6 MB | 2.6 MB | +0 B | system |
| `/lib64/libperfmgr.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 196.0 KB | 196.0 KB | +0 B | system |
| `/lib64/libplist.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 101.9 KB | 101.9 KB | +0 B | system |
| `/lib64/libpng.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 253.8 KB | 253.8 KB | +0 B | system |
| `/lib64/libpoa_cbb.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 446.4 KB | 446.4 KB | +0 B | system |
| `/lib64/libpose3d_cbb.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 262.5 KB | 262.5 KB | +0 B | system |
| `/lib64/libpower_mode_table_default.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.4 KB | 6.4 KB | +0 B | system |
| `/lib64/libprocessgroup.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 255.0 KB | 255.0 KB | +0 B | system |
| `/lib64/libprocessgroup_setup.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 140.0 KB | 140.0 KB | +0 B | system |
| `/lib64/libprocinfo.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 11.0 KB | 11.0 KB | +0 B | system |
| `/lib64/libprof_utils.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.6 KB | 24.6 KB | +0 B | system |
| `/lib64/libprotobuf-cpp-lite.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 260.1 KB | 260.1 KB | +0 B | system |
| `/lib64/libproxy_nn_client.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 53.2 KB | 53.2 KB | +0 B | system |
| `/lib64/libpwirisPCSce.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 329.8 KB | 329.8 KB | +0 B | system |
| `/lib64/libpwirismcfcheck.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 13.8 KB | 13.8 KB | +0 B | system |
| `/lib64/libpwirispq.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 975.0 KB | 975.0 KB | +0 B | system |
| `/lib64/libpyrd_gen_comm.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 170.9 KB | 170.9 KB | +0 B | system |
| `/lib64/libquicklz.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.8 KB | 8.8 KB | +0 B | system |
| `/lib64/librcam.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 5.6 MB | 5.6 MB | -48 B | system |
| `/lib64/libreg_dump_api.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.8 KB | 7.8 KB | +0 B | system |
| `/lib64/libreid_cbb.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.0 MB | 1.0 MB | +0 B | system |
| `/lib64/librtos.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.0 KB | 7.0 KB | +0 B | system |
| `/lib64/libsecure.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 431.3 KB | 431.2 KB | -24 B | system |
| `/lib64/libselinux.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 92.6 KB | 92.6 KB | +0 B | system |
| `/lib64/libsensor_imx06a.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 324.0 KB | 324.0 KB | +0 B | system |
| `/lib64/libsensor_imx577.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 105.0 KB | 105.0 KB | +0 B | system |
| `/lib64/libsensor_imx861.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 239.0 KB | 239.0 KB | +0 B | system |
| `/lib64/libsensor_imx989.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 274.9 KB | 274.9 KB | +0 B | system |
| `/lib64/libsensor_ov48c40.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 718.6 KB | 718.6 KB | +0 B | system |
| `/lib64/libsensor_ov68a40.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 533.5 KB | 533.5 KB | +0 B | system |
| `/lib64/libsensor_phy.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 277.0 KB | 277.0 KB | +0 B | system |
| `/lib64/libsepol.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 777.2 KB | 777.2 KB | +0 B | system |
| `/lib64/libsparse.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 28.8 KB | 28.8 KB | +0 B | system |
| `/lib64/libsqlite.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 MB | 1.1 MB | +0 B | system |
| `/lib64/libsqlite3pp.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 71.8 KB | 71.8 KB | +0 B | system |
| `/lib64/libsrv_um.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 705.9 KB | 705.9 KB | +0 B | system |
| `/lib64/libssl.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 312.2 KB | 312.2 KB | +0 B | system |
| `/lib64/libsuspend.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 13.3 KB | 13.3 KB | +0 B | system |
| `/lib64/libswresample.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 95.5 KB | 95.5 KB | +0 B | system |
| `/lib64/libsync.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.6 KB | 7.6 KB | +0 B | system |
| `/lib64/libsysmode_util.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 78.8 KB | 78.8 KB | +0 B | system |
| `/lib64/libsysutils.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 40.2 KB | 40.2 KB | +0 B | system |
| `/lib64/libteec.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 12.7 KB | 12.7 KB | +0 B | system |
| `/lib64/libtest_cam.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 361.6 KB | 361.6 KB | +0 B | system |
| `/lib64/libtinyalsa.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 36.1 KB | 36.1 KB | +0 B | system |
| `/lib64/libunrd.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 24.3 KB | 24.3 KB | +0 B | system |
| `/lib64/libunwind.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 100.8 KB | 100.8 KB | +0 B | system |
| `/lib64/libunwindstack.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 318.8 KB | 318.8 KB | +0 B | system |
| `/lib64/libupgrade_common.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 74.6 KB | 74.6 KB | +0 B | system |
| `/lib64/libupgrade_commu_demo.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 45.6 KB | 45.6 KB | +0 B | system |
| `/lib64/libupgrade_communication.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 16.8 KB | 16.8 KB | +0 B | system |
| `/lib64/libupgrade_core_test.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 39.6 KB | 39.6 KB | +0 B | system |
| `/lib64/libupgrade_data_ota.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 43.0 KB | 43.0 KB | +0 B | system |
| `/lib64/libupgrade_event.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 6.8 KB | 6.8 KB | +0 B | system |
| `/lib64/libupgrade_init.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 59.6 KB | 59.6 KB | +0 B | system |
| `/lib64/libupgrade_module_mngr.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 28.0 KB | 28.0 KB | +0 B | system |
| `/lib64/libupgrade_register.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 23.8 KB | 23.8 KB | +0 B | system |
| `/lib64/libupgrade_status_control.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.7 KB | 9.7 KB | +0 B | system |
| `/lib64/libupgrade_status_push.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 29.6 KB | 29.6 KB | +0 B | system |
| `/lib64/libupgrade_upgrade.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 351.7 KB | 351.7 KB | +0 B | system |
| `/lib64/liburing.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 8.0 KB | 8.0 KB | +0 B | system |
| `/lib64/libusb.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 100.2 KB | 100.2 KB | +0 B | system |
| `/lib64/libusbmuxd.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 41.6 KB | 41.6 KB | +0 B | system |
| `/lib64/libusc.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.1 MB | 3.1 MB | +0 B | system |
| `/lib64/libutils.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 113.0 KB | 113.0 KB | +0 B | system |
| `/lib64/libutilscallstack.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 20.0 KB | 20.0 KB | +0 B | system |
| `/lib64/libvision_cnn.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 11.7 KB | 11.7 KB | +0 B | system |
| `/lib64/libvision_vcr.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 20.5 KB | 20.5 KB | +0 B | system |
| `/lib64/libvndksupport.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 5.5 KB | 5.5 KB | +0 B | system |
| `/lib64/libwayland-client.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 61.7 KB | 61.7 KB | +0 B | system |
| `/lib64/libwayland-cursor.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 84.6 KB | 84.6 KB | +0 B | system |
| `/lib64/libwayland-egl.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 83.1 KB | 83.1 KB | +0 B | system |
| `/lib64/libweston.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.5 MB | 1.5 MB | +0 B | system |
| `/lib64/libwirelessmicclient.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 10.2 KB | 10.2 KB | +0 B | system |
| `/lib64/libwl_codec.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 226.1 KB | 226.1 KB | +0 B | system |
| `/lib64/libwlm.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 356.0 KB | 356.0 KB | +0 B | system |
| `/lib64/libwlm_liveview.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 47.2 KB | 47.2 KB | +0 B | system |
| `/lib64/libxkbcommon.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 250.4 KB | 250.4 KB | +0 B | system |
| `/lib64/libxml2.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 MB | 1.2 MB | +0 B | system |
| `/lib64/libz.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 105.2 KB | 105.2 KB | +0 B | system |
| `/lib64/qt/lib/fonts/DroidSansFallback.ttf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.9 MB | 2.9 MB | +0 B | system |
| `/lib64/qt/lib/fonts/DroidSansJapanese.ttf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 MB | 1.1 MB | +0 B | system |
| `/lib64/qt/lib/fonts/HSSans_Bold.ttf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 101.0 KB | 101.0 KB | +0 B | system |
| `/lib64/qt/lib/fonts/HSSans_Medium.ttf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 103.1 KB | 103.1 KB | +0 B | system |
| `/lib64/qt/lib/fonts/HSSans_Regular.ttf` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 102.5 KB | 102.5 KB | +0 B | system |
| `/lib64/weston/eagle-backend.so` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.4 MB | 2.4 MB | -8 B | system |
| `/lib64/weston/eagle-shell.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 107.3 KB | 107.3 KB | +0 B | system |
| `/lib64/wms_ipc_dsock.so` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 21.2 KB | 21.2 KB | +0 B | system |
| `/logo.bin` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.1 MB | 1.1 MB | +0 B | vendor |
| `/model/ml/pose2d_car.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.1 MB | 2.1 MB | +0 B | vendor |
| `/model/ml/pose2d_person.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.1 MB | 2.1 MB | +0 B | vendor |
| `/model/ml/pose2d_pet.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.0 MB | 2.0 MB | +0 B | vendor |
| `/model/ml/reid.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.5 MB | 2.5 MB | +0 B | vendor |
| `/model/ml/reid_negative_90.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 1.8 MB | 1.8 MB | +0 B | vendor |
| `/model/ml/reid_positive_90.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 1.8 MB | 1.8 MB | +0 B | vendor |
| `/model/ml/release_lfe_20240929_e2_47c22e41-e10_320w_320h.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 229.1 KB | 229.1 KB | +0 B | vendor |
| `/model/ml/search.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 803.1 KB | 803.1 KB | +0 B | vendor |
| `/model/ml/search_negative_90.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 803.2 KB | 803.2 KB | +0 B | vendor |
| `/model/ml/search_positive_90.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 803.2 KB | 803.2 KB | +0 B | vendor |
| `/model/ml/template.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 627.5 KB | 627.5 KB | +0 B | vendor |
| `/model/ml/template_negative_90.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 627.9 KB | 627.9 KB | +0 B | vendor |
| `/model/ml/template_positive_90.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 628.7 KB | 628.7 KB | +0 B | vendor |
| `/model/ml/yolov8-n-car-n90.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.2 MB | 4.2 MB | +0 B | vendor |
| `/model/ml/yolov8-n-car-p90.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.2 MB | 4.2 MB | +0 B | vendor |
| `/model/ml/yolov8-n-car.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.2 MB | 4.2 MB | +0 B | vendor |
| `/model/ml/yolov8-n-person-n90.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.2 MB | 4.2 MB | +0 B | vendor |
| `/model/ml/yolov8-n-person-p90.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.2 MB | 4.2 MB | +0 B | vendor |
| `/model/ml/yolov8-n-person.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.2 MB | 4.2 MB | +0 B | vendor |
| `/model/ml/yolov8-n-pet-n90.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.0 MB | 4.0 MB | +0 B | vendor |
| `/model/ml/yolov8-n-pet-p90.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.0 MB | 4.0 MB | +0 B | vendor |
| `/model/ml/yolov8-n-pet.json.eng.enc` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 4.0 MB | 4.0 MB | +0 B | vendor |
| `/model/nnf/etc/proxy_nn_cfg.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.9 KB | 3.9 KB | +0 B | vendor |
| `/model/nnf/model/nnpd_depth.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 2.0 MB | 2.0 MB | +0 B | vendor |
| `/model/nnf/model/parsing.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 926.8 KB | 926.8 KB | +0 B | vendor |
| `/model/nnf/model/person_detection.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.5 MB | 3.5 MB | +0 B | vendor |
| `/model/nnf/model/skin_mask.json` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 3.0 MB | 3.0 MB | +0 B | vendor |
| `/product/build.prop` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 37 B | 37 B | +0 B | system |
| `/recovery-from-boot.p` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 2.6 MB | 2.6 MB | +82 B | system |
| `/ta/09db16c0-873b-4fed-b87ea5d2b86293a2.ta` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 190.6 KB | 190.6 KB | +0 B | vendor |
| `/ta/e91c9402-64a0-470f-88e7bf5d3c606b6a.ta` | ![CHANGED](https://img.shields.io/badge/-CHANGED-yellow) | 273.8 KB | 273.8 KB | +0 B | vendor |
| `/ueventd.rc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 687 B | 687 B | +0 B | vendor |
| `/usr/share/X11/xkb/compat/basic` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 914 B | 914 B | +0 B | system |
| `/usr/share/X11/xkb/keycodes/evdev` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.4 KB | 1.4 KB | +0 B | system |
| `/usr/share/X11/xkb/libxkbcommon-keycodes` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 914 B | 914 B | +0 B | system |
| `/usr/share/X11/xkb/rules/evdev` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 205 B | 205 B | +0 B | system |
| `/usr/share/X11/xkb/symbols/pc` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 973 B | 973 B | +0 B | system |
| `/usr/share/X11/xkb/symbols/srvr_ctrl` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 KB | 1.2 KB | +0 B | system |
| `/usr/share/X11/xkb/symbols/us` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.9 KB | 1.9 KB | +0 B | system |
| `/usr/share/X11/xkb/types/basic` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 607 B | 607 B | +0 B | system |
| `/usr/share/system-sound/af_focus_found.wav` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 46.7 KB | 46.7 KB | +0 B | system |
| `/usr/share/system-sound/af_focus_not_found.wav` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 67.3 KB | 67.3 KB | +0 B | system |
| `/usr/share/system-sound/exposure_finished.wav` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 35.5 KB | 35.5 KB | +0 B | system |
| `/usr/share/system-sound/selftimer_long_beep.wav` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 99.6 KB | 99.6 KB | +0 B | system |
| `/usr/share/system-sound/selftimer_short_beep.wav` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 43.3 KB | 43.3 KB | +0 B | system |
| `/usr/share/video/ftg.mp4` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 795.4 KB | 795.4 KB | +0 B | system |
| `/usr/share/zoneinfo/tzdata` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 488.8 KB | 488.8 KB | +0 B | system |
| `/xbin/busybox` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.9 MB | 1.9 MB | +0 B | system |
| `/xbin/latencytop` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 11.5 KB | 11.5 KB | +0 B | system |
| `/xbin/librank` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 13.6 KB | 13.6 KB | +0 B | system |
| `/xbin/mmc_utils` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 55.5 KB | 55.5 KB | +0 B | system |
| `/xbin/plt_update_engine` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 1.2 MB | 1.2 MB | +0 B | system |
| `/xbin/procmem` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 10.0 KB | 10.0 KB | +0 B | system |
| `/xbin/procrank` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 18.1 KB | 18.1 KB | +0 B | system |
| `/xbin/showmap` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 10.8 KB | 10.8 KB | +0 B | system |
| `/xbin/showslab` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 9.6 KB | 9.6 KB | +0 B | system |
| `/xbin/su` | ![UNCHANGED](https://img.shields.io/badge/-UNCHANGED-lightgrey) | 7.8 KB | 7.8 KB | +0 B | system |
</details>
