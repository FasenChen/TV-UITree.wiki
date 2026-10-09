# Home2 · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 14:58:31 +0800

![电视画面：Home2](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home2.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | There are new notifications, click to view / 1 / Quick Settings |
| 当前窗口 | com.google.android.apps.tv.launcherx/com.google.android.apps.tv.launcherx.home.HomeActivity |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 113 |
| 可见文字项 | 23 |

屏幕文字：Your apps / Offers for you / Search for apps and games / Gemini / Home / Live / Apps / 1 / 11:28

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 3.00 s | 3.00 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 2.92 s | 2.88 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.40 s | 1.39 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.05 s | 1.05 s |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.37 s | 1.32 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.04 s | 1.03 s |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 1.03 s | 1.03 s |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 14:58:19 · 调用参数：`{}` · 状态：已返回

**调用总耗时：3.00 s** · 服务端总计：3.00 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 47.7 ms |
| `capture_tree` | 2949.5 ms |
| `summarize` | 0.6 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home2-01-get_current_focus.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "status": "found",
  "node": {
    "class": "android.widget.Button",
    "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
    "package": "com.google.android.apps.tv.launcherx",
    "bounds": [
      968,
      76,
      1032,
      140
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "There are new notifications, click to view",
    "related_text": [
      "1",
      "Quick Settings"
    ]
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 14:58:22 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.92 s** · 服务端总计：2.88 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 50.4 ms |
| `capture_tree` | 1004.9 ms |
| `summarize` | 0.5 ms |
| `screenshot` | 1689.4 ms |
| `mark` | 135.3 ms |
| `encode` | 1.8 ms |
| `save` | 1.0 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home2-02-get_focus_screenshot.json)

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

采集时间 14:58:25 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.40 s** · 服务端总计：1.39 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 45.9 ms |
| `capture_tree` | 1341.5 ms |
| `summarize` | 0.8 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home2-03-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 14:58:27 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.05 s** · 服务端总计：1.05 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 46.5 ms |
| `capture_tree` | 999.6 ms |
| `summarize` | 0.7 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home2-04-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 14:58:28 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.37 s** · 服务端总计：1.32 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.4 ms |
| `capture_tree` | 1278.0 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home2-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 14:58:29 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.04 s** · 服务端总计：1.03 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.8 ms |
| `capture_tree` | 986.0 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home2-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 14:58:30 · 调用参数：`{}` · 状态：已返回

**调用总耗时：1.03 s** · 服务端总计：1.03 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 46.0 ms |
| `capture_tree` | 982.1 ms |
| `summarize` | 0.6 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home2-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T14:58:31",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "focus": {
    "status": "found",
    "path": "0/0/0/0/0/0/0/0/1/1/1/0/1"
  },
  "page": {
    "nodes": [
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0",
        "source": "a11y",
        "class": "android.widget.GridView",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          0,
          0,
          1920,
          1080
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "scroll"
        ],
        "labels": [
          "Your apps",
          "Offers for you"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/0/0/0/0",
        "source": "a11y",
        "class": "android.view.View",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          116,
          192,
          940,
          576
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "FOX One"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/0/0/0/1",
        "source": "a11y",
        "class": "android.view.View",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          980,
          192,
          1804,
          576
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus",
          "long_click"
        ],
        "accessibility_labels": [
          "Peacock"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/0/0/0/2",
        "source": "a11y",
        "class": "android.view.View",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1844,
          192,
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
          "Sling"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/0",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          116,
          655,
          268,
          807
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
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/1",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          298,
          655,
          450,
          807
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
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/2",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          480,
          655,
          632,
          807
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
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/3",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          662,
          655,
          814,
          807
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
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/4",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          844,
          655,
          996,
          807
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
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/5",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1026,
          655,
          1178,
          807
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
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/6",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1208,
          655,
          1360,
          807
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
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/7",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1390,
          655,
          1542,
          807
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
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/8",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1572,
          655,
          1724,
          807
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
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/1/1/0/9",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1754,
          655,
          1906,
          807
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
        "path": "0/0/0/0/0/0/0/0/1/0/0/0/0/1/0/2",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          96,
          867,
          1824,
          987
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Search for apps and games"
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
        "focused": true,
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
          "11:28"
        ]
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home2.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
