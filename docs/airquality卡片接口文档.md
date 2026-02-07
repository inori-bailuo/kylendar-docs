# AirQuality（空气质量卡片）接口文档

本文档整理了AirQuality卡片的存储更新、删除和通过pageId查询的接口，以及对应的请求体、响应体和CardProvider构造结构。

## 1. 存储/更新接口

**接口地址：** `POST /api/air-quality/config`

**请求头：**
- `Authorization: Bearer {token}`

**请求体：**
```json
[
  {
    "id": 1,
    "pageId": 1,
    "size": 2,
    "country": "China",
    "city": "Beijing",
    "x": 0,
    "y": 0,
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
  "message": "增添成功",
  "data": [
    {
      "id": 1,
      "pageId": 1,
      "size": 2,
      "country": "China",
      "city": "Beijing",
      "x": 0,
      "y": 0,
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

**接口地址：** `DELETE /api/air-quality/config/{id}`

**请求头：**
- `Authorization: Bearer {token}`

**路径参数：**
- `id`: 配置ID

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

**说明：** 通过统一的页面卡片配置查询接口获取，返回的`PageCardConfigsVO`中包含`airQualityVOS`字段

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
    "airQualityVOS": [
      {
        "id": 1,
        "pageId": 1,
        "size": 2,
        "country": "China",
        "city": "Beijing",
        "x": 0,
        "y": 0,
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

**类名：** `AirQualityCardProvider`

**实现接口：** `CardProvider`

**主要方法：**
- `getConfigTag()`: 返回 `"AirQuality"`
- `buildComponents(PageVO page, String deviceCountry, String deviceLanguage, String deviceCity)`: 构建空气质量组件数据

**依赖服务：**
- `AirQualityMapper`: 获取空气质量配置和数据
- `WorldClockTimeZoneUtil`: 时区转换工具

### 4.1 ComponentData结构

```json
{
  "type": "air_qual",
  "size": 2,
  "x": 0,
  "y": 0,
  "frame_visible": 1,
  "frame_dashed": 0,
  "frame_corner_radius": 4,
  "frame_thickness": 2,
  "frame_color": 16777215,
  "frame_margin": 8,
  "updated": "UPDATED 14:30",
  "location": "LOC: Beijing",
  "aqi_value_text": "85",
  "aqi_value": 85,
  "aqi_label": "AQI [Moderate]",
  "pm_text": "PM10: [120] PM2.5: [65]",
  "advice_title": "ADVICE:",
  "advice_items": [
    "Overall: Air quality is moderate. Sensitive individuals may experience minor respiratory symptoms.",
    "Specific: Limit outdoor activities if you have respiratory conditions."
  ]
}
```

**字段说明：**
- `type`: 固定值 `"air_qual"`，标识空气质量卡片
- `size`: 卡片尺寸
- `x`, `y`: 卡片位置坐标
- `frame_visible`: 边框是否可见（0/1）
- `frame_dashed`: 边框是否为虚线（0/1）
- `frame_corner_radius`: 边框圆角半径
- `frame_thickness`: 边框厚度
- `frame_color`: 边框颜色（RGB整数值）
- `frame_margin`: 边框边距
- `updated`: 更新时间，格式为"UPDATED HH:mm"（使用设备所在城市的本地时间）
- `location`: 位置信息，格式为"LOC: {城市名}"
- `aqi_value_text`: AQI数值文本（字符串格式）
- `aqi_value`: AQI数值（整数）
- `aqi_label`: AQI标签，格式为"AQI [{描述}]"，描述根据AQI值确定（如"Good"、"Moderate"、"Unhealthy"等）
- `pm_text`: PM数值文本，格式为"PM10: [{pm10值}] PM2.5: [{pm2.5值}]"
- `advice_title`: 建议标题，固定值"ADVICE:"
- `advice_items`: 出行建议列表，包含两条建议：
  - 第一条：总体评估（根据AQI值）
  - 第二条：具体建议（根据PM10和PM2.5值）

**数据查询：**
- 根据配置的城市、国家、当前UTC日期和时间（截取到小时）查询空气质量数据
- 城市名称会转换为小写并替换空格为下划线

---

**文档版本：** 1.0  
**最后更新：** 2024年

