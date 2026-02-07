# Outfit（穿搭卡片）接口文档

本文档整理了Outfit卡片的存储更新、删除和通过pageId查询的接口，以及对应的请求体、响应体和CardProvider构造结构。

## 1. 存储/更新接口

**接口地址：** `POST /api/beauty/outfit`

**请求头：**
- `Authorization: Bearer {token}`

**请求体：**
```json
[
  {
    "id": 1,
    "pageId": 1,
    "componentKey": "outFit",
    "x": 0,
    "y": 0,
    "size": 2,
    "country": "China",
    "city": "Beijing",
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
  "message": "布局配置更新成功",
  "data": [
    {
      "id": 1,
      "pageId": 1,
      "componentKey": "outFit",
      "x": 0,
      "y": 0,
      "size": 2,
      "country": "China",
      "city": "Beijing",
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

**接口地址：** `DELETE /api/beauty/outfit/{id}`

**请求头：**
- `Authorization: Bearer {token}`

**路径参数：**
- `id`: 配置ID

**响应体：**
```json
{
  "code": 200,
  "message": "布局配置删除成功",
  "data": null
}
```

## 3. 通过pageId查询接口

**接口地址：** `GET /api/pages/{pageId}/cards`

**说明：** 通过统一的页面卡片配置查询接口获取，返回的`PageCardConfigsVO`中包含`outFitVOS`字段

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
    "outFitVOS": [
      {
        "id": 1,
        "pageId": 1,
        "componentKey": "outFit",
        "x": 0,
        "y": 0,
        "size": 2,
        "country": "China",
        "city": "Beijing",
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

**类名：** `OutFitCardProvider`

**实现接口：** `CardProvider`

**主要方法：**
- `getConfigTag()`: 返回 `"OutFit"`
- `buildComponents(PageVO page, String deviceCountry, String deviceLanguage, String deviceCity)`: 构建穿搭组件数据

**依赖服务：**
- `OutFitService`: 获取穿搭配置数据
- `OutfitMapper`: 获取天气数据用于穿搭推荐
- `WorldClockTimeZoneUtil`: 时区转换工具

**特殊方法：**
- `generateRecommendation(OutFitDTO outFitDTO)`: 根据天气数据生成穿搭推荐

### 4.1 ComponentData结构

```json
{
  "type": "outfit",
  "size": 2,
  "x": 0,
  "y": 0,
  "weather_type": "Sunny",
  "temperature": "20 ~ 28℃",
  "outfit_desc": "T-Shirt + Jeans + Sneakers",
  "recommend_reason": "Perfect weather for casual wear",
  "outfit_icon_type": "casual",
  "frame_visible": 1,
  "frame_dashed": 0,
  "frame_corner_radius": 4,
  "frame_thickness": 2,
  "frame_color": 16777215,
  "frame_margin": 8
}
```

**字段说明：**
- `type`: 固定值 `"outfit"`，标识穿搭卡片
- `size`: 卡片尺寸
- `x`, `y`: 卡片位置坐标
- `weather_type`: 天气类型（如 "Sunny"、"Cloudy"、"Rainy"等），根据天气主代码（`mainCode`）映射
- `temperature`: 温度范围，格式为"{最低温度} ~ {最高温度}℃"
- `outfit_desc`: 穿搭描述，格式为"{上装} + {下装} + {鞋子}"，三件套组合
- `recommend_reason`: 推荐理由，根据天气数据生成的推荐原因说明
- `outfit_icon_type`: 穿搭图标类型（如 "casual"、"formal"、"sporty"等），根据天气条件确定
- `frame_visible`: 边框是否可见（0/1）
- `frame_dashed`: 边框是否为虚线（0/1）
- `frame_corner_radius`: 边框圆角半径
- `frame_thickness`: 边框厚度
- `frame_color`: 边框颜色（RGB整数值）
- `frame_margin`: 边框边距

**穿搭推荐逻辑：**
- 根据天气数据（温度、天气类型、风速、UV指数等）生成穿搭推荐
- 推荐包含三件套：上装、下装、鞋子
- 推荐理由和图标类型根据天气条件动态生成
- 如果今日天气信息未更新，会跳过该配置

**城市处理：**
- 城市名称会进行格式转换：下划线分隔转为空格，首字母大写
- 根据转换后的城市名称获取时区信息

---

**文档版本：** 1.0  
**最后更新：** 2024年

