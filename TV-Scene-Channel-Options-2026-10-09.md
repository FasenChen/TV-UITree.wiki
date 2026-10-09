# Channel Options · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 15:07:59 +0800

![电视画面：Channel Options](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Options.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | Audio Setup |
| 当前窗口 | com.realtek.tv/.MainActivity |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 45 |
| 可见文字项 | 6 |

屏幕文字：Channel Options / Audio Setup / Subtitle Setup / Teletext Setup / Channel Diagnostic / Open Source Licenses

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 3.15 s | 3.15 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 3.10 s | 3.10 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.31 s | 1.31 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.02 s | 1.01 s |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.36 s | 1.34 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.02 s | 1.02 s |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 1.00 s | 996 ms |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 15:07:47 · 调用参数：`{}` · 状态：已返回

**调用总耗时：3.15 s** · 服务端总计：3.15 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 51.6 ms |
| `capture_tree` | 3094.1 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Options-01-get_current_focus.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "status": "found",
  "node": {
    "class": "android.widget.LinearLayout",
    "package": "com.realtek.tv",
    "bounds": [
      1200,
      174,
      1920,
      270
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "Audio Setup"
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 15:07:50 · 调用参数：`{}` · 状态：已返回

**调用总耗时：3.10 s** · 服务端总计：3.10 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.1 ms |
| `capture_tree` | 956.4 ms |
| `summarize` | 0.3 ms |
| `screenshot` | 1005.9 ms |
| `mark` | 43.2 ms |
| `encode` | 0.1 ms |
| `save` | 1045.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Options-02-get_focus_screenshot.json)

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

采集时间 15:07:53 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.31 s** · 服务端总计：1.31 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.0 ms |
| `capture_tree` | 1261.1 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Options-03-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 15:07:54 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.02 s** · 服务端总计：1.01 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.0 ms |
| `capture_tree` | 968.6 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Options-04-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:07:55 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.36 s** · 服务端总计：1.34 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.0 ms |
| `capture_tree` | 1294.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Options-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:07:57 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.02 s** · 服务端总计：1.02 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.8 ms |
| `capture_tree` | 971.9 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Options-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 15:07:58 · 调用参数：`{}` · 状态：已返回

**调用总耗时：1.00 s** · 服务端总计：996 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.2 ms |
| `capture_tree` | 951.5 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Options-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T15:07:59",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "focus": {
    "status": "found",
    "path": "0/1/0/0/1/0/0"
  },
  "page": {
    "nodes": [
      {
        "path": "0/1/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/side_panel_title",
        "bounds": [
          1200,
          54,
          1920,
          119
        ],
        "bounds_kind": "screen_reading",
        "selected": true,
        "labels": [
          "Channel Options"
        ]
      },
      {
        "path": "0/1/0/0/1/0/0",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1200,
          174,
          1920,
          270
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "focused": true,
        "labels": [
          "Audio Setup"
        ]
      },
      {
        "path": "0/1/0/0/1/0/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1200,
          270,
          1920,
          366
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Subtitle Setup"
        ]
      },
      {
        "path": "0/1/0/0/1/0/2",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1200,
          366,
          1920,
          462
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Teletext Setup"
        ]
      },
      {
        "path": "0/1/0/0/1/0/3",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1200,
          462,
          1920,
          558
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Channel Diagnostic"
        ]
      },
      {
        "path": "0/1/0/0/1/0/4",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1200,
          558,
          1920,
          654
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Open Source Licenses"
        ]
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-Options.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
