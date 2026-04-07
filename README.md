# VATSIM Flight Route Data CSV

本仓库用于存放基于 **VATSIM** 飞行员公开数据整理得到的航路 CSV 文件。

## 文件说明

仓库中包含两个 CSV 文件：

- `routes_export_1.csv`：国内航线数据
- `routes_export_2.csv`：国际航线数据

## 数据字段

CSV 文件字段结构如下：

```csv
DEP,ARR,ROUTE,WEIGHT,AIRCRAFT,CALLSIGN,PILOT,CID,ALT,TIME
```

### 字段含义

| 字段名 | 含义 |
|--------|------|
| `DEP` | 起飞机场 ICAO |
| `ARR` | 到达机场 ICAO |
| `ROUTE` | 飞行航路 |
| `WEIGHT` | 机型尾流等级 / 重量等级 |
| `AIRCRAFT` | 飞机型号 |
| `CALLSIGN` | 呼号 |
| `PILOT` | 飞行员名称 |
| `CID` | VATSIM 用户唯一 ID |
| `ALT` | 当前高度或计划高度（取决于数据来源） |
| `TIME` | 数据记录时间 |

## 数据分类

### `routes_export_1.csv`
该文件包含 **国内航线数据**，通常指起点和终点均位于同一国家或地区范围内的航班记录。

### `routes_export_2.csv`
该文件包含 **国际航线数据**，通常指涉及跨国飞行的航班记录。

## 数据来源

本项目数据来源于 **VATSIM 公共在线飞行员数据**，仅用于学习、研究、统计分析和个人项目开发。

本仓库与 **VATSIM 官方无直接关联**。

## 使用场景

这些数据可用于：

- 航路分布分析
- 在线飞行活动统计
- 国内 / 国际航线对比研究
- 飞机型号与航班呼号分析
- 数据可视化与个人项目开发

## 使用方式

你可以使用以下工具打开或分析 CSV 文件：

- Excel
- LibreOffice Calc
- Python pandas
- R
- 数据库导入工具

### Python 示例

```python
import pandas as pd

domestic = pd.read_csv("routes_export_1.csv")
international = pd.read_csv("routes_export_2.csv")

print(domestic.head())
print(international.head())
```

## 注意事项

1. 数据为采集时刻的快照，不代表实时状态  
2. 部分字段可能存在缺失、缩写或格式不统一的情况  
3. `ROUTE` 字段可能包含较长文本，处理时建议注意编码与特殊字符问题  
4. 若公开发布，请注意个人信息展示与合规使用问题  

## License

本项目采用 **Non-Commercial** 使用限制。

你可以在**非商业用途**前提下使用、研究、分析和二次整理本仓库中的数据；  
未经明确许可，不得将本仓库数据用于商业用途。


## Disclaimer

本项目仅对公开可获取的数据进行整理与归档，  
不代表 VATSIM 官方立场，也不提供任何准确性、完整性或实时性保证。

如相关内容涉及权利问题，请联系仓库维护者处理。
