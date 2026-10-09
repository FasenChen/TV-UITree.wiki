# Home · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 15:00:35 +0800

![电视画面：Home](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | Home |
| 当前窗口 | com.google.android.apps.tv.launcherx/com.google.android.apps.tv.launcherx.home.HomeActivity |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 122 |
| 可见文字项 | 29 |

屏幕文字：Halloween Scare Fair / Top picks for you / Column 1 / Column 3 / Column 4 / Column 6 / Your apps / Gemini / Home / Live / Apps / 1 / 11:30

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 2.51 s | 2.50 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 6.11 s | 5.95 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.36 s | 1.35 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.06 s | 1.05 s |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.35 s | 1.30 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.04 s | 1.03 s |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 1.02 s | 1.02 s |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 15:00:20 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.51 s** · 服务端总计：2.50 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 51.1 ms |
| `capture_tree` | 2451.7 ms |
| `summarize` | 0.7 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-01-get_current_focus.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "status": "found",
  "node": {
    "class": "android.widget.LinearLayout",
    "resource_id": "com.google.android.apps.tv.launcherx:id/top_nav_tab",
    "package": "com.google.android.apps.tv.launcherx",
    "bounds": [
      436,
      72,
      586,
      144
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "Home"
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 15:00:23 · 调用参数：`{}` · 状态：已返回

**调用总耗时：6.11 s** · 服务端总计：5.95 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 51.4 ms |
| `capture_tree` | 984.1 ms |
| `summarize` | 0.6 ms |
| `screenshot` | 4573.1 ms |
| `mark` | 337.3 ms |
| `encode` | 6.1 ms |
| `save` | 1.6 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-02-get_focus_screenshot.json)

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

采集时间 15:00:29 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.36 s** · 服务端总计：1.35 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 46.3 ms |
| `capture_tree` | 1301.2 ms |
| `summarize` | 0.8 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-03-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 15:00:30 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.06 s** · 服务端总计：1.05 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 48.7 ms |
| `capture_tree` | 1001.6 ms |
| `summarize` | 0.5 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-04-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:00:31 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.35 s** · 服务端总计：1.30 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.0 ms |
| `capture_tree` | 1255.9 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:00:33 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.04 s** · 服务端总计：1.03 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.5 ms |
| `capture_tree` | 987.7 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 15:00:34 · 调用参数：`{}` · 状态：已返回

**调用总耗时：1.02 s** · 服务端总计：1.02 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.7 ms |
| `capture_tree` | 975.6 ms |
| `summarize` | 0.9 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T15:00:35",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "focus": {
    "status": "found",
    "path": "0/0/0/0/0/0/0/0/1/1/0/0/1/0/0/1"
  },
  "page": {
    "nodes": [
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/0/0/0",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          0,
          325,
          76,
          576
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "Spider-Man: Brand New Day. New to stream • Tom Holland stars. Four years later, an isolated hero confronts a physical change and a powerful new threat. Buy or rent now"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/0/0/1",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          116,
          369,
          1084,
          576
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "labels": [
          "Halloween Scare Fair"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/0/0/2",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1124,
          379,
          1920,
          576
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "Google TV Freeplay. Timecop [Broadcast Edit]. Now playing on the Gravitas Movies channel. Watch for free"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          116,
          600,
          302,
          630
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Top picks for you"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/0",
        "source": "a11y",
        "class": "android.view.View",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          116,
          655,
          422,
          827
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "labels": [
          "Column 1"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/1",
        "source": "a11y",
        "class": "android.view.View",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          462,
          655,
          768,
          827
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "7 min left"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/2",
        "source": "a11y",
        "class": "android.view.View",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          808,
          655,
          1114,
          827
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "labels": [
          "Column 3"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/3",
        "source": "a11y",
        "class": "android.view.View",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1154,
          655,
          1460,
          827
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "labels": [
          "Column 4"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/4",
        "source": "a11y",
        "class": "android.view.View",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1500,
          655,
          1806,
          827
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/5",
        "source": "a11y",
        "class": "android.view.View",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1846,
          655,
          1920,
          827
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "labels": [
          "Column 6"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/2/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          116,
          851,
          224,
          881
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Your apps"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/2/1/0/0",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          116,
          906,
          268,
          1058
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "Netflix"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/2/1/0/1",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          298,
          906,
          450,
          1058
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "YouTube"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/2/1/0/2",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          480,
          906,
          632,
          1058
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "Disney+"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/2/1/0/3",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          662,
          906,
          814,
          1058
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "Google TV Freeplay"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/2/1/0/4",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          844,
          906,
          996,
          1058
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "Prime Video"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/2/1/0/5",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1026,
          906,
          1178,
          1058
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "HBO Max"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/2/1/0/6",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1208,
          906,
          1360,
          1058
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "Mercado Play"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/2/1/0/7",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1390,
          906,
          1542,
          1058
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "iQIYI"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/2/1/0/8",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1572,
          906,
          1724,
          1058
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "YouTube Music"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/2/1/0/9",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1754,
          906,
          1906,
          1058
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "M Sign"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/1/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.ImageView",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          116,
          68,
          196,
          148
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "accessibility_labels": [
          "Logged in as fasen, click to choose an account"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/1/0/0/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.google.android.apps.tv.launcherx:id/top_nav_tab",
        "bounds": [
          228,
          72,
          436,
          144
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Gemini"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/1/0/0/1/0/0/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.google.android.apps.tv.launcherx:id/top_nav_tab",
        "bounds": [
          436,
          72,
          586,
          144
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "focused": true,
        "labels": [
          "Home"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/1/0/0/1/0/0/2",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.google.android.apps.tv.launcherx:id/top_nav_tab",
        "bounds": [
          586,
          72,
          706,
          144
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Live"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/1/0/0/1/0/0/3",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.google.android.apps.tv.launcherx:id/top_nav_tab",
        "bounds": [
          706,
          72,
          844,
          144
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Apps"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/1/1/0/0",
        "source": "a11y",
        "class": "android.widget.Button",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          888,
          76,
          952,
          140
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "accessibility_labels": [
          "Screensaver"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/1/1/0/1",
        "source": "a11y",
        "class": "android.widget.Button",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          968,
          76,
          1032,
          140
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "1"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/1/2/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1503,
          85,
          1602,
          130
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "11:30"
        ]
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
