<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="趙瑋凱 Wei-Kai Chao：臺灣通、tw_road_planner、liftcate、pi_ai_*、antiVirs" src="assets/header-light.svg" width="100%">
</picture>

<br>

高中生，在台灣。喜歡把東西做到真的能用：手機 App、地圖與路線演算法、塞進小板子裡的系統，偶爾也寫寫資安工具。
寫程式以外的時間大多在騎公路車，或在 X-Plane / MSFS 裡飛。

## 路線

<table>
<tr>
<td width="50%" valign="top">

<img src="assets/line-blue.svg" height="12">&nbsp; **[臺灣通](https://github.com/RSMN574/APP)**

整合全台公車、捷運、臺鐵、高鐵、航班、YouBike、停車與路況的 Android App。

`Flutter` `Dart` · [下載 APK](https://github.com/RSMN574/APP/releases/latest)

</td>
<td width="50%" valign="top">

<img src="assets/line-green.svg" height="12">&nbsp; **[tw_road_planner](https://github.com/RSMN574/tw_road_planner)**

臺灣通的地圖與路線伺服器。全台 OSM 道路圖、RAPTOR 大眾運輸轉乘、即時路況與 GPS 導航，零依賴。

`Node.js` `OpenStreetMap` `TDX`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="assets/line-orange.svg" height="12">&nbsp; **[liftcate](https://github.com/RSMN574/liftcate)**

在約 80 KB RAM 的 ESP8266 上跑一個像 Linux 的系統：多使用者、POSIX shell、背景工作、`/proc`、迷你 Python。

`C++` `ESP8266` `LittleFS`

</td>
<td width="50%" valign="top">

<img src="assets/line-red.svg" height="12">&nbsp; **[antiVirs](https://github.com/RSMN574/antiVirs)**

Windows 資訊竊取程式的唯讀鑑識工具。不刪檔、不讀密碼，只收集痕跡，產出有證據、有分數的報告。

`PowerShell` `DFIR` · [Release](https://github.com/RSMN574/antiVirs/releases/latest)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="assets/line-purple.svg" height="12">&nbsp; **Raspberry Pi 5 支線**

[pi_ai_assistant](https://github.com/RSMN574/pi_ai_assistant)：離線語音助理（Sherpa-ONNX → Ollama / Qwen → Kokoro）<br>
[pi_ai_camera](https://github.com/RSMN574/pi_ai_camera)：C++ ONNX Runtime 跑 YOLOv8n，接伺服馬達追蹤

</td>
</tr>
</table>

## 臺灣通

<p>
  <img src="https://raw.githubusercontent.com/RSMN574/APP/master/docs/images/readme/onboarding_2.webp" width="19%" alt="公車即時到站與 YouBike">
  <img src="https://raw.githubusercontent.com/RSMN574/APP/master/docs/images/readme/onboarding_3.webp" width="19%" alt="路線規劃結果">
  <img src="https://raw.githubusercontent.com/RSMN574/APP/master/docs/images/readme/metro_map.webp" width="19%" alt="捷運路網圖">
  <img src="https://raw.githubusercontent.com/RSMN574/APP/master/docs/images/readme/thsr_fare.webp" width="19%" alt="高鐵時刻與票價">
  <img src="https://raw.githubusercontent.com/RSMN574/APP/master/docs/images/readme/onboarding_4.webp" width="19%" alt="收藏的路線">
</p>

## 在 ESP8266 上

```console
root@liftcate:~# python hello.py &
[12]
root@liftcate:~# for i in 1 2 3; do echo $((i * 10)); done
10
20
30
root@liftcate:~# dmesg | ai "這些開機訊息正常嗎？"
看起來都正常：檔案系統掛載成功、WiFi 已連線……
```

## 常用

`Dart` `Flutter` `Node.js` `C++` `Python` `PowerShell` `SQL` `Linux` `Raspberry Pi` `ESP8266`

<sub>大部分專案的說明都是中文；有問題或建議歡迎直接開 issue。</sub>
