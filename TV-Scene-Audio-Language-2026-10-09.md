# Audio Language · 电视现场记录

[返回场景目录](TV-Scene-Reports-2026-10-09)

报告时间：2026-10-09 15:07:13 +0800

![电视画面：Audio Language](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Audio-Language.png)

> 红框来自焦点截图工具。各工具及两种模式分次采集，画面可能变化；单次耗时不代表稳定性能差异。

## 画面摘要

| 项目 | 读数 |
|---|---|
| 当前焦点 | English (Stereo) |
| 当前窗口 | com.realtek.tv/.MainActivity |
| 逻辑分辨率 | 1920×1080 |
| 物理分辨率 | 3840×2160 |
| 完整摘要节点 | 17 |
| 可见文字项 | 3 |

屏幕文字：Audio Language / English (Stereo)

## 调用概览

`no_dumpsys=false` = **a11y + dumpsys**；`no_dumpsys=true` = **仅 a11y**。其余工具固定使用仅 a11y。

| 工具 | 采集模式 | 参数 | 状态 | 调用总耗时 | 服务端总计 |
|---|---|---|---|---:|---:|
| `get_current_focus` | 仅 a11y | `{}` | 已返回 | 2.99 s | 2.99 s |
| `get_focus_screenshot` | 仅 a11y | `{}` | 已返回 | 2.01 s | 2.00 s |
| `get_screen_summary` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.23 s | 1.22 s |
| `get_screen_summary` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 977 ms | 974 ms |
| `get_full_tree` | a11y + dumpsys | `{"no_dumpsys": false}` | 已返回 | 1.24 s | 1.24 s |
| `get_full_tree` | 仅 a11y | `{"no_dumpsys": true}` | 已返回 | 984 ms | 980 ms |
| `get_visible_controls` | 仅 a11y | `{}` | 已返回 | 1.01 s | 1.00 s |

## 1. get_current_focus · 仅 a11y

返回精简的当前焦点节点信息，不返回祖先、同级节点或子节点。

采集时间 15:07:03 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.99 s** · 服务端总计：2.99 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 48.3 ms |
| `capture_tree` | 2938.8 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Audio-Language-01-get_current_focus.json)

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
    "label": "English (Stereo)"
  }
}
```

</details>


## 2. get_focus_screenshot · 仅 a11y

返回截图结果和 PNG；唯一 a11y 焦点用加粗红框标出。

采集时间 15:07:06 · 调用参数：`{}` · 状态：已返回

**调用总耗时：2.01 s** · 服务端总计：2.00 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 49.5 ms |
| `capture_tree` | 895.5 ms |
| `summarize` | 0.1 ms |
| `screenshot` | 1012.6 ms |
| `mark` | 40.6 ms |
| `encode` | 0.1 ms |
| `save` | 0.9 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Audio-Language-02-get_focus_screenshot.json)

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

采集时间 15:07:08 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.23 s** · 服务端总计：1.22 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.2 ms |
| `capture_tree` | 1179.8 ms |
| `summarize` | 0.1 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Audio-Language-03-get_screen_summary.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-observation/v1",
  "mode": "observe",
  "captured_at": "2026-10-09T15:07:09",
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
    "node_count": 17,
    "summary_node_count": 11,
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
          "Audio Language"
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
        "children_count": 1
      },
      {
        "path": "0/1/0/0/1/0/0",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "package": "com.realtek.tv",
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
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      },
      {
        "path": "0/1/0/0/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "com.realtek.tv:id/radio_button",
        "package": "com.realtek.tv",
        "bounds": [
          1264,
          174,
          1376,
          270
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
        "path": "0/1/0/0/1/0/0/1/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "labels": [
          "English (Stereo)"
        ],
        "resource_id": "com.realtek.tv:id/title",
        "package": "com.realtek.tv",
        "bounds": [
          1376,
          200,
          1683,
          243
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": true,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/0/1/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.realtek.tv:id/attribute_imageview_layout",
        "package": "com.realtek.tv",
        "bounds": [
          1688,
          174,
          1880,
          270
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
        "path": "0/1/0/0/1/0/0/1/1/0",
        "source": "a11y",
        "class": "android.widget.ImageView",
        "resource_id": "com.realtek.tv:id/attribute_one_imageview",
        "package": "com.realtek.tv",
        "bounds": [
          1688,
          174,
          1784,
          270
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
        "path": "0/1/0/0/1/0/0",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "package": "com.realtek.tv",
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
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      }
    ],
    "node": {
      "path": "0/1/0/0/1/0/0",
      "source": "a11y",
      "class": "android.widget.LinearLayout",
      "package": "com.realtek.tv",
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
          "children_count": 1
        }
      ],
      "siblings": [],
      "children": [
        {
          "path": "0/1/0/0/1/0/0/0",
          "source": "a11y",
          "class": "android.widget.RadioButton",
          "resource_id": "com.realtek.tv:id/radio_button",
          "package": "com.realtek.tv",
          "bounds": [
            1264,
            174,
            1376,
            270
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
      "a11y_nodes": 17,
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
      "a11y_unpaired": 16,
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

采集时间 15:07:09 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：977 ms** · 服务端总计：974 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 43.6 ms |
| `capture_tree` | 930.4 ms |
| `summarize` | 0.1 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Audio-Language-04-get_screen_summary.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-observation/v1",
  "mode": "observe",
  "captured_at": "2026-10-09T15:07:10",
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
    "node_count": 17,
    "summary_node_count": 11,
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
          "Audio Language"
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
        "children_count": 1
      },
      {
        "path": "0/1/0/0/1/0/0",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "package": "com.realtek.tv",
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
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      },
      {
        "path": "0/1/0/0/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "com.realtek.tv:id/radio_button",
        "package": "com.realtek.tv",
        "bounds": [
          1264,
          174,
          1376,
          270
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
        "path": "0/1/0/0/1/0/0/1/0/0",
        "source": "a11y",
        "class": "android.widget.TextView",
        "labels": [
          "English (Stereo)"
        ],
        "resource_id": "com.realtek.tv:id/title",
        "package": "com.realtek.tv",
        "bounds": [
          1376,
          200,
          1683,
          243
        ],
        "bounds_kind": "screen_reading",
        "focused": false,
        "selected": true,
        "checked": false,
        "enabled": true,
        "visible_to_user": true
      },
      {
        "path": "0/1/0/0/1/0/0/1/1",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "resource_id": "com.realtek.tv:id/attribute_imageview_layout",
        "package": "com.realtek.tv",
        "bounds": [
          1688,
          174,
          1880,
          270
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
        "path": "0/1/0/0/1/0/0/1/1/0",
        "source": "a11y",
        "class": "android.widget.ImageView",
        "resource_id": "com.realtek.tv:id/attribute_one_imageview",
        "package": "com.realtek.tv",
        "bounds": [
          1688,
          174,
          1784,
          270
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
        "path": "0/1/0/0/1/0/0",
        "source": "a11y",
        "class": "android.widget.LinearLayout",
        "package": "com.realtek.tv",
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
        "selected": false,
        "checked": false,
        "enabled": true,
        "visible_to_user": true,
        "children_count": 2
      }
    ],
    "node": {
      "path": "0/1/0/0/1/0/0",
      "source": "a11y",
      "class": "android.widget.LinearLayout",
      "package": "com.realtek.tv",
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
          "children_count": 1
        }
      ],
      "siblings": [],
      "children": [
        {
          "path": "0/1/0/0/1/0/0/0",
          "source": "a11y",
          "class": "android.widget.RadioButton",
          "resource_id": "com.realtek.tv:id/radio_button",
          "package": "com.realtek.tv",
          "bounds": [
            1264,
            174,
            1376,
            270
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
      "a11y_nodes": 17,
      "view_nodes": 0,
      "paired": 0,
      "by_reason": {},
      "geom_exact": 0,
      "geom_clip": 0,
      "geom_drift": 0,
      "geom_na": 0,
      "class_substituted": 0,
      "a11y_unpaired": 17,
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

采集时间 15:07:10 · 调用参数：`{"no_dumpsys": false}` · 状态：已返回

**调用总耗时：1.24 s** · 服务端总计：1.24 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.7 ms |
| `capture_tree` | 1193.0 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Audio-Language-05-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 6. get_full_tree · 仅 a11y

读取当前 TV 的完整控件树；需要详细诊断时使用。

采集时间 15:07:11 · 调用参数：`{"no_dumpsys": true}` · 状态：已返回

**调用总耗时：984 ms** · 服务端总计：980 ms

| 阶段 | 耗时 |
|---|---:|
| `connect` | 44.3 ms |
| `capture_tree` | 935.8 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Audio-Language-06-get_full_tree.json)

完整返回较长，见上方 JSON 文件；字段：`mode`, `generator`, `captured_at`, `primary_source`, `supplement_source`, `u2`, `device`, `screen`, `window`, `segment`, `source_consistency`, `segment_match_note`, `coordinate_note`, `align_rules`, `align_stats`, `tree_note`, `tree`, `dumpsys_only`, `focus`。


## 7. get_visible_controls · 仅 a11y

读取当前屏幕内的控件摘要和焦点，排除屏外节点与空布局。

采集时间 15:07:12 · 调用参数：`{}` · 状态：已返回

**调用总耗时：1.01 s** · 服务端总计：1.00 s

| 阶段 | 耗时 |
|---|---:|
| `connect` | 42.8 ms |
| `capture_tree` | 958.9 ms |
| `summarize` | 0.2 ms |

[完整工具返回 JSON（脱敏）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Audio-Language-07-get_visible_controls.json)

<details>
<summary>展开工具返回（脱敏）</summary>

```json
{
  "schema_version": "tv-visible/v1",
  "mode": "visible",
  "captured_at": "2026-10-09T15:07:13",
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
          "Audio Language"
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
          "English (Stereo)"
        ]
      },
      {
        "path": "0/1/0/0/1/0/0/0",
        "source": "a11y",
        "class": "android.widget.RadioButton",
        "resource_id": "com.realtek.tv:id/radio_button",
        "bounds": [
          1264,
          174,
          1376,
          270
        ],
        "bounds_kind": "screen_reading",
        "actions": [
          "focus",
          "check"
        ],
        "checked": true
      }
    ]
  }
}
```

</details>

## 原始版式与发布说明

[下载 HTML 报告（脱敏副本，保存后用浏览器打开）](https://raw.githubusercontent.com/wiki/FasenChen/TV-UITree/scene-reports/2026-10-09/Audio-Language.html)

仅设备标识、网络标识和本机路径做脱敏；工具字段、两种采集模式、返回状态及计时取自已有 HTML，未重新调用电视。原始本地报告保持不变。
