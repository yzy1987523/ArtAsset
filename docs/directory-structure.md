# 艺术资源管理系统 - 目录结构规划

## 项目概述

本项目包含三个主要部分：
1. **WPF资源管理器**（独立桌面应用）
2. **共享业务逻辑层**（.NET Standard类库）
3. **Unity编辑器扩展**（Unity插件）

---

## 根目录结构

```
ArtAsset/
├── docs/                          # 文档目录
│   ├── requirements.md             # 需求文档
│   ├── design.md                  # 设计文档
│   ├── tasks-wpf.md             # WPF任务清单
│   ├── tasks-unity.md           # Unity任务清单
│   └── directory-structure.md   # 本文档（目录结构）
│
├── src/                           # 源代码目录
│   ├── ArtAsset.Shared/          # 共享业务逻辑层
│   ├── ArtAsset.Wpf/            # WPF资源管理器
│   └── ArtAsset.Unity/          # Unity编辑器扩展
│
├── tests/                         # 测试目录
│   ├── ArtAsset.Shared.Tests/   # 共享层单元测试
│   ├── ArtAsset.Wpf.Tests/    # WPF集成测试
│   └── ArtAsset.Unity.Tests/  # Unity集成测试
│
├── tools/                         # 工具脚本
│   ├── scripts/                 # 构建和部署脚本
│   └── templates/               # 项目模板
│
└── .gitignore                    # Git忽略文件
```

---

## 1. ArtAsset.Shared（共享业务逻辑层）

### 目录结构

```
ArtAsset.Shared/
├── ArtAsset.Shared.csproj         # 项目文件
├── Core/                         # 核心领域模型
│   ├── Entities/                # 实体类
│   │   ├── Asset.cs
│   │   ├── Tag.cs
│   │   ├── Project.cs
│   │   ├── AssetGroup.cs
│   │   ├── GroupAsset.cs
│   │   ├── StyleMigration.cs
│   │   ├── UnityRoute.cs
│   │   └── RouteHistory.cs
│   │
│   └── Enums/                  # 枚举类
│       ├── AssetType.cs
│       └── GroupType.cs
│
├── Infrastructure/              # 基础设施层
│   ├── Database/              # 数据库相关
│   │   ├── DatabaseContext.cs  # Dapper上下文
│   │   ├── IConnectionFactory.cs
│   │   └── ConnectionFactory.cs
│   │
│   ├── FileStorage/           # 文件存储
│   │   ├── IFileStorage.cs
│   │   ├── LocalFileStorage.cs
│   │   └── FileStorageConfig.cs
│   │
│   └── Logging/               # 日志
│       ├── ILogger.cs
│       └── SerilogLogger.cs
│
├── Repositories/              # 数据访问层
│   ├── IAssetRepository.cs
│   ├── AssetRepository.cs
│   ├── ITagRepository.cs
│   ├── TagRepository.cs
│   ├── IProjectRepository.cs
│   ├── ProjectRepository.cs
│   ├── IAssetGroupRepository.cs
│   ├── AssetGroupRepository.cs
│   ├── IGroupAssetRepository.cs
│   ├── GroupAssetRepository.cs
│   ├── IStyleMigrationRepository.cs
│   ├── StyleMigrationRepository.cs
│   ├── IUnityRouteRepository.cs
│   ├── UnityRouteRepository.cs
│   ├── IRouteHistoryRepository.cs
│   └── RouteHistoryRepository.cs
│
├── Services/                  # 业务逻辑层
│   ├── IAssetService.cs
│   ├── AssetService.cs
│   ├── ITagService.cs
│   ├── TagService.cs
│   ├── IProjectService.cs
│   ├── ProjectService.cs
│   ├── IAssetGroupService.cs
│   ├── AssetGroupService.cs
│   ├── IStyleService.cs
│   ├── StyleService.cs
│   ├── IRouteService.cs
│   ├── RouteService.cs
│   ├── IAssetTypeRecognizer.cs
│   └── AssetTypeRecognizer.cs
│
├── Algorithms/               # 核心算法
│   ├── IAssetNameMatcher.cs
│   ├── AssetNameMatcher.cs
│   ├── IAssetGroupMatcher.cs
│   ├── AssetGroupMatcher.cs
│   ├── IFileHashCalculator.cs
│   ├── FileHashCalculator.cs
│   └── IAssetDeduplicationService.cs
│   └── AssetDeduplicationService.cs
│
└── Models/                    # DTO和请求模型
    ├── AssetDto.cs
    ├── TagDto.cs
    ├── ProjectDto.cs
    ├── AssetGroupDto.cs
    ├── StyleMigrationDto.cs
    ├── RouteDto.cs
    └── Requests/
        ├── CreateAssetRequest.cs
        ├── QueryAssetsRequest.cs
        ├── BatchImportRequest.cs
        ├── CreateProjectRequest.cs
        ├── CreateAssetGroupRequest.cs
        ├── AddAssetToGroupRequest.cs
        ├── ImportSequenceFramesRequest.cs
        ├── CreateStyleMigrationRequest.cs
        ├── CreateRouteRequest.cs
        ├── UpdateRouteRequest.cs
        └── AssetTypeRecognitionResult.cs
```

---

## 2. ArtAsset.Wpf（WPF资源管理器）

### 目录结构

```
ArtAsset.Wpf/
├── ArtAsset.Wpf.csproj         # 项目文件
├── App.xaml                    # 应用程序入口
├── App.xaml.cs                 # 应用程序代码
├── Views/                     # 视图层
│   ├── MainWindow.xaml         # 主窗口
│   ├── MainWindow.xaml.cs
│   │
│   ├── AssetBrowserWindow.xaml  # 资源浏览窗口
│   ├── AssetBrowserWindow.xaml.cs
│   │
│   ├── ProjectManagerWindow.xaml # Project管理窗口
│   ├── ProjectManagerWindow.xaml.cs
│   │
│   ├── AssetGroupManagerWindow.xaml  # 资源组管理窗口
│   ├── AssetGroupManagerWindow.xaml.cs
│   │
│   ├── StyleUploadWindow.xaml   # 风格化资源上传窗口
│   ├── StyleUploadWindow.xaml.cs
│   │
│   └── BatchImportWindow.xaml   # 批量导入窗口
│       └── BatchImportWindow.xaml.cs
│
├── ViewModels/                # 视图模型层
│   ├── MainViewModel.cs
│   ├── AssetBrowserViewModel.cs
│   ├── ProjectManagerViewModel.cs
│   ├── AssetGroupManagerViewModel.cs
│   ├── StyleUploadViewModel.cs
│   └── BatchImportViewModel.cs
│
├── Controls/                  # 自定义控件
│   ├── AssetPreviewControl.xaml
│   ├── AssetPreviewControl.xaml.cs
│   ├── TagSelectorControl.xaml
│   ├── TagSelectorControl.xaml.cs
│   ├── AssetTypeIndicatorControl.xaml
│   └── AssetTypeIndicatorControl.xaml.cs
│
├── Services/                  # WPF特定服务
│   ├── IDialogService.cs
│   ├── DialogService.cs
│   ├── INavigationService.cs
│   └── NavigationService.cs
│
├── Converters/                # 数据转换器
│   ├── AssetToAssetDtoConverter.cs
│   └── AssetGroupToAssetGroupDtoConverter.cs
│
├── Resources/                 # 资源文件
│   ├── Styles/
│   │   ├── App.xaml
│   │   ├── MainStyles.xaml
│   │   └── AssetBrowserStyles.xaml
│   ├── Icons/
│   └── Images/
│
├── Config/                    # 配置文件
│   ├── appsettings.json          # 应用程序配置
│   └── database.json           # 数据库配置
│
└── Properties/                # 项目属性
    └── launchSettings.json       # 启动设置
```

---

## 3. ArtAsset.Unity（Unity编辑器扩展）

### 目录结构

```
ArtAsset.Unity/
├── ArtAsset.Unity.csproj         # 项目文件
├── Editor/                     # Unity编辑器脚本
│   ├── Windows/                # 编辑器窗口
│   │   ├── AssetImportWindow.cs
│   │   ├── AssetImportWindow.cs
│   │   ├── AssetReplaceWindow.cs
│   │   ├── AssetReplaceWindow.cs
│   │   └── RouteSyncWindow.cs
│   │   └── RouteSyncWindow.cs
│   │
│   └── Scripts/                 # 编辑器脚本
│       ├── AssetImporter.cs
│       ├── AssetReplacer.cs
│       └── RouteSynchronizer.cs
│
├── Services/                  # Unity特定服务
│   ├── IUnityAssetService.cs
│   ├── UnityAssetService.cs
│   ├── IUnityRouteService.cs
│   ├── UnityRouteService.cs
│   ├── IUnityGuidProvider.cs
│   └── UnityGuidProvider.cs
│
├── Models/                    # Unity特定模型
│   ├── ProjectListDto.cs
│   ├── ImportToUnityRequest.cs
│   ├── ImportToUnityResult.cs
│   └── UnityAssetInfo.cs
│
└── Resources/                 # Unity资源
    ├── Editor/
    │   ├── Icons/
    │   └── Styles/
    └── Runtime/
```

---

## 4. ArtAsset.Shared.Tests（共享层单元测试）

### 目录结构

```
ArtAsset.Shared.Tests/
├── ArtAsset.Shared.Tests.csproj
├── Repositories/              # Repository测试
│   ├── AssetRepositoryTests.cs
│   ├── TagRepositoryTests.cs
│   ├── ProjectRepositoryTests.cs
│   ├── AssetGroupRepositoryTests.cs
│   ├── GroupAssetRepositoryTests.cs
│   ├── StyleMigrationRepositoryTests.cs
│   ├── UnityRouteRepositoryTests.cs
│   └── RouteHistoryRepositoryTests.cs
│
├── Services/                  # Service测试
│   ├── AssetServiceTests.cs
│   ├── TagServiceTests.cs
│   ├── ProjectServiceTests.cs
│   ├── AssetGroupServiceTests.cs
│   ├── StyleServiceTests.cs
│   ├── RouteServiceTests.cs
│   └── AssetTypeRecognizerTests.cs
│
├── Algorithms/               # 算法测试
│   ├── AssetNameMatcherTests.cs
│   ├── AssetGroupMatcherTests.cs
│   ├── FileHashCalculatorTests.cs
│   └── AssetDeduplicationServiceTests.cs
│
└── Utils/                    # 测试工具
    └── TestDataGenerator.cs
```

---

## 5. 配置文件说明

### appsettings.json（WPF应用配置）

```json
{
  "Database": {
    "Type": "SQLite",
    "ConnectionString": "Data Source=ArtAssets.db",
    "CommandTimeout": 30
  },
  "FileStorage": {
    "BasePath": "./Assets",
    "AssetsFolder": "Assets",
    "StyledFolder": "Styled",
    "MaxFileSize": 104857600,
    "AllowedExtensions": [".png", ".jpg", ".jpeg", ".psd", ".tga", ".bmp", ".mp3", ".wav", ".ogg", ".aac"]
  },
  "Logging": {
    "LogLevel": "Information",
    "LogFilePath": "./Logs/app.log",
    "MaxFileSizeMB": 10
  },
  "UI": {
    "PageSize": 20,
    "EnableAnimations": true,
    "Theme": "Light"
  }
}
```

### database.json（数据库配置）

```json
{
  "Development": {
    "Type": "SQLite",
    "ConnectionString": "Data Source=ArtAssets.db"
  },
  "Production": {
    "Type": "PostgreSQL",
    "ConnectionString": "Host=localhost;Port=5432;Database=artasset;Username=postgres;Password=postgres"
  }
}
```

---

## 6. NuGet包依赖

### ArtAsset.Shared（.NET Standard 2.1）

```xml
<PackageReference Include="System.Data.SQLite" Version="3.13.0" />
<PackageReference Include="Dapper" Version="2.0.123" />
<PackageReference Include="Dapper.Contrib" Version="2.0.78" />
<PackageReference Include="Newtonsoft.Json" Version="13.0.1" />
<PackageReference Include="System.Security.Cryptography.Algorithms" Version="4.3.1" />
```

### ArtAsset.Wpf（.NET 6.0）

```xml
<PackageReference Include="Microsoft.Extensions.DependencyInjection" Version="6.0.0" />
<PackageReference Include="Microsoft.Extensions.Configuration" Version="6.0.0" />
<PackageReference Include="Microsoft.Extensions.Hosting" Version="6.0.0" />
<PackageReference Include="Serilog.Extensions.Hosting" Version="3.1.1" />
<PackageReference Include="Serilog.Sinks.Console" Version="3.1.1" />
<PackageReference Include="Serilog.Sinks.File" Version="3.1.1" />
```

### ArtAsset.Unity（.NET Standard 2.1）

```xml
<PackageReference Include="UnityEditor" Version="0.0.0.0" />
```

---

## 7. Git忽略文件

```
# Build results
[Dd]/
[Dd]*/bin/
[Dd]*/obj/
[Dd]*/.vs/
[Dd]*/.vscode/

# User specific files
*.user
*.suo
*.userosscache
*.sln.docstates

# Build results
[Bb]*/bin/
[Bb]*/obj/
[Bb]*/.vs/
[Bb]*/.vscode/

# NuGet
packages/
*.nupkg
project.lock.json
project.fragment.lock.json
artifacts/

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# OS
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
ehthumbs.db
Thumbs.db

# Project specific
ArtAssets.db
*.db
*.log
Logs/
Assets/
Styled/

# Test results
TestResults/
*.coverage
*.coveragexml
```

---

## 8. 命名规范

### 文件命名

- **C#文件**：PascalCase（如`AssetService.cs`）
- **接口**：以`I`开头（如`IAssetService.cs`）
- **XAML文件**：PascalCase（如`MainWindow.xaml`）
- **代码文件**：PascalCase（如`MainWindow.xaml.cs`）

### 命名空间

- **ArtAsset.Shared.Core**：核心领域模型
- **ArtAsset.Shared.Infrastructure**：基础设施层
- **ArtAsset.Shared.Repositories**：数据访问层
- **ArtAsset.Shared.Services**：业务逻辑层
- **ArtAsset.Shared.Models**：DTO和请求模型
- **ArtAsset.Shared.Algorithms**：核心算法
- **ArtAsset.Wpf.Views**：WPF视图层
- **ArtAsset.Wpf.ViewModels**：WPF视图模型层
- **ArtAsset.Wpf.Controls**：自定义控件
- **ArtAsset.Wpf.Services**：WPF特定服务
- **ArtAsset.Unity.Editor**：Unity编辑器窗口
- **ArtAsset.Unity.Editor.Scripts**：Unity编辑器脚本
- **ArtAsset.Unity.Services**：Unity特定服务
- **ArtAsset.Shared.Tests.Repositories**：Repository测试
- **ArtAsset.Shared.Tests.Services**：Service测试
- **ArtAsset.Shared.Tests.Algorithms**：算法测试

---

## 9. 开发工作流

### 1. 环境准备

1. 安装.NET 6.0 SDK
2. 安装Visual Studio 2022
3. 安装Git
4. 克隆代码仓库

### 2. 开发顺序

1. **阶段一：数据库基础**
   - 创建数据库Schema
   - 实现Repository
   - 实现文件存储
   - 编写单元测试

2. **阶段二：共享业务逻辑层**
   - 实现Service层
   - 实现核心算法
   - 编写单元测试

3. **阶段三：WPF资源管理器**
   - 创建WPF项目结构
   - 实现Views和ViewModels
   - 集成共享业务逻辑层
   - 实现UI控件
   - 编写集成测试

4. **阶段四：Unity编辑器扩展**
   - 创建Unity项目
   - 实现编辑器窗口
   - 集成共享业务逻辑层
   - 编写集成测试

5. **阶段五：测试与优化**
   - 完善测试覆盖
   - 性能优化
   - 错误处理完善
   - 文档编写

### 3. 构建与部署

1. **WPF应用**
   - 使用MSI或ClickOnce打包
   - 创建安装程序
   - 测试安装流程

2. **Unity扩展**
   - 打包Unity包
   - 测试导入流程
   - 编写使用文档

---

## 10. 代码审查检查点

### 代码质量

- [ ] 遵循命名规范
- [ ] 适当的注释
- [ ] 单一职责原则
- [ ] 依赖注入使用
- [ ] 异步/等待正确使用
- [ ] 异常处理完善

### 性能

- [ ] 数据库查询优化
- [ ] 文件操作异步化
- [ ] 内存使用合理
- [ ] UI响应流畅

### 安全

- [ ] SQL注入防护
- [ ] 路径遍历防护
- [ ] 敏感信息不记录
- [ ] 配置文件加密（可选）

---

## 11. 持续集成策略

### 版本控制

- 使用Git进行版本控制
- 主分支：main
- 开发分支：feature/xxx
- 修复分支：bugfix/xxx
- 发布标签：v1.0.0, v1.1.0

### CI/CD（可选）

- GitHub Actions自动构建
- 自动运行单元测试
- 自动生成测试覆盖率报告
- 自动发布NuGet包（可选）

---

## 12. 文档维护

### 开发文档

- API文档（自动生成）
- 架构文档（本文档）
- 代码注释

### 用户文档

- 用户手册
- 安装指南
- 故障排除指南
- 更新日志

---

## 总结

本目录结构规划提供了：

✅ **清晰的分层架构**：三层架构（数据层、业务层、表现层）
✅ **模块化设计**：每个模块职责明确
✅ **可扩展性**：易于添加新功能
✅ **可测试性**：完整的测试结构
✅ **可维护性**：清晰的命名规范和代码组织
✅ **并行开发**：WPF和Unity可以独立开发

按照此目录结构开始开发，可以确保项目的可维护性和可扩展性。
