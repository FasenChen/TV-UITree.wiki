# Program Guide · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 15:04:55 +0800

![电视画面：Program Guide](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | All channels |
| 当前窗口 | com.realtek.tv/.MainActivity |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 45 |
| 可见文字项 | 15 |

屏幕文字：All channels / Press right or down key to start. / Program Guide / 3:30 PM / 4:00 PM / 4:30 PM / 5:00 PM / 800 / Dolby Labs Test Stream / No event information / Previous Day / Next Day / Add to Favorites / Remove from Favorites

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 3.07 s | 3.06 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 2.08 s | 2.08 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.30 s | 1.30 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.06 s | 1.06 s |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.34 s | 1.33 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.03 s | 1.02 s |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 968 ms | 964 ms |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 15:04:43 · 调用参数：`{}` · 状态：已返回

**调用总耗时：3.07 s** · 服务端总计：3.06 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 48.0 ms |
| `capture_tree` | 3014.9 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide-01-get_current_focus.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "status": "found",
  "node": {
    "class": "android.widget.TextView",
    "resource_id": "com.realtek.tv:id/program_genre_item_text",
    "package": "com.realtek.tv",
    "bounds": [
      107,
      286,
      460,
      382
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "All channels"
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 15:04:47 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.08 s** · 服务端总计：2.08 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 47.0 ms |
| `capture_tree` | 989.1 ms |
| `summarize` | 0.2 ms |
| `screenshot` | 993.6 ms |
| `mark` | 47.8 ms |
| `encode` | 0.2 ms |
| `save` | 0.9 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide-02-get_focus_screenshot.json)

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

采集时间 15:04:49 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.30 s** · 服务端总计：1.30 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 46.7 ms |
| `capture_tree` | 1249.5 ms |
| `summarize` | 0.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide-03-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 15:04:50 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.06 s** · 服务端总计：1.06 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 52.6 ms |
| `capture_tree` | 1005.2 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide-04-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:04:51 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.34 s** · 服务端总计：1.33 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 48.0 ms |
| `capture_tree` | 1284.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:04:52 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.03 s** · 服务端总计：1.02 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.8 ms |
| `capture_tree` | 980.5 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 15:04:53 · 调用参数：`{}` · 状态：已返回

**调用总耗时：968 ms** · 服务端总计：964 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.6 ms |
| `capture_tree` | 919.4 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T15:04:54",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "focus": {
    "status": "found",
    "path": "0/1/0/0/0/0"
  },
  "page": {
    "nodes": [
      {
        "path": "0/1/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/program_genre_item_text",
        "bounds": [
          107,
          286,
          460,
          382
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus"
        ],
        "focused": true,
        "selected": true,
        "labels": [
          "All channels"
        ]
      },
      {
        "path": "0/1/0/1",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/program_guide_navigation_info",
        "bounds": [
          48,
          969,
          460,
          1080
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Press right or down key to start."
        ]
      },
      {
        "path": "0/1/1/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/program_guide_title",
        "bounds": [
          496,
          28,
          684,
          71
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Program Guide"
        ]
      },
      {
        "path": "0/1/1/0/0/1/0/2/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/time",
        "bounds": [
          836,
          98,
          1132,
          178
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "3:30 PM"
        ]
      },
      {
        "path": "0/1/1/0/0/1/0/2/1",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/time",
        "bounds": [
          1132,
          98,
          1516,
          178
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "4:00 PM"
        ]
      },
      {
        "path": "0/1/1/0/0/1/0/2/2",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/time",
        "bounds": [
          1516,
          98,
          1900,
          178
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "4:30 PM"
        ]
      },
      {
        "path": "0/1/1/0/0/1/0/2/3",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/time",
        "bounds": [
          1900,
          98,
          1920,
          178
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "5:00 PM"
        ]
      },
      {
        "path": "0/1/1/0/0/1/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/channel_number",
        "bounds": [
          564,
          178,
          732,
          306
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "800"
        ]
      },
      {
        "path": "0/1/1/0/0/1/1/0/0/1",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/channel_name",
        "bounds": [
          732,
          178,
          908,
          566
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Dolby Labs Test Stream"
        ]
      },
      {
        "path": "0/1/1/0/0/1/1/0/1/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "bounds": [
          940,
          178,
          1920,
          306
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "No event information"
        ]
      },
      {
        "path": "0/1/1/0/0/1/1/0/1/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/title",
        "bounds": [
          972,
          336,
          1237,
          379
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "No event information"
        ]
      },
      {
        "path": "0/1/1/0/0/2/1",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/program_guide_previous_day",
        "bounds": [
          554,
          1031,
          698,
          1069
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Previous Day"
        ]
      },
      {
        "path": "0/1/1/0/0/2/3",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/program_guide_next_day",
        "bounds": [
          806,
          1031,
          903,
          1069
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Next Day"
        ]
      },
      {
        "path": "0/1/1/0/0/2/5",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/program_guide_add_favorite",
        "bounds": [
          1011,
          1031,
          1189,
          1069
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Add to Favorites"
        ]
      },
      {
        "path": "0/1/1/0/0/2/7",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/program_guide_remove_favorite",
        "bounds": [
          1297,
          1031,
          1550,
          1069
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Remove from Favorites"
        ]
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
