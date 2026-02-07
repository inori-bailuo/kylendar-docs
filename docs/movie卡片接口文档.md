# Movie（电影卡片）接口文档

本文档整理了Movie卡片的存储更新、删除和通过pageId查询的接口，以及对应的请求体、响应体和CardProvider构造结构。

## 1. 存储/更新接口

**接口地址：** `POST /api/movie/config`

**请求头：**
- `Authorization: Bearer {token}`

**请求体：**
```json
[
  {
    "id": 1,
    "pageId": 1,
    "size": 2,
    "category": "Action,Adventure",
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
  "message": "新增 | 更新电影配置成功",
  "data": [
    {
      "id": 1,
      "pageId": 1,
      "size": 2,
      "category": "Action,Adventure",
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

**接口地址：** `DELETE /api/movie/config/{id}`

**请求头：**
- `Authorization: Bearer {token}`

**路径参数：**
- `id`: 配置ID

**响应体：**
```json
{
  "code": 200,
  "message": "删除电影配置成功",
  "data": true
}
```

## 3. 通过pageId查询接口

**接口地址：** `GET /api/pages/{pageId}/cards`

**说明：** 通过统一的页面卡片配置查询接口获取，返回的`PageCardConfigsVO`中包含`movieVOS`字段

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
    "movieVOS": [
      {
        "id": 1,
        "pageId": 1,
        "size": 2,
        "category": "Action,Adventure",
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

**类名：** `MovieCardProvider`

**实现接口：** `CardProvider`

**主要方法：**
- `getConfigTag()`: 返回 `"Movie"`
- `buildComponents(PageVO page, String deviceCountry, String deviceLanguage, String deviceCity)`: 构建电影组件数据

**依赖服务：**
- `MovieService`: 获取电影配置和推荐数据
- `RedisUtil`: 获取当日推荐电影缓存
- `TimeUtil`: 时间转换工具

### 4.1 ComponentData结构

```json
{
  "type": "movie",
  "x": 0,
  "y": 0,
  "left_title": "The Matrix",
  "left_info": "1999 · Action | Sci-Fi | Thriller · 136 min",
  "left_director": "Lana Wachowski, Lilly Wachowski",
  "left_synopsis": "A computer hacker learns from mysterious rebels about the true nature of his reality...",
  "poster_bin_path": "https://image.tmdb.org/t/p/w500/f89U3ADr1oiB1s9GkdPOEpXUk5H.jpg",
  "poster_width": 339,
  "poster_height": 480,
  "poster_info": "Welcome to the Real World",
  "frame_visible": 1,
  "frame_dashed": 0,
  "frame_corner_radius": 4,
  "frame_thickness": 2,
  "frame_color": 16777215,
  "frame_margin": 8
}
```

**字段说明：**
- `type`: 固定值 `"movie"`，标识电影卡片
- `x`, `y`: 卡片位置坐标
- `left_title`: 电影名称
- `left_info`: 电影信息（年份 · 类别 · 时长），类别最多显示3个，用" | "分隔
- `left_director`: 导演名称
- `left_synopsis`: 电影简介
- `poster_bin_path`: 电影海报图片URL
- `poster_width`: 海报宽度（固定值339）
- `poster_height`: 海报高度（固定值480）
- `poster_info`: 海报信息（电影标语，如果没有则根据评分生成描述）
- `frame_visible`: 边框是否可见（0/1）
- `frame_dashed`: 边框是否为虚线（0/1）
- `frame_corner_radius`: 边框圆角半径
- `frame_thickness`: 边框厚度
- `frame_color`: 边框颜色（RGB整数值）
- `frame_margin`: 边框边距

**特殊处理：**
- 电影类别处理：如果类别超过3个，只显示前3个，用" | "分隔
- 标语生成：如果电影没有标语（tagline），会根据评分（voteAverage）和评分数量（voteCount）生成描述

---

**文档版本：** 1.0  
**最后更新：** 2024年

