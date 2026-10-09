# Channel List · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 15:03:39 +0800

![电视画面：Channel List](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-List.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | 800 / D / Dolby Labs Test Stream |
| 当前窗口 | com.realtek.tv/.MainActivity |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 36 |
| 可见文字项 | 10 |

屏幕文字：ATV / Cable / Antenna / Satellite / Favorites 1 / Favorites 2 / Favorites 3 / Favorites 4 / Hide Channels / 800 / D / Dolby Labs Test Stream

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 4.27 s | 4.27 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 2.16 s | 2.15 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.42 s | 1.42 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.00 s | 1.00 s |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.32 s | 1.31 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.03 s | 1.02 s |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 1.08 s | 1.08 s |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 15:03:26 · 调用参数：`{}` · 状态：已返回

**调用总耗时：4.27 s** · 服务端总计：4.27 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 47.4 ms |
| `capture_tree` | 4218.1 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-List-01-get_current_focus.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "status": "found",
  "node": {
    "class": "android.widget.LinearLayout",
    "resource_id": "com.realtek.tv:id/channel_list_item",
    "package": "com.realtek.tv",
    "bounds": [
      300,
      100,
      700,
      200
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "800",
    "related_text": [
      "D",
      "Dolby Labs Test Stream"
    ]
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 15:03:30 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.16 s** · 服务端总计：2.15 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.3 ms |
| `capture_tree` | 982.7 ms |
| `summarize` | 0.2 ms |
| `screenshot` | 1075.8 ms |
| `mark` | 47.2 ms |
| `encode` | 0.1 ms |
| `save` | 0.9 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-List-02-get_focus_screenshot.json)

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

采集时间 15:03:33 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.42 s** · 服务端总计：1.42 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.9 ms |
| `capture_tree` | 1372.9 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-List-03-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 15:03:34 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.00 s** · 服务端总计：1.00 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.7 ms |
| `capture_tree` | 956.6 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-List-04-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:03:35 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.32 s** · 服务端总计：1.31 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.0 ms |
| `capture_tree` | 1271.8 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-List-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:03:36 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.03 s** · 服务端总计：1.02 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.4 ms |
| `capture_tree` | 981.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-List-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 15:03:37 · 调用参数：`{}` · 状态：已返回

**调用总耗时：1.08 s** · 服务端总计：1.08 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.4 ms |
| `capture_tree` | 1037.0 ms |
| `summarize` | 0.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-List-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T15:03:38",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "focus": {
    "status": "found",
    "path": "0/1/0/1/0/0/0/0"
  },
  "page": {
    "nodes": [
      {
        "path": "0/1/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.realtek.tv:id/input_item",
        "bounds": [
          0,
          140,
          300,
          200
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus"
        ],
        "labels": [
          "ATV"
        ]
      },
      {
        "path": "0/1/0/0/0/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.realtek.tv:id/input_item",
        "bounds": [
          0,
          240,
          300,
          300
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus"
        ],
        "labels": [
          "Cable"
        ]
      },
      {
        "path": "0/1/0/0/0/2",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.realtek.tv:id/input_item",
        "bounds": [
          0,
          340,
          300,
          400
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus"
        ],
        "labels": [
          "Antenna"
        ]
      },
      {
        "path": "0/1/0/0/0/3",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.realtek.tv:id/input_item",
        "bounds": [
          0,
          440,
          300,
          500
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus"
        ],
        "labels": [
          "Satellite"
        ]
      },
      {
        "path": "0/1/0/0/0/4",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.realtek.tv:id/input_item",
        "bounds": [
          0,
          540,
          300,
          600
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus"
        ],
        "labels": [
          "Favorites 1"
        ]
      },
      {
        "path": "0/1/0/0/0/5",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.realtek.tv:id/input_item",
        "bounds": [
          0,
          640,
          300,
          700
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus"
        ],
        "labels": [
          "Favorites 2"
        ]
      },
      {
        "path": "0/1/0/0/0/6",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.realtek.tv:id/input_item",
        "bounds": [
          0,
          740,
          300,
          800
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus"
        ],
        "labels": [
          "Favorites 3"
        ]
      },
      {
        "path": "0/1/0/0/0/7",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.realtek.tv:id/input_item",
        "bounds": [
          0,
          840,
          300,
          900
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus"
        ],
        "labels": [
          "Favorites 4"
        ]
      },
      {
        "path": "0/1/0/0/0/8",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.realtek.tv:id/input_item",
        "bounds": [
          0,
          940,
          300,
          1000
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus"
        ],
        "labels": [
          "Hide Channels"
        ]
      },
      {
        "path": "0/1/0/1/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.realtek.tv:id/channel_list_item",
        "bounds": [
          300,
          100,
          700,
          200
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus"
        ],
        "focused": true,
        "labels": [
          "800",
          "D",
          "Dolby Labs Test Stream"
        ]
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Channel-List.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
