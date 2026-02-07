# Hydration（饮水卡片）接口文档

本文档整理了Hydration卡片的存储更新、删除和通过pageId查询的接口，以及对应的请求体、响应体和CardProvider构造结构。

## 1. 存储/更新接口

**接口地址：** `POST /api/hydration-card/config`

**请求头：**
- `Authorization: Bearer {token}`

**请求体：**
```json
[
  {
    "id": 1,
    "pageId": 1,
    "size": 2,
    "componentKey": "hydration_card",
    "title": "Hydration Card",
    "x": 0,
    "y": 0,
    "frameVisible": 1,
    "frameDashed": 0,
    "frameCornerRadius": 4,
    "frameThickness": 2,
    "frameColor": 16777215,
    "frameMargin": 8,
    "age": 25,
    "height": 170.0,
    "weight": 65.0,
    "volume": "2L"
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
  "message": "操作成功",
  "data": [
    {
      "id": 1,
      "pageId": 1,
      "size": 2,
      "componentKey": "hydration_card",
      "title": "Hydration Card",
      "x": 0,
      "y": 0,
      "frameVisible": 1,
      "frameDashed": 0,
      "frameCornerRadius": 4,
      "frameThickness": 2,
      "frameColor": 16777215,
      "frameMargin": 8,
      "age": 25,
      "height": 170.0,
      "weight": 65.0,
      "volume": "2L"
    }
  ]
}
```

## 2. 删除接口

**接口地址：** `DELETE /api/hydration-card/config/{id}`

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

**说明：** 通过统一的页面卡片配置查询接口获取，返回的`PageCardConfigsVO`中包含`hydrationDTOS`字段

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
    "hydrationDTOS": [
      {
        "id": 1,
        "pageId": 1,
        "size": 2,
        "componentKey": "hydration_card",
        "title": "Hydration Card",
        "x": 0,
        "y": 0,
        "frameVisible": 1,
        "frameDashed": 0,
        "frameCornerRadius": 4,
        "frameThickness": 2,
        "frameColor": 16777215,
        "frameMargin": 8,
        "age": 25,
        "height": 170.0,
        "weight": 65.0,
        "volume": "2L"
      }
    ]
  }
}
```

## 4. CardProvider构造结构

**类名：** `HydrationCardProvider`

**实现接口：** `CardProvider`

**主要方法：**
- `getConfigTag()`: 返回 `"Hydration"`
- `buildComponents(PageVO page, String deviceCountry, String deviceLanguage, String deviceCity)`: 构建饮水组件数据

**依赖服务：**
- `HydrationMapper`: 获取饮水配置数据

**特殊方法：**
- `calculateDailyWaterIntake(int age, double height, double weight)`: 计算每日建议饮水量（升）

### 4.1 ComponentData结构

```json
{
  "type": "hydration_card",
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
    "title": "HYDRATION",
    "water_amount": 2.1,
    "capacity": "VOLUME",
    "tip1": "Drink steadily throughout the day",
    "tip2": "Spread intake across the day",
    "tip3": "Aim for small sips regularly"
  }
}
```

**字段说明：**
- `type`: 固定值 `"hydration_card"`，标识饮水卡片
- `size`: 卡片尺寸
- `x`, `y`: 卡片位置坐标
- `frame_visible`: 边框是否可见（0/1）
- `frame_dashed`: 边框是否为虚线（0/1）
- `frame_corner_radius`: 边框圆角半径
- `frame_thickness`: 边框厚度
- `frame_color`: 边框颜色（RGB整数值）
- `frame_margin`: 边框边距
- `data`: 饮水数据对象，包含：
  - `title`: 标题，固定值 `"HYDRATION"`
  - `water_amount`: 每日建议饮水量（升），根据年龄、身高、体重计算得出，上限为2.5升
  - `capacity`: 容量单位，固定值 `"VOLUME"`
  - `tip1`: 提示1，固定值 `"Drink steadily throughout the day"`
  - `tip2`: 提示2，固定值 `"Spread intake across the day"`
  - `tip3`: 提示3，固定值 `"Aim for small sips regularly"`

**饮水量计算公式：**
- 综合考虑年龄、身高、体重三个因素
- 基于体重的计算：每公斤体重0.035升
- 基于身高的计算：身高每10厘米增加约0.1升
- 基于年龄的调整系数：根据年龄段应用不同系数
- 最终结果取上限2.5升

---

**文档版本：** 1.0  
**最后更新：** 2024年

