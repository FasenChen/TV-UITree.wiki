# Home_Source · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 14:59:53 +0800

![电视画面：Home_Source](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Source.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | Google TV |
| 当前窗口 | com.google.android.tv.inputplayer/com.google.android.tv.inputplayer.switcher.SelectInputActivity |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 72 |
| 可见文字项 | 9 |

屏幕文字：Inputs / Google TV / Home / ANTENNA / ATV / CABLE / SATELLITE / AV / No signal / HDMI1 (ARC/eARC)

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 3.02 s | 3.02 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 3.84 s | 3.78 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.26 s | 1.25 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 945 ms | 941 ms |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.19 s | 1.18 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 964 ms | 957 ms |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 961 ms | 956 ms |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 14:59:41 · 调用参数：`{}` · 状态：已返回

**调用总耗时：3.02 s** · 服务端总计：3.02 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 51.8 ms |
| `capture_tree` | 2965.5 ms |
| `summarize` | 0.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Source-01-get_current_focus.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "status": "found",
  "node": {
    "class": "android.view.ViewGroup",
    "package": "com.google.android.tv.inputplayer",
    "bounds": [
      1340,
      114,
      1860,
      240
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "Google TV",
    "summary": "Home"
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 14:59:44 · 调用参数：`{}` · 状态：已返回

**调用总耗时：3.84 s** · 服务端总计：3.78 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.1 ms |
| `capture_tree` | 919.3 ms |
| `summarize` | 0.4 ms |
| `screenshot` | 2592.7 ms |
| `mark` | 214.9 ms |
| `encode` | 3.6 ms |
| `save` | 1.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Source-02-get_focus_screenshot.json)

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

采集时间 14:59:48 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.26 s** · 服务端总计：1.25 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 46.8 ms |
| `capture_tree` | 1206.6 ms |
| `summarize` | 0.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Source-03-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 14:59:49 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：945 ms** · 服务端总计：941 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.4 ms |
| `capture_tree` | 896.5 ms |
| `summarize` | 0.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Source-04-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 14:59:50 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.19 s** · 服务端总计：1.18 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.2 ms |
| `capture_tree` | 1139.7 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Source-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 14:59:51 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：964 ms** · 服务端总计：957 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 47.7 ms |
| `capture_tree` | 909.0 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Source-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 14:59:52 · 调用参数：`{}` · 状态：已返回

**调用总耗时：961 ms** · 服务端总计：956 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 48.1 ms |
| `capture_tree` | 907.9 ms |
| `summarize` | 0.5 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Source-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T14:59:53",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "focus": {
    "status": "found",
    "path": "0/0/0/0/1/0/0/0/0/0"
  },
  "page": {
    "nodes": [
      {
        "path": "0/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.google.android.tv.inputplayer:id/panel_setting_title",
        "bounds": [
          1561,
          64,
          1639,
          99
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Inputs"
        ]
      },
      {
        "path": "0/0/0/0/1/0/0/0/0/0",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1340,
          114,
          1860,
          240
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "focused": true,
        "selected": true,
        "labels": [
          "Google TV",
          "Home"
        ]
      },
      {
        "path": "0/0/0/0/1/0/0/0/0/1",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          257,
          1848,
          377
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "ANTENNA"
        ]
      },
      {
        "path": "0/0/0/0/1/0/0/0/0/2",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          397,
          1848,
          517
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "ATV"
        ]
      },
      {
        "path": "0/0/0/0/1/0/0/0/0/3",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          537,
          1848,
          657
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "CABLE"
        ]
      },
      {
        "path": "0/0/0/0/1/0/0/0/0/4",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          677,
          1848,
          797
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "SATELLITE"
        ]
      },
      {
        "path": "0/0/0/0/1/0/0/0/0/5",
        "source": "a11y",
        "class": "android.widget.FrameLayout",
        "bounds": [
          1328,
          807,
          1872,
          831
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "enabled": false
      },
      {
        "path": "0/0/0/0/1/0/0/0/0/6",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          841,
          1848,
          961
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "AV",
          "No signal"
        ]
      },
      {
        "path": "0/0/0/0/1/0/0/0/0/7",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          981,
          1848,
          1048
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "HDMI1 (ARC/eARC)",
          "No signal"
        ]
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Source.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
