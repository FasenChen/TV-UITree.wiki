# Subtitle Settings · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 15:06:42 +0800

![电视画面：Subtitle Settings](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Subtitle-Settings.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | Off |
| 当前窗口 | com.realtek.tv/.MainActivity |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 27 |
| 可见文字项 | 8 |

屏幕文字：Subtitle Settings / Subtitle Setting / Off / Basic / Hearing Impaired

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 3.03 s | 3.02 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 2.06 s | 2.06 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.27 s | 1.27 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.06 s | 1.06 s |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.34 s | 1.34 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 1.03 s | 1.03 s |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 1.02 s | 1.02 s |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 15:06:31 · 调用参数：`{}` · 状态：已返回

**调用总耗时：3.03 s** · 服务端总计：3.02 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 48.5 ms |
| `capture_tree` | 2974.9 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Subtitle-Settings-01-get_current_focus.json)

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
      270,
      1920,
      366
    ],
    "bounds_kind": "screen_reading",
    "source": "a11y",
    "label": "Off"
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 15:06:34 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.06 s** · 服务端总计：2.06 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.6 ms |
| `capture_tree` | 970.1 ms |
| `summarize` | 0.2 ms |
| `screenshot` | 998.4 ms |
| `mark` | 43.6 ms |
| `encode` | 0.1 ms |
| `save` | 0.9 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Subtitle-Settings-02-get_focus_screenshot.json)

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

采集时间 15:06:36 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.27 s** · 服务端总计：1.27 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 46.2 ms |
| `capture_tree` | 1220.9 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Subtitle-Settings-03-get_screen_summary.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-observation/v1",
  "mode": "observe",
  "captured_at": "2026-10-09T15:06:38",
  "device": {
    "ro.product.manufacturer": "MK",
    "ro.product.model": "R14G",
    "ro.product.device": "R14G",
    "ro.build.version.release": "16",
    "ro.build.version.sdk": "36",
    "ro.build.version.incremental": "26051814",
    "ro.product.cpu.abilist": "armeabi-v7a,armeabi",
    "ro.build.type": "userdebug"
  },
  "screen": {
    "width": 1920,
    "height": 1080,
    "physical": [
      3840,
      2160
    ],
    "override": [
      1920,
      1080
    ],
    "density": 320
  },
  "window": {
    "mCurrentFocus": "Window{696d48a u0 OverlayRootView Window}",
    "mFocusedApp": "ActivityRecord{81470731 u0 com.realtek.tv/.MainActivity t159}",
    "component": "com.realtek.tv/.MainActivity"
  },
  "page": {
    "package": "com.realtek.tv",
    "node_count": 27,
    "summary_node_count": 17,
    "summary_truncated": false,
    "nodes": [
      {
        "path": "0",
        "source": "a11y",
        "class": "android.widget.FrameLayout",
        "resource_id": "com.realtek.tv:id/overlay_root_view",
        "package": "com.realtek.tv",
        "bounds": [
          0,
          0,
          1920,
          1080
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      },
      {
        "path": "0/0",
        "source": "a11y",
        "class": "android.widget.FrameLayout",
        "resource_id": "com.realtek.tv:id/fragment_container",
        "package": "com.realtek.tv",
        "bounds": [
          0,
          0,
          1920,
          1080
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1",
        "source": "a11y",
        "class": "android.widget.FrameLayout",
        "resource_id": "com.realtek.tv:id/side_panel",
        "package": "com.realtek.tv",
        "bounds": [
          1200,
          0,
          1920,
          1080
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      },
      {
        "path": "0/1/0",
        "source": "a11y",
        "class": "android.widget.FrameLayout",
        "resource_id": "com.realtek.tv:id/side_fragment_container",
        "package": "com.realtek.tv",
        "bounds": [
          1200,
          0,
          1920,
          1080
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 1
      },
      {
        "path": "0/1/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "labels": [
          "Subtitle Settings"
        ],
        "resource_id": "com.realtek.tv:id/side_panel_title",
        "package": "com.realtek.tv",
        "bounds": [
          1200,
          54,
          1920,
          119
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": true,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0",
        "source": "a11y",
        "class": "android.widget.GridView",
        "resource_id": "com.realtek.tv:id/side_panel_list",
        "package": "com.realtek.tv",
        "bounds": [
          1200,
          174,
          1920,
          1080
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "scroll"
        ],
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 4
      },
      {
        "path": "0/1/0/0/1/0/0",
        "source": "a11y",
        "class": "android.widget.RelativeLayout",
        "package": "com.realtek.tv",
        "bounds": [
          1200,
          174,
          1920,
          270
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click"
        ],
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 1
      },
      {
        "path": "0/1/0/0/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "labels": [
          "Subtitle Setting"
        ],
        "resource_id": "com.realtek.tv:id/title",
        "package": "com.realtek.tv",
        "bounds": [
          1200,
          210,
          1920,
          248
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "package": "com.realtek.tv",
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
        "focused": true,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      },
      {
        "path": "0/1/0/0/1/0/1/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "com.realtek.tv:id/radio_button",
        "package": "com.realtek.tv",
        "bounds": [
          1264,
          270,
          1376,
          366
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "check"
        ],
        "focused": false,
        "selected": false,
        "checked": true,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/1/1/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "labels": [
          "Off"
        ],
        "resource_id": "com.realtek.tv:id/title",
        "package": "com.realtek.tv",
        "bounds": [
          1376,
          296,
          1880,
          339
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": true,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/2",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "package": "com.realtek.tv",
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
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      },
      {
        "path": "0/1/0/0/1/0/2/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "com.realtek.tv:id/radio_button",
        "package": "com.realtek.tv",
        "bounds": [
          1264,
          366,
          1376,
          462
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "check"
        ],
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/2/1/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "labels": [
          "Basic"
        ],
        "resource_id": "com.realtek.tv:id/title",
        "package": "com.realtek.tv",
        "bounds": [
          1376,
          392,
          1880,
          435
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/3",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "package": "com.realtek.tv",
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
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      },
      {
        "path": "0/1/0/0/1/0/3/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "com.realtek.tv:id/radio_button",
        "package": "com.realtek.tv",
        "bounds": [
          1264,
          462,
          1376,
          558
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "check"
        ],
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/3/1/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "labels": [
          "Hearing Impaired"
        ],
        "resource_id": "com.realtek.tv:id/title",
        "package": "com.realtek.tv",
        "bounds": [
          1376,
          488,
          1880,
          531
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      }
    ]
  },
  "focus": {
    "status": "found",
    "candidate_count": 1,
    "candidates": [
      {
        "path": "0/1/0/0/1/0/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "package": "com.realtek.tv",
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
        "focused": true,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      }
    ],
    "node": {
      "path": "0/1/0/0/1/0/1",
      "source": "a11y",
      "class": "android.widget.LinearLayout",
      "package": "com.realtek.tv",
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
      "focused": true,
      "selected": false,
      "checked": false,
      "enabled": true,
      "visible_to_user": true,
      "children_count": 2
    },
    "context": {
      "ancestors": [
        {
          "path": "0",
          "source": "a11y",
          "class": "android.widget.FrameLayout",
          "resource_id": "com.realtek.tv:id/overlay_root_view",
          "package": "com.realtek.tv",
          "bounds": [
            0,
            0,
            1920,
            1080
          ],
          "bounds_kind": "screen_reading",
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 2
        },
        {
          "path": "0/1",
          "source": "a11y",
          "class": "android.widget.FrameLayout",
          "resource_id": "com.realtek.tv:id/side_panel",
          "package": "com.realtek.tv",
          "bounds": [
            1200,
            0,
            1920,
            1080
          ],
          "bounds_kind": "screen_reading",
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 2
        },
        {
          "path": "0/1/0",
          "source": "a11y",
          "class": "android.widget.FrameLayout",
          "resource_id": "com.realtek.tv:id/side_fragment_container",
          "package": "com.realtek.tv",
          "bounds": [
            1200,
            0,
            1920,
            1080
          ],
          "bounds_kind": "screen_reading",
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 1
        },
        {
          "path": "0/1/0/0",
          "source": "a11y",
          "class": "android.widget.LinearLayout",
          "package": "com.realtek.tv",
          "bounds": [
            1200,
            0,
            1920,
            1080
          ],
          "bounds_kind": "screen_reading",
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 2
        },
        {
          "path": "0/1/0/0/1",
          "source": "a11y",
          "class": "android.widget.RelativeLayout",
          "package": "com.realtek.tv",
          "bounds": [
            1200,
            174,
            1920,
            1080
          ],
          "bounds_kind": "screen_reading",
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 1
        },
        {
          "path": "0/1/0/0/1/0",
          "source": "a11y",
          "class": "android.widget.GridView",
          "resource_id": "com.realtek.tv:id/side_panel_list",
          "package": "com.realtek.tv",
          "bounds": [
            1200,
            174,
            1920,
            1080
          ],
          "bounds_kind": "screen_reading",
          "actions": [
            "focus",
            "scroll"
          ],
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 4
        }
      ],
      "siblings": [
        {
          "path": "0/1/0/0/1/0/0",
          "source": "a11y",
          "class": "android.widget.RelativeLayout",
          "package": "com.realtek.tv",
          "bounds": [
            1200,
            174,
            1920,
            270
          ],
          "bounds_kind": "screen_reading",
          "actions": [
            "click"
          ],
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 1
        },
        {
          "path": "0/1/0/0/1/0/2",
          "source": "a11y",
          "class": "android.widget.LinearLayout",
          "package": "com.realtek.tv",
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
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 2
        },
        {
          "path": "0/1/0/0/1/0/3",
          "source": "a11y",
          "class": "android.widget.LinearLayout",
          "package": "com.realtek.tv",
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
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 2
        }
      ],
      "children": [
        {
          "path": "0/1/0/0/1/0/1/0",
          "source": "a11y",
          "class": "android.widget.RadioButton",
          "resource_id": "com.realtek.tv:id/radio_button",
          "package": "com.realtek.tv",
          "bounds": [
            1264,
            270,
            1376,
            366
          ],
          "bounds_kind": "screen_reading",
          "actions": [
            "focus",
            "check"
          ],
          "focused": false,
          "selected": false,
          "checked": true,
          "enabled": true,
          "visible_to_user": true
        }
      ]
    }
  },
  "evidence": {
    "align_rules": {
      "R0": "两侧各唯一根 → 同一窗口根",
      "R1": "pred_visible_rect(view)==a11y bounds 且 res-id/class 谓词成立且双向候选唯一",
      "R2": "两侧各自唯一 focused 且 class 谓词成立",
      "R3": "父已配对时 a11y 子序列到 view 子序列的保序全注入解唯一才采用",
      "predicate_resid": "view 侧 app:id/X 归一化为 <段包名>:id/X 后字符串相等（同为 None 也算）",
      "predicate_class": "view 类名为框架类时要求与 a11y 类名完全相等；自定义类不要求（会被 a11y 替换）"
    },
    "align_stats": {
      "a11y_nodes": 27,
      "view_nodes": 80,
      "paired": 1,
      "by_reason": {
        "root": 1
      },
      "geom_exact": 1,
      "geom_clip": 0,
      "geom_drift": 0,
      "geom_na": 0,
      "class_substituted": 1,
      "a11y_unpaired": 26,
      "view_unpaired": 79,
      "dumpsys_only_inserted": 0,
      "unexplained_visible_not_in_a11y": [],
      "seq_refused": [],
      "align_skipped": null,
      "window_note": null
    },
    "source_consistency": {
      "dumpsys_taken_twice": true,
      "drift": false,
      "detail": null,
      "note": "两次 dumpsys 的 View 层次行一致（单调时钟字段已排除，不参与比较）"
    },
    "segment_match_note": null
  },
  "warnings": [],
  "full_tree_available": true
}
```

</details>


## 4. get_screen_summary · 仅 a11y

读取当前 TV 焦点、精简页面节点和 R0–R3 证据。

采集时间 15:06:38 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.06 s** · 服务端总计：1.06 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.8 ms |
| `capture_tree` | 1014.5 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Subtitle-Settings-04-get_screen_summary.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-observation/v1",
  "mode": "observe",
  "captured_at": "2026-10-09T15:06:39",
  "device": {
    "ro.product.manufacturer": "MK",
    "ro.product.model": "R14G",
    "ro.product.device": "R14G",
    "ro.build.version.release": "16",
    "ro.build.version.sdk": "36",
    "ro.build.version.incremental": "26051814",
    "ro.product.cpu.abilist": "armeabi-v7a,armeabi",
    "ro.build.type": "userdebug"
  },
  "screen": {
    "width": 1920,
    "height": 1080,
    "physical": [
      3840,
      2160
    ],
    "override": [
      1920,
      1080
    ],
    "density": 320
  },
  "window": {
    "mCurrentFocus": "Window{696d48a u0 OverlayRootView Window}",
    "mFocusedApp": "ActivityRecord{81470731 u0 com.realtek.tv/.MainActivity t159}",
    "component": "com.realtek.tv/.MainActivity"
  },
  "page": {
    "package": null,
    "node_count": 27,
    "summary_node_count": 17,
    "summary_truncated": false,
    "nodes": [
      {
        "path": "0",
        "source": "a11y",
        "class": "android.widget.FrameLayout",
        "resource_id": "com.realtek.tv:id/overlay_root_view",
        "package": "com.realtek.tv",
        "bounds": [
          0,
          0,
          1920,
          1080
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      },
      {
        "path": "0/0",
        "source": "a11y",
        "class": "android.widget.FrameLayout",
        "resource_id": "com.realtek.tv:id/fragment_container",
        "package": "com.realtek.tv",
        "bounds": [
          0,
          0,
          1920,
          1080
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1",
        "source": "a11y",
        "class": "android.widget.FrameLayout",
        "resource_id": "com.realtek.tv:id/side_panel",
        "package": "com.realtek.tv",
        "bounds": [
          1200,
          0,
          1920,
          1080
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      },
      {
        "path": "0/1/0",
        "source": "a11y",
        "class": "android.widget.FrameLayout",
        "resource_id": "com.realtek.tv:id/side_fragment_container",
        "package": "com.realtek.tv",
        "bounds": [
          1200,
          0,
          1920,
          1080
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 1
      },
      {
        "path": "0/1/0/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "labels": [
          "Subtitle Settings"
        ],
        "resource_id": "com.realtek.tv:id/side_panel_title",
        "package": "com.realtek.tv",
        "bounds": [
          1200,
          54,
          1920,
          119
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": true,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0",
        "source": "a11y",
        "class": "android.widget.GridView",
        "resource_id": "com.realtek.tv:id/side_panel_list",
        "package": "com.realtek.tv",
        "bounds": [
          1200,
          174,
          1920,
          1080
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "scroll"
        ],
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 4
      },
      {
        "path": "0/1/0/0/1/0/0",
        "source": "a11y",
        "class": "android.widget.RelativeLayout",
        "package": "com.realtek.tv",
        "bounds": [
          1200,
          174,
          1920,
          270
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click"
        ],
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 1
      },
      {
        "path": "0/1/0/0/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "labels": [
          "Subtitle Setting"
        ],
        "resource_id": "com.realtek.tv:id/title",
        "package": "com.realtek.tv",
        "bounds": [
          1200,
          210,
          1920,
          248
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "package": "com.realtek.tv",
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
        "focused": true,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      },
      {
        "path": "0/1/0/0/1/0/1/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "com.realtek.tv:id/radio_button",
        "package": "com.realtek.tv",
        "bounds": [
          1264,
          270,
          1376,
          366
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "check"
        ],
        "focused": false,
        "selected": false,
        "checked": true,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/1/1/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "labels": [
          "Off"
        ],
        "resource_id": "com.realtek.tv:id/title",
        "package": "com.realtek.tv",
        "bounds": [
          1376,
          296,
          1880,
          339
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": true,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/2",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "package": "com.realtek.tv",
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
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      },
      {
        "path": "0/1/0/0/1/0/2/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "com.realtek.tv:id/radio_button",
        "package": "com.realtek.tv",
        "bounds": [
          1264,
          366,
          1376,
          462
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "check"
        ],
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/2/1/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "labels": [
          "Basic"
        ],
        "resource_id": "com.realtek.tv:id/title",
        "package": "com.realtek.tv",
        "bounds": [
          1376,
          392,
          1880,
          435
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/3",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "package": "com.realtek.tv",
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
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      },
      {
        "path": "0/1/0/0/1/0/3/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "com.realtek.tv:id/radio_button",
        "package": "com.realtek.tv",
        "bounds": [
          1264,
          462,
          1376,
          558
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "check"
        ],
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/3/1/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "labels": [
          "Hearing Impaired"
        ],
        "resource_id": "com.realtek.tv:id/title",
        "package": "com.realtek.tv",
        "bounds": [
          1376,
          488,
          1880,
          531
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      }
    ]
  },
  "focus": {
    "status": "found",
    "candidate_count": 1,
    "candidates": [
      {
        "path": "0/1/0/0/1/0/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "package": "com.realtek.tv",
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
        "focused": true,
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      }
    ],
    "node": {
      "path": "0/1/0/0/1/0/1",
      "source": "a11y",
      "class": "android.widget.LinearLayout",
      "package": "com.realtek.tv",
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
      "focused": true,
      "selected": false,
      "checked": false,
      "enabled": true,
      "visible_to_user": true,
      "children_count": 2
    },
    "context": {
      "ancestors": [
        {
          "path": "0",
          "source": "a11y",
          "class": "android.widget.FrameLayout",
          "resource_id": "com.realtek.tv:id/overlay_root_view",
          "package": "com.realtek.tv",
          "bounds": [
            0,
            0,
            1920,
            1080
          ],
          "bounds_kind": "screen_reading",
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 2
        },
        {
          "path": "0/1",
          "source": "a11y",
          "class": "android.widget.FrameLayout",
          "resource_id": "com.realtek.tv:id/side_panel",
          "package": "com.realtek.tv",
          "bounds": [
            1200,
            0,
            1920,
            1080
          ],
          "bounds_kind": "screen_reading",
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 2
        },
        {
          "path": "0/1/0",
          "source": "a11y",
          "class": "android.widget.FrameLayout",
          "resource_id": "com.realtek.tv:id/side_fragment_container",
          "package": "com.realtek.tv",
          "bounds": [
            1200,
            0,
            1920,
            1080
          ],
          "bounds_kind": "screen_reading",
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 1
        },
        {
          "path": "0/1/0/0",
          "source": "a11y",
          "class": "android.widget.LinearLayout",
          "package": "com.realtek.tv",
          "bounds": [
            1200,
            0,
            1920,
            1080
          ],
          "bounds_kind": "screen_reading",
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 2
        },
        {
          "path": "0/1/0/0/1",
          "source": "a11y",
          "class": "android.widget.RelativeLayout",
          "package": "com.realtek.tv",
          "bounds": [
            1200,
            174,
            1920,
            1080
          ],
          "bounds_kind": "screen_reading",
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 1
        },
        {
          "path": "0/1/0/0/1/0",
          "source": "a11y",
          "class": "android.widget.GridView",
          "resource_id": "com.realtek.tv:id/side_panel_list",
          "package": "com.realtek.tv",
          "bounds": [
            1200,
            174,
            1920,
            1080
          ],
          "bounds_kind": "screen_reading",
          "actions": [
            "focus",
            "scroll"
          ],
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 4
        }
      ],
      "siblings": [
        {
          "path": "0/1/0/0/1/0/0",
          "source": "a11y",
          "class": "android.widget.RelativeLayout",
          "package": "com.realtek.tv",
          "bounds": [
            1200,
            174,
            1920,
            270
          ],
          "bounds_kind": "screen_reading",
          "actions": [
            "click"
          ],
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 1
        },
        {
          "path": "0/1/0/0/1/0/2",
          "source": "a11y",
          "class": "android.widget.LinearLayout",
          "package": "com.realtek.tv",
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
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 2
        },
        {
          "path": "0/1/0/0/1/0/3",
          "source": "a11y",
          "class": "android.widget.LinearLayout",
          "package": "com.realtek.tv",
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
          "focused": false,
          "selected": false,
          "checked": false,
          "enabled": true,
          "visible_to_user": true,
          "children_count": 2
        }
      ],
      "children": [
        {
          "path": "0/1/0/0/1/0/1/0",
          "source": "a11y",
          "class": "android.widget.RadioButton",
          "resource_id": "com.realtek.tv:id/radio_button",
          "package": "com.realtek.tv",
          "bounds": [
            1264,
            270,
            1376,
            366
          ],
          "bounds_kind": "screen_reading",
          "actions": [
            "focus",
            "check"
          ],
          "focused": false,
          "selected": false,
          "checked": true,
          "enabled": true,
          "visible_to_user": true
        }
      ]
    }
  },
  "evidence": {
    "align_rules": {
      "R0": "两侧各唯一根 → 同一窗口根",
      "R1": "pred_visible_rect(view)==a11y bounds 且 res-id/class 谓词成立且双向候选唯一",
      "R2": "两侧各自唯一 focused 且 class 谓词成立",
      "R3": "父已配对时 a11y 子序列到 view 子序列的保序全注入解唯一才采用",
      "predicate_resid": "view 侧 app:id/X 归一化为 <段包名>:id/X 后字符串相等（同为 None 也算）",
      "predicate_class": "view 类名为框架类时要求与 a11y 类名完全相等；自定义类不要求（会被 a11y 替换）"
    },
    "align_stats": {
      "a11y_nodes": 27,
      "view_nodes": 0,
      "paired": 0,
      "by_reason": {},
      "geom_exact": 0,
      "geom_clip": 0,
      "geom_drift": 0,
      "geom_na": 0,
      "class_substituted": 0,
      "a11y_unpaired": 27,
      "view_unpaired": 0,
      "dumpsys_only_inserted": 0,
      "unexplained_visible_not_in_a11y": [],
      "seq_refused": [],
      "align_skipped": null,
      "window_note": null
    },
    "source_consistency": {
      "dumpsys_taken_twice": false,
      "drift": false,
      "detail": null,
      "note": "未抓取 dumpsys"
    },
    "segment_match_note": null
  },
  "warnings": [],
  "full_tree_available": true
}
```

</details>


## 5. get_full_tree · a11y + dumpsys

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:06:39 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.34 s** · 服务端总计：1.34 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.9 ms |
| `capture_tree` | 1292.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Subtitle-Settings-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:06:40 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：1.03 s** · 服务端总计：1.03 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.7 ms |
| `capture_tree` | 980.5 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Subtitle-Settings-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 15:06:41 · 调用参数：`{}` · 状态：已返回

**调用总耗时：1.02 s** · 服务端总计：1.02 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.8 ms |
| `capture_tree` | 976.5 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Subtitle-Settings-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T15:06:42",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "focus": {
    "status": "found",
    "path": "0/1/0/0/1/0/1"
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
          "Subtitle Settings"
        ]
      },
      {
        "path": "0/1/0/0/1/0/0",
        "source": "a11y",
        "class": "android.widget.RelativeLayout",
        "bounds": [
          1200,
          174,
          1920,
          270
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "click"
        ],
        "labels": [
          "Subtitle Setting"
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
        "focused": true,
        "labels": [
          "Off"
        ]
      },
      {
        "path": "0/1/0/0/1/0/1/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "com.realtek.tv:id/radio_button",
        "bounds": [
          1264,
          270,
          1376,
          366
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "check"
        ],
        "checked": true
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
          "Basic"
        ]
      },
      {
        "path": "0/1/0/0/1/0/2/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "com.realtek.tv:id/radio_button",
        "bounds": [
          1264,
          366,
          1376,
          462
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "check"
        ],
        "checked": false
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
          "Hearing Impaired"
        ]
      },
      {
        "path": "0/1/0/0/1/0/3/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "com.realtek.tv:id/radio_button",
        "bounds": [
          1264,
          462,
          1376,
          558
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "check"
        ],
        "checked": false
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Subtitle-Settings.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
