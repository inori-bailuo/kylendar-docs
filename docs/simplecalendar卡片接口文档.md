# SimpleCalendar（简洁日历卡片）接口文档

本文档整理了SimpleCalendar卡片的存储更新、删除和通过pageId查询的接口，以及对应的请求体、响应体和CardProvider构造结构。

## 1. 存储/更新接口

**接口地址：** `POST /api/simpleCalendar/config`

**请求头：**
- `Authorization: Bearer {token}`

**请求体：**
```json
[
  {
    "id": 1,
    "pageId": 1,
    "componentKey": "simpleCalendar",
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

**说明：** 
- 如果`id`为`null`，执行新增操作
- 如果`id`不为`null`，执行更新操作

**响应体：**
```json
{
  "code": 200,
  "message": "更新布局信息成功",
  "data": [
    {
      "id": 1,
      "pageId": 1,
      "componentKey": "simpleCalendar",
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

**接口地址：** `DELETE /api/simpleCalendar/config/{id}`

**请求头：**
- `Authorization: Bearer {token}`

**路径参数：**
- `id`: 配置ID

**响应体：**
```json
{
  "code": 200,
  "message": "删除布局信息成功",
  "data": null
}
```

## 3. 通过pageId查询接口

**接口地址：** `GET /api/pages/{pageId}/cards`

**说明：** 通过统一的页面卡片配置查询接口获取，返回的`PageCardConfigsVO`中包含`simpleCalendarDTOS`字段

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
    "simpleCalendarDTOS": [
      {
        "id": 1,
        "pageId": 1,
        "componentKey": "simpleCalendar",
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

**类名：** `SimpleCalendarCardProvider`

**实现接口：** `CardProvider`

**主要方法：**
- `getConfigTag()`: 返回 `"SimpleCalendar"`
- `buildComponents(PageVO page, String deviceCountry, String deviceLanguage, String deviceCity)`: 构建简洁日历组件数据

**依赖服务：**
- `SimpleCalendarMapper`: 获取简洁日历配置数据
- `SimpleCalendarService`: 获取简洁日历配置
- `TimeUtil`: 时间转换工具

### 4.1 ComponentData结构

```json
{
  "x": 0,
  "y": 0,
  "type": "simple_calendar",
  "size": 2,
  "frame_visible": 1,
  "frame_dashed": 0,
  "frame_corner_radius": 4,
  "frame_thickness": 2,
  "frame_color": 16777215,
  "frame_margin": 8,
  "year": "2024",
  "month": "1",
  "selected_day": "15"
}
```

**字段说明：**
- `x`, `y`: 卡片位置坐标
- `type`: 固定值 `"simple_calendar"`，标识简洁日历卡片
- `size`: 卡片尺寸
- `frame_visible`: 边框是否可见（0/1）
- `frame_dashed`: 边框是否为虚线（0/1）
- `frame_corner_radius`: 边框圆角半径
- `frame_thickness`: 边框厚度
- `frame_color`: 边框颜色（RGB整数值）
- `frame_margin`: 边框边距
- `year`: 年份（字符串格式），从设备所在国家的当前日期获取
- `month`: 月份（字符串格式，1-12），从设备所在国家的当前日期获取
- `selected_day`: 选中的日期（字符串格式，1-31），从设备所在国家的当前日期获取

**日期来源：**
- 根据设备国家（`deviceCountry`）获取当前日期时间
- 使用`TimeUtil.countryTransformLocalDate()`进行时区转换

---

**文档版本：** 1.0  
**最后更新：** 2024年

