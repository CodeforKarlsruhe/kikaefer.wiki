Prototype for OK LAB Karlsruhe

# M5StickV
[Docs](https://docs.m5stack.com/en/core/m5stickv), [50€](https://shop.m5stack.com/products/stickv)
Modell mit Display

# M5Stack UnitV2
[Docs](https://docs.m5stack.com/en/unit/unitv2) , [75€](https://shop.m5stack.com/products/unitv2-ai-camera-gc2145)
Modell mit Linux
- Integrierter Webserver läuft über: http://unitv2.py/
- [Nanodet](https://github.com/RangiLyu/nanodet): ``pip install pillow==9.0.0`` oder 8.0.0.
- https://pytorch.org/get-started/previous-versions/
- evtl Alternative: https://github.com/dog-qiuqiu/Yolo-Fastest
- [Framework docs](https://github.com/m5stack/UnitV2Framework)
  - [Example Notebook](https://docs.m5stack.com/en/quick_start/unitv2/jupyter_notebook)
    - [copy here](Example-Notebook-from-UnitV2-Distribution)
  - [OpenCV Docs](https://github.com/JimmyHHua/opencv_tutorials)
- [NCNN](https://github.com/Tencent/ncnn/wiki)
  - [Cross Compile](https://github.com/Tencent/ncnn/wiki/how-to-build#build-for-arm-cortex-a-family-with-cross-compiling)

- ![Schematics](https://static-cdn.m5stack.com/resource/docs/products/unit/unitv2_m12/unitv2_m12_sch_01.webp)

## Factory reset
 - Check info at [m5 Docs](https://docs.m5stack.com/en/quick_start/unitv2/update)
 - Download install file from https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/docs/firmware/UnitV2/M5UnitV2RootfsRecoveryPackage-09072021.zip
 - Follow web instructions to format SD card
 - Unzip recovery package
 - Follow extracted Readme to start recovery procedure

## Settings after resh install
### Network

```
# cat  /etc/hostapd.conf

interface=wlan1
bridge=br0

driver=nl80211
logger_syslog=-1
logger_syslog_level=2
logger_stdout=-1
logger_stdout_level=2
ctrl_interface=/var/run/hostapd
ctrl_interface_group=0
hw_mode=g
channel=6
beacon_int=100

wme_enabled=1

ieee80211n=1
ht_capab=[SHORT-GI-20][SHORT-GI-40][HT40+][HT40-][DSSS_CCK-40]

macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_passphrase=12345678
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
ssid=M5UV2_ae9f
```



