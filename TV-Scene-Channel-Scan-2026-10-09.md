# Channel Scan · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 15:09:15 +0800

![电视画面：Channel Scan](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Scan.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | Tuner Mode / Tuner Mode, Antenna |
| 当前窗口 | com.realtek.slices/com.realtek.tv.settings.ChannelScanActivity |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 116 |
| 可见文字项 | 17 |

屏幕文字：Channel Scan / Country/Region / AFGHANISTAN / Tuner Mode / Antenna / Antenna Auto Scan / Antenna Manual Scan / LCN / Auto Service Update / Cable / Satellite

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 2.95 s | 2.95 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 1.98 s | 1.97 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 11.17 s | 11.17 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 994 ms | 991 ms |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 11.20 s | 11.18 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 976 ms | 970 ms |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 991 ms | 987 ms |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 15:08:45 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.95 s** · 服务端总计：2.95 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 46.4 ms |
| `capture_tree` | 2900.4 ms |
| `summarize` | 0.5 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Scan-01-get_current_focus.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "status": "found",
  "node": {
    "class": "android.widget.LinearLayout",
    "package": "com.realtek.slices",
    "bounds": [
      70,
      423,
      750,
      554
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "Tuner Mode",
    "summary": "Antenna",
    "related_text": [
      "Tuner Mode, Antenna"
    ]
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 15:08:48 · 调用参数：`{}` · 状态：已返回

**调用总耗时：1.98 s** · 服务端总计：1.97 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.2 ms |
| `capture_tree` | 949.0 ms |
| `summarize` | 0.4 ms |
| `screenshot` | 929.4 ms |
| `mark` | 49.2 ms |
| `encode` | 0.2 ms |
| `save` | 0.8 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Scan-02-get_focus_screenshot.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "focus_found": true,
  "screenshot_captured": true,
  "focus_marked": true,
  "image_path": "[已脱敏]",
  "image_base64": "[截图已嵌入报告]"
}
```

</details>


## 3. get_screen_summary · a11y + dumpsys

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 15:08:50 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：11.17 s** · 服务端总计：11.17 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.8 ms |
| `capture_tree` | 11121.7 ms |
| `summarize` | 0.6 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Scan-03-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 15:09:01 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：994 ms** · 服务端总计：991 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.1 ms |
| `capture_tree` | 946.3 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Scan-04-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:09:02 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：11.20 s** · 服务端总计：11.18 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.3 ms |
| `capture_tree` | 11140.5 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Scan-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:09:13 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：976 ms** · 服务端总计：970 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 45.4 ms |
| `capture_tree` | 924.1 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Scan-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 15:09:14 · 调用参数：`{}` · 状态：已返回

**调用总耗时：991 ms** · 服务端总计：987 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 47.9 ms |
| `capture_tree` | 938.7 ms |
| `summarize` | 0.5 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Scan-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T15:09:15",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "focus": {
    "status": "found",
    "path": "0/0/0/0/0/0/0/0/0/1/0/0/1"
  },
  "page": {
    "nodes": [
      {
        "path": "0/0/0/0/0/0/0/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.slices:id/decor_title",
        "bounds": [
          110,
          128,
          451,
          204
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Channel Scan"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "android:id/title",
        "bounds": [
          126,
          296,
          321,
          336
        ],
        "bounds_kind": "screen_reading",
        "enabled": false,
        "labels": [
          "Country/Region"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/0/0/1",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "android:id/summary",
        "bounds": [
          126,
          340,
          291,
          373
        ],
        "bounds_kind": "screen_reading",
        "enabled": false,
        "labels": [
          "AFGHANISTAN"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          70,
          423,
          750,
          554
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "focused": true,
        "labels": [
          "Tuner Mode",
          "Antenna"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/2",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          70,
          578,
          750,
          698
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Antenna Auto Scan"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/3",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          70,
          722,
          750,
          842
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Antenna Manual Scan"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/4",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          70,
          866,
          750,
          986
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "LCN"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/4/1/0",
        "source": "a11y",
        "class": "android.widget.Switch",
        "resource_id": "android:id/switch_widget",
        "bounds": [
          624,
          901,
          708,
          953
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "check"
        ],
        "checked": true
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/5",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          70,
          1010,
          750,
          1080
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Auto Service Update"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/5/1/0",
        "source": "a11y",
        "class": "android.widget.Switch",
        "resource_id": "android:id/switch_widget",
        "bounds": [
          624,
          1045,
          708,
          1080
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "check"
        ],
        "checked": true
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.slices:id/decor_title",
        "bounds": [
          1118,
          128,
          1416,
          204
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Tuner Mode"
        ]
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1078,
          268,
          1758,
          388
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Antenna"
        ]
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/1/0/0/0/1/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "android:id/checkbox",
        "bounds": [
          1662,
          297,
          1726,
          361
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "check"
        ],
        "checked": true
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/1/0/0/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1078,
          412,
          1758,
          532
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Cable"
        ]
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/1/0/0/1/1/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "android:id/checkbox",
        "bounds": [
          1662,
          441,
          1726,
          505
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "check"
        ],
        "checked": false
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/1/0/0/2",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1078,
          556,
          1758,
          676
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Satellite"
        ]
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/1/0/0/2/1/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "android:id/checkbox",
        "bounds": [
          1662,
          585,
          1726,
          649
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "check"
        ],
        "checked": false
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Scan.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
