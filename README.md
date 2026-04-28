# ProductMonitor

车间生产管理系统（MES）桌面端界面项目，基于 WPF 构建，用于设备状态监控与生产数据展示。

## 功能概览

- 生产监控界面与基础数据展示
- 图表可视化（基于 LiveCharts）
- 串口/设备通信支持（`System.IO.Ports`）
- Modbus 通信能力（`NModbus4`）

## 技术栈

- .NET 6 (`net6.0-windows`)
- WPF
- LiveCharts.Wpf
- NModbus4

## 项目结构

- `ProductMonitor.sln`：解决方案文件
- `ProductMonitor/`：主程序项目目录
  - `Views/`：页面视图
  - `ViewModels/`：视图模型
  - `Models/`：数据模型
  - `UserControls/`：自定义控件
  - `Resource/`：图片与字体资源

## 运行方式

1. 安装 Visual Studio 2022（建议）并勾选 `.NET 桌面开发` 工作负载。
2. 打开 `ProductMonitor.sln`。
3. 还原 NuGet 包并编译运行（`Debug` 或 `Release`）。

## 说明

本仓库当前主要用于项目代码管理与版本迭代，后续可补充：

- 页面截图与功能演示
- 部署说明
- 配置说明（设备连接参数、通信参数等）
