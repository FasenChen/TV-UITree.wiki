# Display &amp; Picture · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 15:02:15 +0800

![电视画面：Display &amp; Picture](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Display-Picture.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | Brightness / 50.0 / 50 |
| 当前窗口 | com.realtek.slices/com.realtek.tv.settings.activity.PictureSetupActivity |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 73 |
| 可见文字项 | 16 |

屏幕文字：Display &amp; Picture / Home / 4.0 / Picture mode / ECO / 50.0 / Brightness / 50 / Contrast / Sharpness / Saturation / Hue / 0.0 / Color temperature / Standard / 80.0

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 2.51 s | 2.51 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 4.40 s | 4.31 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.24 s | 1.23 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 992 ms | 988 ms |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.27 s | 1.26 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.04 s | 1.03 s |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 1.00 s | 1000 ms |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 15:02:02 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.51 s** · 服务端总计：2.51 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 45.5 ms |
| `capture_tree` | 2462.5 ms |
| `summarize` | 0.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Display-Picture-01-get_current_focus.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "status": "found",
  "node": {
    "class": "android.view.ViewGroup",
    "package": "com.realtek.slices",
    "bounds": [
      1340,
      265,
      1860,
      383
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "Brightness",
    "related_text": [
      "50.0",
      "50"
    ]
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 15:02:05 · 调用参数：`{}` · 状态：已返回

**调用总耗时：4.40 s** · 服务端总计：4.31 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.8 ms |
| `capture_tree` | 977.5 ms |
| `summarize` | 0.4 ms |
| `screenshot` | 3078.4 ms |
| `mark` | 204.5 ms |
| `encode` | 4.2 ms |
| `save` | 1.3 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Display-Picture-02-get_focus_screenshot.json)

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

采集时间 15:02:09 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.24 s** · 服务端总计：1.23 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.3 ms |
| `capture_tree` | 1190.3 ms |
| `summarize` | 0.5 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Display-Picture-03-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 15:02:11 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：992 ms** · 服务端总计：988 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.3 ms |
| `capture_tree` | 945.7 ms |
| `summarize` | 0.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Display-Picture-04-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:02:12 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.27 s** · 服务端总计：1.26 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.3 ms |
| `capture_tree` | 1221.8 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Display-Picture-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:02:13 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.04 s** · 服务端总计：1.03 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.1 ms |
| `capture_tree` | 989.9 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Display-Picture-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 15:02:14 · 调用参数：`{}` · 状态：已返回

**调用总耗时：1.00 s** · 服务端总计：1000 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.7 ms |
| `capture_tree` | 956.7 ms |
| `summarize` | 0.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Display-Picture-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T15:02:15",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "focus": {
    "status": "found",
    "path": "0/0/0/0/2/0/0/0/0/0/0/0/1"
  },
  "page": {
    "nodes": [
      {
        "path": "0/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.slices:id/panel_setting_title",
        "bounds": [
          1495,
          64,
          1704,
          99
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Display & Picture"
        ]
      },
      {
        "path": "0/0/0/0/1",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "com.realtek.slices:id/panel_setting_subtitle",
        "bounds": [
          1569,
          107,
          1630,
          134
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Home"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/0",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          152,
          1848,
          248
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "4.0",
          "Picture mode"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/0/1/0",
        "source": "a11y",
        "class": "android.widget.ImageView",
        "resource_id": "com.realtek.slices:id/picker_left_arrow",
        "bounds": [
          1644,
          188,
          1668,
          212
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/0/1/1",
        "source": "a11y",
        "class": "androidx.viewpager.widget.ViewPager",
        "resource_id": "com.realtek.slices:id/picker_pager",
        "bounds": [
          1672,
          184,
          1796,
          216
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "scroll"
        ],
        "labels": [
          "ECO"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/0/1/2",
        "source": "a11y",
        "class": "android.widget.ImageView",
        "resource_id": "com.realtek.slices:id/picker_right_arrow",
        "bounds": [
          1800,
          188,
          1824,
          212
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/1",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1340,
          265,
          1860,
          383
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "focused": true,
        "selected": true,
        "labels": [
          "50.0",
          "Brightness",
          "50"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/2",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          400,
          1848,
          512
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "50.0",
          "Contrast",
          "50"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/3",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          532,
          1848,
          644
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "50.0",
          "Sharpness",
          "50"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/4",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          664,
          1848,
          776
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "50.0",
          "Saturation",
          "50"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/5",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          796,
          1848,
          908
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "50.0",
          "Hue",
          "50"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/6",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          928,
          1848,
          1024
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "0.0",
          "Color temperature"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/6/1/0",
        "source": "a11y",
        "class": "android.widget.ImageView",
        "resource_id": "com.realtek.slices:id/picker_left_arrow",
        "bounds": [
          1644,
          964,
          1668,
          988
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/6/1/1",
        "source": "a11y",
        "class": "androidx.viewpager.widget.ViewPager",
        "resource_id": "com.realtek.slices:id/picker_pager",
        "bounds": [
          1672,
          960,
          1796,
          992
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "scroll"
        ],
        "labels": [
          "Standard"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/6/1/2",
        "source": "a11y",
        "class": "android.widget.ImageView",
        "resource_id": "com.realtek.slices:id/picker_right_arrow",
        "bounds": [
          1800,
          964,
          1824,
          988
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ]
      },
      {
        "path": "0/0/0/0/2/0/0/0/0/0/0/0/7",
        "source": "a11y",
        "class": "android.view.ViewGroup",
        "bounds": [
          1352,
          1044,
          1848,
          1048
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus"
        ],
        "enabled": false,
        "labels": [
          "80.0"
        ]
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Display-Picture.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
