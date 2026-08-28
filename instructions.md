
# opencode AI - 嘉立创EDA 自动画图技能

## 简介

让opencode AI通过自然语言控制嘉立创EDA专业版自动画图。只需描述你的电路需求，AI就能自动创建工程、绘制原理图、设计PCB、进行DRC检查和覆铜。

## 功能特性

- ✅ **自然语言理解** - 用中文描述电路，AI自动解析
- ✅ **工程管理** - 自动创建/保存/打开工程
- ✅ **元器件库** - 搜索元件、创建自定义库
- ✅ **原理图绘制** - 自动放置元件、绘制连线
- ✅ **PCB设计** - 自动布局、设置板框
- ✅ **DRC检查** - 自动设计规则检查
- ✅ **覆铜** - 自动创建覆铜区域、重新覆铜

## 快速开始

### 系统要求

- Windows 10/11
- [Node.js](https://nodejs.org/) 16.0+
- [嘉立创EDA专业版](https://pro.lceda.cn/) 客户端 V2.0+
- [Python](https://www.python.org/) 3.8+ (可选，用于自然语言解析)

### 安装步骤



#### 手动安装


1.**双击install.bat和start.bat**


2. **安装桥接服务器**
   ```bash
   cd bridge-server
   npm install
   node server.js
   ```

3. **加载EDA扩展**
   - 打开嘉立创EDA专业版
   - 菜单：高级>扩展管理器>扩展广场。
   - 搜索api gateway，安装之后启用，配置，【允许外部交互】【显示在顶部菜单】打勾

4. **验证连接**
   - 浏览器访问 http://localhost:49630/health
   - 看到 `edaConnected: true` 表示连接成功

5. **安装easyeda-api Skill**
   -cmd运行：
   -npx clawhub@latest install easyeda-api --workdir "%USERPROFILE%\.config\opencode" --dir skills

6. **推荐再进行一次api gateway和webbridge之间的连接，并测试opencode能否跑通webbridge**

   
## 使用方法

1.**安装桥接服务器**
   ```bash
   cd bridge-server
   npm install
   node server.js

2.**打开opencode和嘉立创**
  等待连接之后配置你的models就好了

3.**opencode启动
    /skills,选择easyeda-api
    直接用自然语言向opencode描述你的需求：

**示例1：简单稳压电路**
```
帮我画一个5V转3.3V的稳压电路，用AMS1117-3.3芯片，
输入输出各加一个100uF电解电容和一个100nF陶瓷电容，
PCB尺寸30x20mm，双层板，顶层和底层都覆铜。
```

**示例2：单片机最小系统**
```
做一个STM32F103C8T6最小系统板，包含：
- 主芯片 STM32F103C8T6
- 8MHz 晶振电路
- 复位电路（10k上拉电阻+按键）
- 电源去耦电容（100nF）
- BOOT选择电路
- USB Type-C 接口
PCB尺寸50x40mm，2层板，覆铜GND，做DRC检查。
```

### 支持的操作指令

| 类别 | 示例指令 |
|------|----------|
| 工程 | "创建一个XX工程"、"保存工程" |
| 元件 | "添加一个10k电阻"、"放置STM32芯片" |
| 原理图 | "把R1接到U1的VCC"、"添加网络标签" |
| PCB | "创建PCB，40x30mm"、"原理图转PCB" |
| 布线 | "走一条线从A到B"、"添加过孔" |
| 覆铜 | "顶层铺地铜"、"重新覆铜" |
| 检查 | "运行DRC"、"检查设计规则" |

## 架构说明

```
┌──────────┐   HTTP API   ┌──────────────┐  WebSocket  ┌──────────────┐
│opencode  │◄────────────►│  桥接服务器   │◄───────────►│  嘉立创EDA   │
│ (技能)   │              │  (Node.js)   │             │  (扩展)      │
└──────────┘              └──────────────┘             └──────────────┘
                                │
                         ┌──────▼──────┐
                         │ 自然语言解析 │
                         │  (Python)   │
                         └─────────────┘
```

- **桥接服务器**：Node.js实现，提供HTTP API供AI调用，通过WebSocket与EDA通信
- **EDA扩展**：运行在嘉立创EDA内，接收指令并调用EDA API执行操作
- **自然语言解析**：Python模块，将用户描述转换为EDA操作指令

## 目录结构

```
opencode-lceda-skill/
├── SKILL.md                    # 技能定义
├── README.md                   # 本文件
├── install.bat                 # 一键安装
├── start.bat                   # 启动服务器
├── bridge-server/              # 桥接服务器
│   ├── package.json
│   ├── server.js               # 主服务器
│   └── install-service.js      # Windows服务安装
├── api gateway                 #嘉立创eda官方脚本，用于api 驱动
├── core-modules/               # 核心模块
│   ├── lceda_client.py         # Python客户端
│   └── nl_parser.py            # 自然语言解析
├── docs/                       # 文档
│   ├── installation.md
│   ├── api-reference.md
│   └── examples.md
└── installer/                  # 安装工具
    └── install.ps1
```

## API 接口

### 健康检查

```
GET http://localhost:49630/health
```

### 执行代码

```
POST http://localhost:49630/execute
Content-Type: application/json

{
  "code": "return await eda.dmt_Project.getCurrentProjectInfo();"
}
```

## 常见问题

**Q: 桥接服务器启动失败？**
A: 检查Node.js是否正确安装，端口49630是否被占用。

**Q: EDA连接不上？**
A: 确认扩展已加载，查看扩展控制台日志，检查WebSocket端口。

**Q: 元件放置失败？**
A: 检查LCSC编号是否正确，确认网络连接正常。

**Q: 如何更新扩展？**
A: 替换 `eda-extension` 目录下的文件，在EDA中重新加载扩展。

**Q:哪个models好用？**
A：必须支持多模态
   如果需要看图纸成图，你可以加上视觉这个条件，
   如果需要计算阻抗，你可以加上thinking/reasoning这个条件
   我推荐Qwen/Qwen3-VL-32B-Thinking（量大管饱）

**Q:为啥里面有kimi的字样和很多扩展？**
A：本款软件一开始是基于kimi skills开发，后来发现kimi不能发curl指令，实测在opencode里运行没问题的
   有很多扩展是嘉立创官方对于官方扩展是实验性的，有可能推倒重来。我特地加工了https通信、http通信来保证就算嘉立创的api gateway失效了，你也可以加载自定义扩展

## 技术支持

如遇问题，请检查：
1. 桥接服务器控制台输出
2. 嘉立创EDA开发者工具控制台 (F12连续按3次)
3. 健康检查接口返回信息
欢迎给我发送邮件联系：r1sk_jiang@163.com。我是QUT准大一电气工程与智能控制的学生（截至2026/8/28）


