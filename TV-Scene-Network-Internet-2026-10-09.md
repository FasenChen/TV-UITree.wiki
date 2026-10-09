# Network &amp; Internet · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 15:02:46 +0800

![电视画面：Network &amp; Internet](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Network-Internet.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | [已脱敏] / [已脱敏],Connected,Wifi signal full.,Secure network |
| 当前窗口 | com.android.tv.settings/com.android.tv.settings.MainSettings |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 97 |
| 可见文字项 | 15 |

屏幕文字：Network &amp; Internet / Wi-Fi / AVAILABLE NETWORKS / [已脱敏] / Connected / [已脱敏] / Saved / [已脱敏] / Not connected / See all / Internet connection / IP address / [已脱敏] / Device MAC address / [已脱敏] / Signal strength / Excellent / Proxy settings / None / IP settings / DHCP

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 3.02 s | 3.02 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 2.15 s | 2.13 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.25 s | 1.24 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 935 ms | 931 ms |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.26 s | 1.25 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 982 ms | 974 ms |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 1.00 s | 998 ms |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 15:02:35 · 调用参数：`{}` · 状态：已返回

**调用总耗时：3.02 s** · 服务端总计：3.02 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 46.6 ms |
| `capture_tree` | 2972.9 ms |
| `summarize` | 0.5 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Network-Internet-01-get_current_focus.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "status": "found",
  "node": {
    "class": "android.widget.LinearLayout",
    "package": "com.android.tv.settings",
    "bounds": [
      91,
      543,
      822,
      681
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "[已脱敏]",
    "summary": "Connected",
    "related_text": [
      "[已脱敏],Connected,Wifi signal full.,Secure network"
    ]
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 15:02:38 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.15 s** · 服务端总计：2.13 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.8 ms |
| `capture_tree` | 1051.4 ms |
| `summarize` | 0.4 ms |
| `screenshot` | 976.1 ms |
| `mark` | 53.5 ms |
| `encode` | 0.3 ms |
| `save` | 0.9 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Network-Internet-02-get_focus_screenshot.json)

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

采集时间 15:02:40 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.25 s** · 服务端总计：1.24 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 48.5 ms |
| `capture_tree` | 1192.3 ms |
| `summarize` | 0.6 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Network-Internet-03-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 15:02:41 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：935 ms** · 服务端总计：931 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.6 ms |
| `capture_tree` | 885.6 ms |
| `summarize` | 0.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Network-Internet-04-get_screen_summary.json)

完整返回较长，见上方 JSON 文件；字段：`schema_version`, `mode`, `captured_at`, `device`, `screen`, `window`, `page`, `focus`, `evidence`, `warnings`, `full_tree_available`。


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:02:42 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.26 s** · 服务端总计：1.25 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.1 ms |
| `capture_tree` | 1205.7 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Network-Internet-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:02:44 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：982 ms** · 服务端总计：974 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 47.0 ms |
| `capture_tree` | 927.4 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Network-Internet-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 15:02:45 · 调用参数：`{}` · 状态：已返回

**调用总耗时：1.00 s** · 服务端总计：998 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 41.5 ms |
| `capture_tree` | 955.9 ms |
| `summarize` | 0.5 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Network-Internet-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T15:02:46",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "focus": {
    "status": "found",
    "path": "0/0/0/0/0/0/0/0/0/1/0/0/2"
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
          621,
          204
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "Network & Internet"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          116,
          278,
          796,
          398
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
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/0/1/0",
        "source": "a11y",
        "class": "android.widget.Switch",
        "resource_id": "android:id/switch_widget",
        "bounds": [
          670,
          309,
          754,
          367
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "check"
        ],
        "checked": true
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/1/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "resource_id": "android:id/title",
        "bounds": [
          156,
          494,
          418,
          524
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "AVAILABLE NETWORKS"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/2",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          91,
          543,
          822,
          681
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "focused": true,
        "labels": [
          "[已脱敏]",
          "Connected"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/3",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          116,
          700,
          796,
          828
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "[已脱敏]",
          "Saved"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/4",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          116,
          852,
          796,
          980
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "[已脱敏]",
          "Not connected"
        ]
      },
      {
        "path": "0/0/0/0/0/0/0/0/0/1/0/0/5",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          116,
          1004,
          796,
          1080
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "See all"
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
          1501,
          204
        ],
        "bounds_kind": "screen_reading",
        "labels": [
          "[已脱敏]"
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
          399
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Internet connection",
          "Connected"
        ]
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/1/0/0/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1124,
          423,
          1804,
          544
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "IP address",
          "[已脱敏]"
        ]
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/1/0/0/2",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1124,
          568,
          1804,
          689
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Device MAC address",
          "[已脱敏]"
        ]
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/1/0/0/3",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1124,
          713,
          1804,
          834
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Signal strength",
          "Excellent"
        ]
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/1/0/0/4",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1124,
          858,
          1804,
          979
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "Proxy settings",
          "None"
        ]
      },
      {
        "path": "0/0/0/0/0/0/1/0/0/1/0/0/5",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "bounds": [
          1124,
          1003,
          1804,
          1080
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click",
          "focus"
        ],
        "labels": [
          "IP settings",
          "DHCP"
        ]
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Network-Internet.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。

网络截图中的 Wi-Fi 名称、IP 与 MAC 已遮盖；JSON、摘要和 HTML 副本中的相同内容也已脱敏。
