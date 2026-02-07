# Holiday（节假日卡片）接口文档

本文档整理了Holiday卡片的存储更新、删除和通过pageId查询的接口，以及对应的请求体、响应体和CardProvider构造结构。

## 1. 存储/更新接口

**接口地址：** `POST /api/holiday/config`

**说明：** 该接口通过Service层调用，Controller层可能不存在或使用统一接口

**请求头：**
- `Authorization: Bearer {token}`

**请求体：**
```json
[
  {
    "id": 1,
    "pageId": 1,
    "componentKey": "month_calendar",
    "config": {
      "year": 2024,
      "month": 1,
      "customEvents": [
        {
          "year": 2024,
          "month": 1,
          "day": 1,
          "label": "元旦"
        }
      ]
    }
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
      "componentKey": "month_calendar",
      "config": {
        "year": 2024,
        "month": 1,
        "customEvents": [
          {
            "year": 2024,
            "month": 1,
            "day": 1,
            "label": "元旦"
          }
        ]
      }
    }
  ]
}
```

## 2. 删除接口

**接口地址：** `DELETE /api/holiday/config/{id}`

**说明：** 该接口通过Service层调用，Controller层可能不存在或使用统一接口

**请求头：**
- `Authorization: Bearer {token}`

**路径参数：**
- `id`: 配置ID

**响应体：**
```json
{
  "code": 200,
  "message": "操作成功",
  "data": true
}
```

## 3. 通过pageId查询接口

**接口地址：** `GET /api/pages/{pageId}/cards`

**说明：** 通过统一的页面卡片配置查询接口获取，返回的`PageCardConfigsVO`中包含`holidayVOS`字段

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
    "holidayVOS": [
      {
        "id": 1,
        "pageId": 1,
        "componentKey": "month_calendar",
        "config": {
          "year": 2024,
          "month": 1,
          "customEvents": [
            {
              "year": 2024,
              "month": 1,
              "day": 1,
              "label": "元旦"
            }
          ]
        }
      }
    ]
  }
}
```

## 4. CardProvider构造结构

**类名：** `HolidayCardProvider`

**实现接口：** `CardProvider`

**主要方法：**
- `getConfigTag()`: 返回 `"Holiday"`
- `buildComponents(PageVO page, String deviceCountry, String deviceLanguage, String deviceCity)`: 构建节假日组件数据

**依赖服务：**
- `HolidayService`: 获取节假日配置和数据
- `HolidayMapper`: 获取节假日数据和自定义事件
- `TimeUtil`: 时间转换工具

### 4.1 ComponentData结构

```json
{
  "type": "month_calendar",
  "date_infos": [
    {
      "year": 2024,
      "month": 1,
      "day": 1,
      "has_event": false,
      "festival_text": "New Year's Day"
    },
    {
      "year": 2024,
      "month": 1,
      "day": 15,
      "has_event": true,
      "event_text": "自定义事件",
      "festival_text": "Martin Luther King Jr. Day"
    }
  ]
}
```

**字段说明：**
- `type`: 固定值 `"month_calendar"`，标识月历卡片
- `date_infos`: 日期信息列表，包含节假日和自定义事件，每个元素包含：
  - `year`: 年份
  - `month`: 月份（1-12）
  - `day`: 日期（1-31）
  - `has_event`: 是否有自定义事件（布尔值）
    - `false`: 仅官方节假日
    - `true`: 有自定义事件（可能同时有官方节假日）
  - `festival_text`: 官方节假日名称（如果该日期是官方节假日）
  - `event_text`: 自定义事件标签（如果`has_event`为`true`）

**数据来源：**
- 官方节假日：根据设备国家（`deviceCountry`）查询当前月份前后各2个月（共4个月）的节假日数据
- 自定义事件：从配置中获取该配置ID下的所有自定义事件
- 数据合并：将自定义事件合并到节假日信息中，如果同一日期既有官方节假日又有自定义事件，`has_event`为`true`，同时包含`festival_text`和`event_text`

**数据查询范围：**
- 查询当前月份前后各2个月的数据（共4个月）
- 如果未查询到数据，会触发定时任务生成数据后重新查询

---

**文档版本：** 1.0  
**最后更新：** 2024年

