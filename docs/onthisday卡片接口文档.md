# Onthisday（历史上的今天）接口文档

本文档整理了Onthisday卡片的存储更新、删除和通过pageId查询的接口，以及对应的请求体、响应体和CardProvider构造结构。

## 1. 存储/更新接口

**接口地址：** `POST /api/onthisday/config`

**请求头：**
- `Authorization: Bearer {token}`

**请求体：**
```json
[
  {
    "id": 1,
    "pageId": 1,
    "x": 0,
    "y": 0,
    "size": 2,
    "frameVisible": 1,
    "frameDashed": 0,
    "frameCornerRadius": 4,
    "frameThickness": 2,
    "frameColor": 16777215,
    "frameMargin": 8
  }
]
```

**响应体：**
```json
{
  "code": 200,
  "message": "操作成功",
  "data": [
    {
      "id": 1,
      "pageId": 1,
      "x": 0,
      "y": 0,
      "size": 2,
      "frameVisible": 1,
      "frameDashed": 0,
      "frameCornerRadius": 4,
      "frameThickness": 2,
      "frameColor": 16777215,
      "frameMargin": 8
    }
  ]
}
```

## 2. 删除接口

**接口地址：** `DELETE /api/onthisday/config/{id}`

**请求头：**
- `Authorization: Bearer {token}`

**路径参数：**
- `id`: 配置ID列表（多个ID用逗号分隔）

**响应体：**
```json
{
  "code": 200,
  "message": "操作成功",
  "data": null
}
```

## 3. 通过pageId查询接口

**接口地址：** `GET /api/pages/{pageId}/cards`

**说明：** 通过统一的页面卡片配置查询接口获取，返回的`PageCardConfigsVO`中包含`onthisdayVOS`字段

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
    "onthisdayVOS": [
      {
        "id": 1,
        "pageId": 1,
        "x": 0,
        "y": 0,
        "size": 2,
        "frameVisible": 1,
        "frameDashed": 0,
        "frameCornerRadius": 4,
        "frameThickness": 2,
        "frameColor": 16777215,
        "frameMargin": 8
      }
    ]
  }
}
```

## 4. CardProvider构造结构

**类名：** `OnthisdayCardProvider`

**实现接口：** `CardProvider`

**主要方法：**
- `getConfigTag()`: 返回 `"Onthisday"`
- `buildComponents(PageVO page, String deviceCountry, String deviceLanguage, String deviceCity)`: 构建历史上的今天组件数据

**依赖服务：**
- `OnthisdayService`: 获取历史上的今天配置和数据

### 4.1 ComponentData结构

```json
{
  "title": "On this day",
  "type": "onthisday",
  "size": 2,
  "x": 0,
  "y": 0,
  "frame_visible": 1,
  "frame_dashed": 0,
  "frame_corner_radius": 4,
  "frame_thickness": 2,
  "frame_color": 16777215,
  "frame_margin": 8,
  "subtitle": "1 15",
  "body_text": "Event 1Event 2Event 3"
}
```

**字段说明：**
- `title`: 固定值 `"On this day"`，卡片标题
- `type`: 历史上的今天卡片类型（从`OnthisdayVO`获取）
- `size`: 卡片尺寸
- `x`, `y`: 卡片位置坐标
- `frame_visible`: 边框是否可见（0/1）
- `frame_dashed`: 边框是否为虚线（0/1）
- `frame_corner_radius`: 边框圆角半径
- `frame_thickness`: 边框厚度
- `frame_color`: 边框颜色（RGB整数值）
- `frame_margin`: 边框边距
- `subtitle`: 副标题，格式为"月 日"（如 "1 15" 表示1月15日）
- `body_text`: 正文内容，由历史事件列表（`data_list`）拼接而成，所有事件文本直接连接

**数据来源：**
- 根据设备城市（`deviceCity`）获取当前日期的历史事件数据
- 历史事件数据通过`OnthisdayService.selectOnthisdayData()`获取

---

**文档版本：** 1.0  
**最后更新：** 2024年

