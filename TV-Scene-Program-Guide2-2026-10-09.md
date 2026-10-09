# Program Guide2 · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 15:05:27 +0800

![电视画面：Program Guide2](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide2.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | No event information |
| 当前窗口 | com.realtek.tv/.MainActivity |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 42 |
| 可见文字项 | 15 |

屏幕文字：Program Guide / 03:46:53 PM, Fri 12/Oct/2007 / 3:30 PM / 4:00 PM / 4:30 PM / 5:00 PM / 5:30 PM / 800 / Dolby Labs Test Stream / No event information / Previous Day / Next Day / Add to Favorites / Remove from Favorites

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 3.11 s | 3.10 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 2.11 s | 2.10 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.36 s | 1.35 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.02 s | 1.02 s |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.37 s | 1.37 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.04 s | 1.04 s |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 1.04 s | 1.03 s |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 15:05:16 · 调用参数：`{}` · 状态：已返回

**调用总耗时：3.11 s** · 服务端总计：3.10 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 49.0 ms |
| `capture_tree` | 3055.2 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide2-01-get_current_focus.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "status": "found",
  "node": {
    "class": "android.widget.TextView",
    "package": "com.realtek.tv",
    "bounds": [
      464,
      178,
      1920,
      306
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "No event information"
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 15:05:19 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.11 s** · 服务端总计：2.10 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.6 ms |
| `capture_tree` | 989.6 ms |
| `summarize` | 0.2 ms |
| `screenshot` | 1020.6 ms |
| `mark` | 44.6 ms |
| `encode` | 0.1 ms |
| `save` | 3.0 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide2-02-get_focus_screenshot.json)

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

采集时间 15:05:21 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.36 s** · 服务端总计：1.35 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.7 ms |
| `capture_tree` | 1308.8 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide2-03-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 15:05:23 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.02 s** · 服务端总计：1.02 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.4 ms |
| `capture_tree` | 972.1 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide2-04-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:05:24 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.37 s** · 服务端总计：1.37 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 46.1 ms |
| `capture_tree` | 1319.1 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide2-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:05:25 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.04 s** · 服务端总计：1.04 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.8 ms |
| `capture_tree` | 991.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide2-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 15:05:26 · 调用参数：`{}` · 状态：已返回

**调用总耗时：1.04 s** · 服务端总计：1.03 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 48.2 ms |
| `capture_tree` | 984.3 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide2-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T15:05:27",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "focus": {
    "status": "found",
    "path": "0/1/0/0/0/1/1/0/1/0/0"
  },
  "page": {
    "nodes": [
      {
        "path": "0/1/0/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/program_guide_title",
        "bounds": [
          20,
          28,
          208,
          71
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Program Guide"
        ]
      },
      {
        "path": "0/1/0/0/0/0/1",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/clock",
        "bounds": [
          1456,
          10,
          1920,
          90
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "03:46:53 PM, Fri 12/Oct/2007"
        ]
      },
      {
        "path": "0/1/0/0/0/1/0/2/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/time",
        "bounds": [
          360,
          98,
          656,
          178
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "3:30 PM"
        ]
      },
      {
        "path": "0/1/0/0/0/1/0/2/1",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/time",
        "bounds": [
          656,
          98,
          1040,
          178
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "4:00 PM"
        ]
      },
      {
        "path": "0/1/0/0/0/1/0/2/2",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/time",
        "bounds": [
          1040,
          98,
          1424,
          178
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "4:30 PM"
        ]
      },
      {
        "path": "0/1/0/0/0/1/0/2/3",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/time",
        "bounds": [
          1424,
          98,
          1808,
          178
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "5:00 PM"
        ]
      },
      {
        "path": "0/1/0/0/0/1/0/2/4",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/time",
        "bounds": [
          1808,
          98,
          1920,
          178
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "5:30 PM"
        ]
      },
      {
        "path": "0/1/0/0/0/1/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/channel_number",
        "bounds": [
          88,
          178,
          256,
          306
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "800"
        ]
      },
      {
        "path": "0/1/0/0/0/1/1/0/0/1",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/channel_name",
        "bounds": [
          256,
          178,
          432,
          566
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Dolby Labs Test Stream"
        ]
      },
      {
        "path": "0/1/0/0/0/1/1/0/1/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "bounds": [
          464,
          178,
          1920,
          306
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "focused": true,
        "labels": [
          "No event information"
        ]
      },
      {
        "path": "0/1/0/0/0/1/1/0/1/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/title",
        "bounds": [
          496,
          336,
          761,
          379
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "No event information"
        ]
      },
      {
        "path": "0/1/0/0/0/2/1",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/program_guide_previous_day",
        "bounds": [
          78,
          1031,
          222,
          1069
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Previous Day"
        ]
      },
      {
        "path": "0/1/0/0/0/2/3",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/program_guide_next_day",
        "bounds": [
          330,
          1031,
          427,
          1069
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Next Day"
        ]
      },
      {
        "path": "0/1/0/0/0/2/5",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/program_guide_add_favorite",
        "bounds": [
          535,
          1031,
          713,
          1069
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Add to Favorites"
        ]
      },
      {
        "path": "0/1/0/0/0/2/7",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.tv:id/program_guide_remove_favorite",
        "bounds": [
          821,
          1031,
          1074,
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

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Program-Guide2.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
