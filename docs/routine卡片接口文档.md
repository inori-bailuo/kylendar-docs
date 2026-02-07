# Routine（作息卡片）接口文档

本文档整理了Routine卡片的存储更新、删除和通过pageId查询的接口，以及对应的请求体、响应体和CardProvider构造结构。

## 1. 存储/更新接口

**接口地址：** `POST /api/routine-card/config`

**请求头：**

- `Authorization: Bearer {token}`

**请求体：**

```json
[
  {
    "id": 1,
    "pageId": 1,
    "size": 2,
    "componentKey": "routine_card",
    "x": 0,
    "y": 0,
    "frameVisible": 1,
    "frameDashed": 0,
    "frameCornerRadius": 4,
    "frameThickness": 2,
    "frameColor": 16777215,
    "frameMargin": 8,
    "routines": [
      {
        "id": 1,
        "name": "起床",
        "icon": "⏰",
        "time": "07:00"
      }
    ]
  }
]
```

**说明：** 

- 如果`id`为`null`，执行新增操作
- 如果`id`不为`null`，执行更新操作

**响应体：**

```json
{
  "code": 200,
  "message": "配置保存成功",
  "data": [
    {
      "id": 1,
      "pageId": 1,
      "size": 2,
      "componentKey": "routine_card",
      "x": 0,
      "y": 0,
      "frameVisible": 1,
      "frameDashed": 0,
      "frameCornerRadius": 4,
      "frameThickness": 2,
      "frameColor": 16777215,
      "frameMargin": 8,
      "routines": [
        {
          "id": 1,
          "name": "起床",
          "icon": "⏰",
          "time": "07:00"
        }
      ]
    }
  ]
}
```

## 2. 删除接口

**接口地址：** `DELETE /api/routine-card/config/{id}`

**请求头：**

- `Authorization: Bearer {token}`

**路径参数：**

- `id`: 配置ID

**响应体：**

```json
{
  "code": 200,
  "message": "配置删除成功",
  "data": null
}
```

## 3. 通过pageId查询接口

**接口地址：** `GET /api/pages/{pageId}/cards`

**说明：** 通过统一的页面卡片配置查询接口获取，返回的`PageCardConfigsVO`中包含`routineDTOS`字段

**请求头：**

- `Authorization: Bearer {token}`

**路径参数：**

- `pageId`: 页面ID

**响应体：**

```json
{
  "code": 200,
  "message": "查询成功",
  "data": {
    "routineDTOS": [
      {
        "id": 1,
        "pageId": 1,
        "size": 2,
        "componentKey": "routine_card",
        "x": 0,
        "y": 0,
        "frameVisible": 1,
        "frameDashed": 0,
        "frameCornerRadius": 4,
        "frameThickness": 2,
        "frameColor": 16777215,
        "frameMargin": 8,
        "routines": [
          {
            "id": 1,
            "name": "起床",
            "icon": "⏰",
            "time": "07:00"
          }
        ]
      }
    ]
  }
}
```

## 4. CardProvider构造结构

**类名：** `RoutineCardProvider`

**实现接口：** `CardProvider`

**主要方法：**

- `getConfigTag()`: 返回 `"Routine"`
- `buildComponents(PageVO page, String deviceCountry, String deviceLanguage, String deviceCity)`: 构建作息组件数据

**依赖服务：**

- `RoutineMapper`: 获取作息配置和作息项数据

### 4.1 ComponentData结构

```json
{
  "type": "routine_card",
  "size": 2,
  "x": 0,
  "y": 0,
  "title": "DAILY ROUTINE . EVERY DAY",
  "frame_visible": 1,
  "frame_dashed": 0,
  "frame_corner_radius": 4,
  "frame_thickness": 2,
  "frame_color": 16777215,
  "frame_margin": 8,
  "items": [
    {
      "time": "07:00",
      "event": "起床",
      "icon": 3
    },
    {
      "time": "12:00",
      "event": "午餐",
      "icon": 9
    },
    {
      "time": "22:00",
      "event": "睡觉",
      "icon": 10
    }
  ]
}
```

**字段说明：**

- `type`: 固定值 `"routine_card"`，标识作息卡片
- `size`: 卡片尺寸
- `x`, `y`: 卡片位置坐标
- `title`: 标题，固定值 `"DAILY ROUTINE . EVERY DAY"`
- `frame_visible`: 边框是否可见（0/1）
- `frame_dashed`: 边框是否为虚线（0/1）
- `frame_corner_radius`: 边框圆角半径
- `frame_thickness`: 边框厚度
- `frame_color`: 边框颜色（RGB整数值）
- `frame_margin`: 边框边距
- `items`: 作息项列表，每个元素包含：
  - `time`: 作息时间（格式：HH:mm），从`LocalTime`获取完整时间字符串
  - `event`: 作息名称
  - `icon`: 图标ID（整数），通过图标名称映射得到

**图标映射关系：**

- `"water"` → 7 (UI_ROUTINE_ICON_GLASSWATER)
- `"exercise"` → 6 (UI_ROUTINE_ICON_DUMBBELL)
- `"medicine"` → 2 (UI_ROUTINE_ICON_PILL)
- `"morning"` → 3 (UI_ROUTINE_ICON_SUN)
- `"night"` → 10 (UI_ROUTINE_ICON_MOON)
- `"reading"` → 1 (UI_ROUTINE_ICON_BOOK)
- `"coffee"` → 5 (UI_ROUTINE_ICON_COFFEE)
- `"meal"` → 9 (UI_ROUTINE_ICON_UTENSILS)
- `"shower"` → 8 (UI_ROUTINE_ICON_SHOWERHEAD)

**数据来源：**

- 作息配置：根据页面ID（`pageId`）查询该页面的所有作息配置
- 作息项：根据配置ID（`configId`）查询该配置下的所有作息项

---

**文档版本：** 1.0  
**最后更新：** 2024年
