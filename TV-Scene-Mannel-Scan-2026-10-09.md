# Mannel Scan · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 15:10:20 +0800

![电视画面：Mannel Scan](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Mannel-Scan.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | Channel Number / 21... |
| 当前窗口 | com.realtek.dtv/com.realtek.dtv.digitalsetup.DigitalChannelSetupActivity |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 41 |
| 可见文字项 | 11 |

屏幕文字：Manual Tune / Channel Number / 21... / Frequency(MHz) / 474.000 / BandWidth(M) / 8 / Start Scan / Signal Level / 100.0 / 100 / Signal Quality

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 2.41 s | 2.41 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 2.00 s | 1.99 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 21.15 s | 21.15 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 936 ms | 932 ms |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 21.13 s | 21.11 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 989 ms | 984 ms |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 985 ms | 982 ms |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 15:09:30 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.41 s** · 服务端总计：2.41 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 48.4 ms |
| `capture_tree` | 2359.5 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Mannel-Scan-01-get_current_focus.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "status": "found",
  "node": {
    "class": "android.widget.SeekBar",
    "resource_id": "com.realtek.dtv:id/list_item",
    "package": "com.realtek.dtv",
    "bounds": [
      460,
      162,
      1460,
      224
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "Channel Number",
    "related_text": [
      "21..."
    ]
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 15:09:33 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.00 s** · 服务端总计：1.99 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.7 ms |
| `capture_tree` | 966.7 ms |
| `summarize` | 0.3 ms |
| `screenshot` | 932.5 ms |
| `mark` | 44.2 ms |
| `encode` | 0.1 ms |
| `save` | 0.8 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Mannel-Scan-02-get_focus_screenshot.json)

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

采集时间 15:09:35 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：21.15 s** · 服务端总计：21.15 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.4 ms |
| `capture_tree` | 21100.8 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Mannel-Scan-03-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 15:09:56 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：936 ms** · 服务端总计：932 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.9 ms |
| `capture_tree` | 887.1 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Mannel-Scan-04-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:09:57 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：21.13 s** · 服务端总计：21.11 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.9 ms |
| `capture_tree` | 21062.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Mannel-Scan-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:10:18 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：989 ms** · 服务端总计：984 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 45.5 ms |
| `capture_tree` | 938.7 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Mannel-Scan-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 15:10:19 · 调用参数：`{}` · 状态：已返回

**调用总耗时：985 ms** · 服务端总计：982 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.6 ms |
| `capture_tree` | 937.0 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Mannel-Scan-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T15:10:20",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "focus": {
    "status": "found",
    "path": "0/0/0/0/3/0/0/0"
  },
  "page": {
    "nodes": [
      {
        "path": "0/0/0/0/0/1",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.dtv:id/tv_main_title",
        "bounds": [
          168,
          39,
          343,
          80
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Manual Tune"
        ]
      },
      {
        "path": "0/0/0/0/3/0/0/0",
        "source": "a11y",
        "class": "android.widget.SeekBar",
        "resource_id": "com.realtek.dtv:id/list_item",
        "bounds": [
          460,
          162,
          1460,
          224
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "focused": true,
        "selected": true,
        "labels": [
          "Channel Number",
          "21..."
        ]
      },
      {
        "path": "0/0/0/0/3/0/0/1",
        "source": "a11y",
        "class": "android.widget.RelativeLayout",
        "resource_id": "com.realtek.dtv:id/list_item",
        "bounds": [
          460,
          224,
          1460,
          286
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Frequency(MHz)",
          "474.000"
        ]
      },
      {
        "path": "0/0/0/0/3/0/0/2",
        "source": "a11y",
        "class": "android.widget.RelativeLayout",
        "resource_id": "com.realtek.dtv:id/list_item",
        "bounds": [
          460,
          286,
          1460,
          348
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "BandWidth(M)",
          "8"
        ]
      },
      {
        "path": "0/0/0/0/3/0/1",
        "source": "a11y",
        "class": "android.widget.Button",
        "resource_id": "com.realtek.dtv:id/btn_start_scan",
        "bounds": [
          810,
          408,
          1110,
          458
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Start Scan"
        ]
      },
      {
        "path": "0/0/0/0/3/0/2/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "bounds": [
          460,
          518,
          710,
          556
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Signal Level"
        ]
      },
      {
        "path": "0/0/0/0/3/0/2/1",
        "source": "a11y",
        "class": "android.widget.ProgressBar",
        "resource_id": "com.realtek.dtv:id/pb_signal_level",
        "bounds": [
          710,
          527,
          1335,
          547
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "100.0"
        ]
      },
      {
        "path": "0/0/0/0/3/0/2/2",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.dtv:id/tv_signal_level",
        "bounds": [
          1335,
          518,
          1460,
          556
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "100"
        ]
      },
      {
        "path": "0/0/0/0/3/0/3/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "bounds": [
          460,
          580,
          710,
          618
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Signal Quality"
        ]
      },
      {
        "path": "0/0/0/0/3/0/3/1",
        "source": "a11y",
        "class": "android.widget.ProgressBar",
        "resource_id": "com.realtek.dtv:id/pb_signal_quality",
        "bounds": [
          710,
          589,
          1335,
          609
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "100.0"
        ]
      },
      {
        "path": "0/0/0/0/3/0/3/2",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.dtv:id/tv_signal_quality",
        "bounds": [
          1335,
          580,
          1460,
          618
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "100"
        ]
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Mannel-Scan.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
