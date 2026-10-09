# Home_Setting · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 15:01:20 +0800

![电视画面：Home_Setting](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Setting.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | Display |
| 当前窗口 | com.google.android.apps.tv.launcherx/com.google.android.apps.tv.launcherx.dashboard.DashboardHandler |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 58 |
| 可见文字项 | 14 |

屏幕文字：Fri, Oct 09 / 11:31 AM / Screensaver / Inputs / Display / Sound / Wi-Fi / Google Home / Bluetooth / Sleep timer / USB debugging connected / Tap to turn off USB debugging / Developer options enabled / Advanced system settings available

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 2.95 s | 2.94 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 3.45 s | 3.39 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.27 s | 1.26 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 962 ms | 958 ms |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.22 s | 1.21 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 925 ms | 919 ms |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 1.01 s | 1.01 s |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 15:01:08 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.95 s** · 服务端总计：2.94 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 46.2 ms |
| `capture_tree` | 2894.4 ms |
| `summarize` | 0.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Setting-01-get_current_focus.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "status": "found",
  "node": {
    "class": "android.widget.LinearLayout",
    "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
    "package": "com.google.android.apps.tv.launcherx",
    "bounds": [
      1349,
      321,
      1597,
      431
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "Display"
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 15:01:11 · 调用参数：`{}` · 状态：已返回

**调用总耗时：3.45 s** · 服务端总计：3.39 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 41.5 ms |
| `capture_tree` | 869.9 ms |
| `summarize` | 0.3 ms |
| `screenshot` | 2298.4 ms |
| `mark` | 178.6 ms |
| `encode` | 3.3 ms |
| `save` | 1.8 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Setting-02-get_focus_screenshot.json)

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

采集时间 15:01:15 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.27 s** · 服务端总计：1.26 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.8 ms |
| `capture_tree` | 1217.0 ms |
| `summarize` | 0.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Setting-03-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 15:01:16 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：962 ms** · 服务端总计：958 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.6 ms |
| `capture_tree` | 913.7 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Setting-04-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:01:17 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.22 s** · 服务端总计：1.21 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 41.9 ms |
| `capture_tree` | 1167.5 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Setting-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:01:18 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：925 ms** · 服务端总计：919 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 41.4 ms |
| `capture_tree` | 877.7 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Setting-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 15:01:19 · 调用参数：`{}` · 状态：已返回

**调用总耗时：1.01 s** · 服务端总计：1.01 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.0 ms |
| `capture_tree` | 968.5 ms |
| `summarize` | 0.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Setting-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T15:01:20",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "focus": {
    "status": "found",
    "path": "0/0/0/0/0/0/0/1/0/2"
  },
  "page": {
    "nodes": [
      {
        "path": "0/0/0/0/0/0/0/0",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1352,
          50,
          1848,
          196
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus"
        ],
        "labels": [
          "Fri, Oct 09",
          "11:31 AM"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/1",
        "source": "a11y",
        "class": "android.widget.ImageView",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1716,
          84,
          1772,
          140
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "accessibility_labels": [
          "Open Settings"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/2",
        "source": "a11y",
        "class": "android.widget.ImageView",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1792,
          84,
          1848,
          140
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "accessibility_labels": [
          "Open profile selector"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/1/0/0",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          202,
          1594,
          310
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Screensaver"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/1/0/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1606,
          202,
          1848,
          310
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Inputs"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/1/0/2",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1349,
          321,
          1597,
          431
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "focused": true,
        "selected": true,
        "labels": [
          "Display"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/1/0/3",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1606,
          322,
          1848,
          430
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Sound"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/1/0/4",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1352,
          442,
          1594,
          550
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Wi-Fi"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/1/0/5",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1606,
          442,
          1848,
          550
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Google Home"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/1/0/6",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1352,
          562,
          1594,
          670
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Bluetooth"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/1/0/7",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1606,
          562,
          1848,
          670
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Sleep timer"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/2",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1328,
          736,
          1872,
          880
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "USB debugging connected",
          "Tap to turn off USB debugging"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/3",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1328,
          880,
          1872,
          1048
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Developer options enabled",
          "Advanced system settings available"
        ]
      },
      {
        "path": "0/0/0/0/0/0/3",
        "source": "a11y",
        "class": "android.widget.ImageView",
        "resource_id": "com.google.android.apps.tv.launcherx:id/0_resource_name_obfuscated",
        "bounds": [
          1808,
          986,
          1848,
          1026
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "accessibility_labels": [
          "Help & feedback"
        ]
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Home-Setting.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
