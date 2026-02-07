# Reminder（提醒卡片）接口文档

本文档整理了Reminder卡片的存储更新、删除和通过pageId查询的接口，以及对应的请求体、响应体和CardProvider构造结构。

## 1. 存储/更新接口

**接口地址：** `POST /api/reminder-card/config`

**请求头：**
- `Authorization: Bearer {token}`

**请求体：**
```json
[
  {
    "id": 1,
    "pageId": 1,
    "size": 2,
    "componentKey": "reminder_card",
    "x": 0,
    "y": 0,
    "frameVisible": 1,
    "frameDashed": 0,
    "frameCornerRadius": 4,
    "frameThickness": 2,
    "frameColor": 16777215,
    "frameMargin": 8,
    "tasks": [
      {
        "text": "完成作业",
        "emoji": "📝",
        "time": "18:00"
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
      "componentKey": "reminder_card",
      "x": 0,
      "y": 0,
      "frameVisible": 1,
      "frameDashed": 0,
      "frameCornerRadius": 4,
      "frameThickness": 2,
      "frameColor": 16777215,
      "frameMargin": 8,
      "tasks": [
        {
          "text": "完成作业",
          "emoji": "📝",
          "time": "18:00"
        }
      ]
    }
  ]
}
```

## 2. 删除接口

**接口地址：** `DELETE /api/reminder-card/config/{id}`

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

**说明：** 通过统一的页面卡片配置查询接口获取，返回的`PageCardConfigsVO`中包含`reminderDTOS`字段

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
    "reminderDTOS": [
      {
        "id": 1,
        "pageId": 1,
        "size": 2,
        "componentKey": "reminder_card",
        "x": 0,
        "y": 0,
        "frameVisible": 1,
        "frameDashed": 0,
        "frameCornerRadius": 4,
        "frameThickness": 2,
        "frameColor": 16777215,
        "frameMargin": 8,
        "tasks": [
          {
            "text": "完成作业",
            "emoji": "📝",
            "time": "18:00"
          }
        ]
      }
    ]
  }
}
```

## 4. CardProvider构造结构

**类名：** `ReminderCardProvider`

**实现接口：** `CardProvider`

**主要方法：**
- `getConfigTag()`: 返回 `"Reminder"`
- `buildComponents(PageVO page, String deviceCountry, String deviceLanguage, String deviceCity)`: 构建提醒组件数据

**依赖服务：**
- `ReminderMapper`: 获取提醒配置和任务数据

### 4.1 ComponentData结构

```json
{
  "type": "reminder_card",
  "size": 2,
  "x": 0,
  "y": 0,
  "frame_visible": 1,
  "frame_dashed": 0,
  "frame_corner_radius": 4,
  "frame_thickness": 2,
  "frame_color": 16777215,
  "frame_margin": 8,
  "data": {
    "titel": "Today's Reminders",
    "items": [
      {
        "time": "18:00",
        "event": "完成作业",
        "icon_id": 4
      },
      {
        "time": "20:00",
        "event": "运动",
        "icon_id": 2
      }
    ]
  }
}
```

**字段说明：**
- `type`: 固定值 `"reminder_card"`，标识提醒卡片
- `size`: 卡片尺寸
- `x`, `y`: 卡片位置坐标
- `frame_visible`: 边框是否可见（0/1）
- `frame_dashed`: 边框是否为虚线（0/1）
- `frame_corner_radius`: 边框圆角半径
- `frame_thickness`: 边框厚度
- `frame_color`: 边框颜色（RGB整数值）
- `frame_margin`: 边框边距
- `data`: 提醒数据对象，包含：
  - `titel`: 标题，固定值 `"Today's Reminders"`（注意：字段名为`titel`，非`title`）
  - `items`: 提醒项列表，每个元素包含：
    - `time`: 提醒时间（格式：HH:mm），从`LocalTime`截取前5个字符
    - `event`: 提醒内容（任务文本）
    - `icon_id`: 图标ID（整数），通过emoji映射得到

**图标映射关系：**
- `"📝"` → 4 (PENCIL)
- `"⚽"` → 2 (BALL)
- `"🌙"` → 10 (MOON)
- `"🛁"` → 5 (WASH)
- `"💧"` → 6 (WATER)
- `"🚌"` → 7 (BUS)
- `"🎮"` → 8 (GAME)
- `"🎵"` → 9 (MUSIC)
- `"👕"` → 11 (CLOTHES)
- 其他emoji可能映射到其他图标ID

**数据来源：**
- 提醒配置：根据页面ID（`pageId`）查询该页面的所有提醒配置
- 提醒任务：根据配置ID（`configId`）查询该配置下的所有提醒任务

---

**文档版本：** 1.0  
**最后更新：** 2024年

