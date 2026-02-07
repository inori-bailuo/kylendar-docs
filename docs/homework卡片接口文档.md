# Homework（作业卡片）接口文档

本文档整理了Homework卡片的存储更新、删除和通过pageId查询的接口，以及对应的请求体、响应体和CardProvider构造结构。

## 1. 存储/更新接口

**接口地址：** `POST /api/homework-card/config`

**请求头：**
- `Authorization: Bearer {token}`

**请求体：**
```json
[
  {
    "id": 1,
    "pageId": 1,
    "date": "2024-01-01",
    "size": 2,
    "componentKey": "homework_card",
    "x": 0,
    "y": 0,
    "frameVisible": 1,
    "frameDashed": 0,
    "frameCornerRadius": 4,
    "frameThickness": 2,
    "frameColor": 16777215,
    "frameMargin": 8,
    "items": [
      {
        "subject": "数学",
        "content": "完成练习册第10页",
        "completetime": "18:00",
        "icon": "MATH"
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
      "date": "2024-01-01",
      "size": 2,
      "componentKey": "homework_card",
      "x": 0,
      "y": 0,
      "frameVisible": 1,
      "frameDashed": 0,
      "frameCornerRadius": 4,
      "frameThickness": 2,
      "frameColor": 16777215,
      "frameMargin": 8,
      "items": [
        {
          "subject": "数学",
          "content": "完成练习册第10页",
          "completetime": "18:00",
          "icon": "MATH"
        }
      ]
    }
  ]
}
```

## 2. 删除接口

**接口地址：** `DELETE /api/homework-card/config/{id}`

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

**说明：** 通过统一的页面卡片配置查询接口获取，返回的`PageCardConfigsVO`中包含`homeworkDTOS`字段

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
    "homeworkDTOS": [
      {
        "id": 1,
        "pageId": 1,
        "date": "2024-01-01",
        "size": 2,
        "componentKey": "homework_card",
        "x": 0,
        "y": 0,
        "frameVisible": 1,
        "frameDashed": 0,
        "frameCornerRadius": 4,
        "frameThickness": 2,
        "frameColor": 16777215,
        "frameMargin": 8,
        "items": [
          {
            "subject": "数学",
            "content": "完成练习册第10页",
            "completetime": "18:00",
            "icon": "MATH"
          }
        ]
      }
    ]
  }
}
```

## 4. CardProvider构造结构

**类名：** `HomeworkCardProvider`

**实现接口：** `CardProvider`

**主要方法：**
- `getConfigTag()`: 返回 `"Homework"`
- `buildComponents(PageVO page, String deviceCountry, String deviceLanguage, String deviceCity)`: 构建作业组件数据

**依赖服务：**
- `HomeworkMapper`: 获取作业配置和作业项数据

### 4.1 ComponentData结构

```json
{
  "type": "homework",
  "size": 2,
  "x": 0,
  "y": 0,
  "frame_visible": 1,
  "frame_dashed": 0,
  "frame_corner_radius": 4,
  "frame_thickness": 2,
  "frame_color": 16777215,
  "frame_margin": 8,
  "title": "TODAY'S HOMEWORK",
  "date": "2024-01-01",
  "total": "",
  "items": [
    {
      "subject": "数学",
      "time": "18:00",
      "content": "完成练习册第10页",
      "icon": "math"
    },
    {
      "subject": "语文",
      "time": "19:00",
      "content": "背诵古诗三首",
      "icon": "chinese"
    }
  ]
}
```

**字段说明：**
- `type`: 固定值 `"homework"`，标识作业卡片
- `size`: 卡片尺寸
- `x`, `y`: 卡片位置坐标
- `frame_visible`: 边框是否可见（0/1）
- `frame_dashed`: 边框是否为虚线（0/1）
- `frame_corner_radius`: 边框圆角半径
- `frame_thickness`: 边框厚度
- `frame_color`: 边框颜色（RGB整数值）
- `frame_margin`: 边框边距
- `title`: 标题，固定值 `"TODAY'S HOMEWORK"`
- `date`: 作业日期（格式：yyyy-MM-dd）
- `total`: 总计（当前为空字符串）
- `items`: 作业项列表，每个元素包含：
  - `subject`: 科目名称
  - `time`: 完成时间（格式：HH:mm）
  - `content`: 作业内容
  - `icon`: 图标名称（小写格式，如 "math"、"chinese"）

**数据来源：**
- 作业配置：根据页面ID（`pageId`）查询该页面的所有作业配置
- 作业项：根据配置ID（`configId`）查询该配置下的所有作业项

---

**文档版本：** 1.0  
**最后更新：** 2024年

