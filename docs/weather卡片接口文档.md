# Weather（天气卡片）接口文档

本文档整理了Weather卡片的存储更新、删除和通过pageId查询的接口，以及对应的请求体、响应体和CardProvider构造结构。

## 1. 存储/更新接口

### 1.1 今日天气卡片配置

**接口地址：** `POST /api/weather/today/config`

**请求头：**
- `Authorization: Bearer {token}`

**请求体：**
```json
[
  {
    "id": 1,
    "pageId": 1,
    "size": 2,
    "x": 0,
    "y": 0,
    "frameVisible": 1,
    "frameDashed": 0,
    "frameCornerRadius": 4,
    "frameThickness": 2,
    "frameColor": 16777215,
    "frameMargin": 8,
    "tempUnit": "C",
    "city": "Beijing"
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
      "size": 2,
      "x": 0,
      "y": 0,
      "frameVisible": 1,
      "frameDashed": 0,
      "frameCornerRadius": 4,
      "frameThickness": 2,
      "frameColor": 16777215,
      "frameMargin": 8,
      "tempUnit": "C",
      "city": "Beijing"
    }
  ]
}
```

### 1.2 周天气卡片配置

**接口地址：** `POST /api/weather/weekly/config`

**请求头：**
- `Authorization: Bearer {token}`

**请求体：** 同今日天气卡片配置

**响应体：** 同今日天气卡片配置

## 2. 删除接口

### 2.1 删除今日天气卡片配置

**接口地址：** `DELETE /api/weather/today/config/{id}`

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

### 2.2 删除周天气卡片配置

**接口地址：** `DELETE /api/weather/weekly/config/{id}`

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

### 3.1 查询今日天气卡片配置

**接口地址：** `GET /api/weather/today/config?pageId={pageId}`

**请求头：**
- `Authorization: Bearer {token}`

**查询参数：**
- `pageId`: 页面ID

**响应体：**
```json
{
  "code": 200,
  "message": "操作成功",
  "data": [
    {
      "id": 1,
      "pageId": 1,
      "size": 2,
      "x": 0,
      "y": 0,
      "frameVisible": 1,
      "frameDashed": 0,
      "frameCornerRadius": 4,
      "frameThickness": 2,
      "frameColor": 16777215,
      "frameMargin": 8,
      "tempUnit": "C",
      "city": "Beijing"
    }
  ]
}
```

### 3.2 查询周天气卡片配置

**接口地址：** `GET /api/weather/weekly/config?pageId={pageId}`

**请求头：**
- `Authorization: Bearer {token}`

**查询参数：**
- `pageId`: 页面ID

**响应体：** 同今日天气卡片配置查询响应

### 3.3 通过统一接口查询

**接口地址：** `GET /api/pages/{pageId}/cards`

**说明：** 通过统一的页面卡片配置查询接口获取，返回的`PageCardConfigsVO`中包含`weatherTodayConfigs`和`weatherWeeklyConfigs`字段

**请求头：**
- `Authorization: Bearer {token}`

**路径参数：**
- `pageId`: 页面ID

## 4. CardProvider构造结构

**类名：** `WeatherCardProvider`

**实现接口：** `CardProvider`

**主要方法：**
- `getConfigTag()`: 返回 `"Weather"`
- `buildComponents(PageVO page, String deviceCountry, String deviceLanguage, String deviceCity)`: 构建天气组件数据

**依赖服务：**
- `WeatherService`: 获取天气配置数据
- `WeatherMapper`: 获取天气数据
- `WorldClockTimeZoneUtil`: 时区转换工具

### 4.1 ComponentData结构

#### 4.1.1 今日天气卡片（type: "weather_today"）

```json
{
  "type": "weather_today",
  "size": 2,
  "x": 0,
  "y": 0,
  "frame_visible": 1,
  "frame_dashed": 0,
  "frame_corner_radius": 4,
  "frame_thickness": 2,
  "frame_color": 16777215,
  "frame_margin": 8,
  "temp_unit": "C",
  "data_list": [
    {
      "title": "Today",
      "items": [
        {
          "label": "08:00",
          "temp_c": 25,
          "icon": 1000
        },
        {
          "label": "12:00",
          "temp_c": 28,
          "icon": 1000
        },
        {
          "label": "16:00",
          "temp_c": 26,
          "icon": 1000
        },
        {
          "label": "20:00",
          "temp_c": 24,
          "icon": 1000
        }
      ],
      "timeline_vals": ["08:00", "12:00", "16:00", "20:00"]
    }
  ]
}
```

**字段说明：**
- `type`: 固定值 `"weather_today"`，标识今日天气卡片
- `size`: 卡片尺寸
- `x`, `y`: 卡片位置坐标
- `frame_visible`: 边框是否可见（0/1）
- `frame_dashed`: 边框是否为虚线（0/1）
- `frame_corner_radius`: 边框圆角半径
- `frame_thickness`: 边框厚度
- `frame_color`: 边框颜色（RGB整数值）
- `frame_margin`: 边框边距
- `temp_unit`: 温度单位（"C" 或 "F"）
- `data_list`: 天气数据列表，每个元素包含：
  - `title`: 标题（如 "Today"）
  - `items`: 天气项列表，每个项包含：
    - `label`: 时间标签（已转换为本地时间）
    - `temp_c`: 温度值（摄氏度）
    - `icon`: 天气图标代码
  - `timeline_vals`: 时间轴值列表（已转换为本地时间）

#### 4.1.2 周天气卡片（type: "weekly_weather"）

```json
{
  "type": "weekly_weather",
  "size": 2,
  "x": 0,
  "y": 0,
  "frame_visible": 1,
  "frame_dashed": 0,
  "frame_corner_radius": 4,
  "frame_thickness": 2,
  "frame_color": 16777215,
  "frame_margin": 8,
  "temp_unit": "C",
  "current": {
    "city_name": "Beijing",
    "current_temp": 25,
    "weather_desc": "Sunny",
    "today_low": 20,
    "today_high": 28,
    "current_icon": 1000,
    "today_weekday": 1
  },
  "weekly": [
    {
      "weekday": 1,
      "low": 20,
      "high": 28,
      "icon": 1000
    },
    {
      "weekday": 2,
      "low": 22,
      "high": 30,
      "icon": 1000
    }
  ]
}
```

**字段说明：**
- `type`: 固定值 `"weekly_weather"`，标识周天气卡片
- `size`, `x`, `y`, `frame_*`: 同今日天气卡片
- `temp_unit`: 温度单位（"C" 或 "F"）
- `current`: 当前天气信息对象：
  - `city_name`: 城市名称
  - `current_temp`: 当前温度
  - `weather_desc`: 天气描述
  - `today_low`: 今日最低温度
  - `today_high`: 今日最高温度
  - `current_icon`: 当前天气图标代码
  - `today_weekday`: 今日星期（0=周日，1=周一，...）
- `weekly`: 周天气列表，每个元素包含：
  - `weekday`: 星期（0=周日，1=周一，...）
  - `low`: 最低温度
  - `high`: 最高温度
  - `icon`: 天气图标代码

---

**文档版本：** 1.0  
**最后更新：** 2024年

