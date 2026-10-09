# Setting · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 15:01:44 +0800

![电视画面：Setting](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Setting.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | Channels &amp; Inputs |
| 当前窗口 | com.android.tv.settings/com.android.tv.settings.MainSettings |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 96 |
| 可见文字项 | 10 |

屏幕文字：Settings / GENERAL SETTINGS / Channels &amp; Inputs / Channels, external inputs / Display &amp; Sound / Picture, screen, sound / Network &amp; Internet / [已脱敏] / Accounts &amp; Profiles / Privacy / Channels / External Inputs

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 3.02 s | 3.02 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 2.03 s | 2.03 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.24 s | 1.23 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.02 s | 1.01 s |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.26 s | 1.25 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.02 s | 1.01 s |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 1.09 s | 1.09 s |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 15:01:33 · 调用参数：`{}` · 状态：已返回

**调用总耗时：3.02 s** · 服务端总计：3.02 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 45.8 ms |
| `capture_tree` | 2973.3 ms |
| `summarize` | 0.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Setting-01-get_current_focus.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "status": "found",
  "node": {
    "class": "android.widget.LinearLayout",
    "package": "com.android.tv.settings",
    "bounds": [
      90,
      327,
      822,
      465
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "Channels & Inputs",
    "summary": "Channels, external inputs"
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 15:01:36 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.03 s** · 服务端总计：2.03 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 41.9 ms |
| `capture_tree` | 972.6 ms |
| `summarize` | 0.4 ms |
| `screenshot` | 958.0 ms |
| `mark` | 52.6 ms |
| `encode` | 0.2 ms |
| `save` | 0.9 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Setting-02-get_focus_screenshot.json)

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

采集时间 15:01:38 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.24 s** · 服务端总计：1.23 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.8 ms |
| `capture_tree` | 1190.7 ms |
| `summarize` | 0.5 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Setting-03-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 15:01:40 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.02 s** · 服务端总计：1.01 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.1 ms |
| `capture_tree` | 971.5 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Setting-04-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:01:41 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.26 s** · 服务端总计：1.25 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.2 ms |
| `capture_tree` | 1206.0 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Setting-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:01:42 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.02 s** · 服务端总计：1.01 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.6 ms |
| `capture_tree` | 972.1 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Setting-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 15:01:43 · 调用参数：`{}` · 状态：已返回

**调用总耗时：1.09 s** · 服务端总计：1.09 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 41.1 ms |
| `capture_tree` | 1045.1 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Setting-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T15:01:44",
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
        "resource_id": "com.android.tv.settings:id/decor_title",
        "bounds": [
          156,
          128,
          361,
          204
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Settings"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "android:id/title",
        "bounds": [
          156,
          278,
          384,
          308
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "GENERAL SETTINGS"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          90,
          327,
          822,
          465
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "focused": true,
        "labels": [
          "Channels & Inputs",
          "Channels, external inputs"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/2",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          116,
          484,
          796,
          612
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Display & Sound",
          "Picture, screen, sound"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/3",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          116,
          636,
          796,
          764
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Network & Internet",
          "[已脱敏]"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/4",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          116,
          788,
          796,
          916
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Accounts & Profiles"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/5",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          116,
          940,
          796,
          1068
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Privacy"
        ]
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.android.tv.settings:id/decor_title",
        "bounds": [
          1164,
          128,
          1615,
          204
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Channels & Inputs"
        ]
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1124,
          278,
          1804,
          398
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Channels"
        ]
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/1/0/0/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1124,
          422,
          1804,
          542
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "External Inputs"
        ]
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Setting.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
