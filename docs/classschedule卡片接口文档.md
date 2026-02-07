# ClassSchedule（课程表卡片）接口文档

本文档整理了ClassSchedule卡片的存储更新、删除和通过pageId查询的接口，以及对应的请求体、响应体和CardProvider构造结构。

## 1. 存储/更新接口

**接口地址：** `POST /api/classschedule/config`

**说明：** 该接口通过Service层调用，Controller层可能不存在或使用统一接口

**请求头：**
- `Authorization: Bearer {token}`

**请求体：**
```json
[
  {
    "id": 1,
    "pageId": 1,
    "componentKey": "curriculum",
    "x": 0,
    "y": 0,
    "size": 2,
    "title": "课程表",
    "frameVisible": 1,
    "frameDashed": 0,
    "frameCornerRadius": 4,
    "frameThickness": 2,
    "frameColor": 16777215,
    "frameMargin": 8,
    "days": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
    "periods": [
      {
        "time": "08:00",
        "endTime": "08:45",
        "label": 1
      }
    ],
    "schedule": [
      {
        "dayIndex": 0,
        "periodIndex": 0,
        "course": "数学",
        "time": "08:00",
        "endTime": "08:45"
      }
    ]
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
      "componentKey": "curriculum",
      "x": 0,
      "y": 0,
      "size": 2,
      "title": "课程表",
      "frameVisible": 1,
      "frameDashed": 0,
      "frameCornerRadius": 4,
      "frameThickness": 2,
      "frameColor": 16777215,
      "frameMargin": 8,
      "days": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "periods": [
        {
          "time": "08:00",
          "endTime": "08:45",
          "label": 1
        }
      ],
      "schedule": [
        {
          "dayIndex": 0,
          "periodIndex": 0,
          "course": "数学",
          "time": "08:00",
          "endTime": "08:45"
        }
      ]
    }
  ]
}
```

## 2. 删除接口

**接口地址：** `DELETE /api/classschedule/config/{id}`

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

**说明：** 通过统一的页面卡片配置查询接口获取，返回的`PageCardConfigsVO`中包含`classScheduleDTOS`字段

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
    "classScheduleDTOS": [
      {
        "id": 1,
        "pageId": 1,
        "componentKey": "curriculum",
        "x": 0,
        "y": 0,
        "size": 2,
        "title": "课程表",
        "frameVisible": 1,
        "frameDashed": 0,
        "frameCornerRadius": 4,
        "frameThickness": 2,
        "frameColor": 16777215,
        "frameMargin": 8,
        "days": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
        "periods": [
          {
            "time": "08:00",
            "endTime": "08:45",
            "label": 1
          }
        ],
        "schedule": [
          {
            "dayIndex": 0,
            "periodIndex": 0,
            "course": "数学",
            "time": "08:00",
            "endTime": "08:45"
          }
        ]
      }
    ]
  }
}
```

## 4. CardProvider构造结构

**类名：** `ClassScheduleCardProvider`

**实现接口：** `CardProvider`

**主要方法：**
- `getConfigTag()`: 返回 `"ClassSchedule"`
- `buildComponents(PageVO page, String deviceCountry, String deviceLanguage, String deviceCity)`: 构建课程表组件数据

**依赖服务：**
- `ClassScheduleService`: 获取课程表配置数据

### 4.1 ComponentData结构

#### 4.1.1 仅工作日课程表（type: "class_schedule_weekdays_only"）

当`componentKey`为`"curriculum"`时，生成仅工作日的课程表：

```json
{
  "type": "class_schedule_weekdays_only",
  "x": 0,
  "y": 0,
  "title": "课程表",
  "timezone_offset": 8.0,
  "frame_visible": 1,
  "frame_dashed": 0,
  "frame_corner_radius": 4,
  "frame_thickness": 2,
  "frame_color": 16777215,
  "frame_margin": 8,
  "time_slots": [
    {
      "start_time": "08:00",
      "end_time": "08:45",
      "label": 1
    },
    {
      "start_time": "09:00",
      "end_time": "09:45",
      "label": 2
    }
  ],
  "courses": [
    {
      "weekday_index": 1,
      "weekend_slot": null,
      "start_time": "08:00",
      "end_time": "08:45",
      "course_name": "数学"
    },
    {
      "weekday_index": 2,
      "weekend_slot": null,
      "start_time": "09:00",
      "end_time": "09:45",
      "course_name": "语文"
    }
  ]
}
```

#### 4.1.2 包含周末的7天课程表（type: "class_schedule"）

当`componentKey`为`"curriculum_7day"`时，生成包含周末的7天课程表：

```json
{
  "type": "class_schedule",
  "x": 0,
  "y": 0,
  "title": "课程表",
  "timezone_offset": 8.0,
  "frame_visible": 1,
  "frame_dashed": 0,
  "frame_corner_radius": 4,
  "frame_thickness": 2,
  "frame_color": 16777215,
  "frame_margin": 8,
  "time_slots": [
    {
      "start_time": "08:00",
      "end_time": "08:45",
      "label": 1
    }
  ],
  "courses": [
    {
      "weekday_index": 0,
      "weekend_slot": 0,
      "start_time": "08:00",
      "end_time": "08:45",
      "course_name": "数学"
    },
    {
      "weekday_index": 6,
      "weekend_slot": 0,
      "start_time": "08:00",
      "end_time": "08:45",
      "course_name": "英语"
    },
    {
      "weekday_index": 1,
      "weekend_slot": null,
      "start_time": "08:00",
      "end_time": "08:45",
      "course_name": "语文"
    }
  ]
}
```

**字段说明：**
- `type`: 课程表类型
  - `"class_schedule_weekdays_only"`: 仅工作日（周一至周五）
  - `"class_schedule"`: 包含周末的7天课程表
- `x`, `y`: 卡片位置坐标
- `title`: 课程表标题
- `timezone_offset`: 时区偏移量（小时），用于前端时间显示
- `frame_visible`: 边框是否可见（0/1）
- `frame_dashed`: 边框是否为虚线（0/1）
- `frame_corner_radius`: 边框圆角半径
- `frame_thickness`: 边框厚度
- `frame_color`: 边框颜色（RGB整数值）
- `frame_margin`: 边框边距
- `time_slots`: 时间段列表，每个元素包含：
  - `start_time`: 开始时间（HH:mm格式）
  - `end_time`: 结束时间（HH:mm格式）
  - `label`: 时间段标签（序号）
- `courses`: 课程列表，每个元素包含：
  - `weekday_index`: 星期索引
    - 仅工作日模式：1-5（周一至周五）
    - 7天模式：0（周日）、1-5（周一至周五）、6（周六）
  - `weekend_slot`: 周末时段索引
    - 仅工作日模式：固定为`null`
    - 7天模式：
      - 工作日（1-5）：`null`
      - 周日（0）：使用时间段数组索引8-15（periodIndex + 8）
      - 周六（6）：使用时间段数组索引12-15（periodIndex + 12）
  - `start_time`: 课程开始时间（HH:mm格式）
  - `end_time`: 课程结束时间（HH:mm格式）
  - `course_name`: 课程名称

**时间段索引规则：**
- 仅工作日模式：使用时间段数组索引0-7
- 7天模式：
  - 工作日（周一至周五）：使用时间段数组索引0-7
  - 周日：使用时间段数组索引8-15（periodIndex + 8）
  - 周六：使用时间段数组索引12-15（periodIndex + 12）

---

**文档版本：** 1.0  
**最后更新：** 2024年

