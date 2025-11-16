# GitForWriter 使用指南

欢迎使用 **GitForWriter**！这是一个将软件开发流程引入写作的 VSCode 插件。

本指南将手把手教你从零开始使用 GitForWriter，即使你完全不懂编程也没关系！

---

## 完整一图流
```mermaid
graph TD
    Start([开始使用 GitForWriter]) --> Step1[第一步: 安装必要软件]
    
    Step1 --> Install1[安装 VSCode]
    Step1 --> Install2[安装 Git]
    Step1 --> Install3[安装 GitForWriter 插件]
    
    Install1 --> Step2
    Install2 --> Step2
    Install3 --> Step2
    
    Step2[第二步: 注册 GitHub 账号] --> Register1[在 GitHub 注册账号]
    Register1 --> Config1[配置本地 Git<br/>git config --global user.name<br/>git config --global user.email]
    
    Config1 --> Step3[第三步: 配置 AI]
    
    Step3 --> AI1[注册 DeepSeek 账号]
    AI1 --> AI2[充值 5-10 元]
    AI2 --> AI3[创建 API Key]
    AI3 --> AI4[在 VSCode 中配置<br/>Provider: OpenAI Compatible<br/>Base URL: https://api.deepseek.com/v1<br/>Model: deepseek-chat]
    
    AI4 --> Step4[第四步: 创建写作项目]
    
    Step4 --> Repo1[在 GitHub 创建仓库]
    Repo1 --> Repo2[复制仓库 HTTPS 链接]
    Repo2 --> Repo3[在 VSCode 中克隆仓库<br/>Git: Clone]
    Repo3 --> Repo4[初始化 GitForWriter<br/>Start Writing Project]
    
    Repo4 --> Step5[第五步: 开始写作]
    
    Step5 --> Write1[创建 .md 文件]
    Write1 --> Write2[编写内容]
    Write2 --> Write3[保存文件 Ctrl+S]
    
    Write3 --> Commit{是否提交?}
    
    Commit -->|是| Commit1[打开 Source Control]
    Commit1 --> Commit2[在 Message 中输入修改说明]
    Commit2 --> Commit3[点击 Commit 提交到本地]
    Commit3 --> Push{是否推送到 GitHub?}
    
    Push -->|是| Push1[点击 Push 按钮]
    Push1 --> Push2[上传到 GitHub 仓库]
    
    Push -->|否| Continue1[继续写作]
    Push2 --> Continue1
    
    Commit -->|否| Review{需要 AI 审校?}
    
    Review -->|是| Review1[确保有未提交的修改]
    Review1 --> Review2[执行 GitForWriter: AI Review]
    Review2 --> Review3[查看 Terminal 日志]
    Review3 --> Review4[等待 AI 生成建议]
    Review4 --> Review5[查看审查页面]
    Review5 --> Review6[根据建议修改文字]
    Review6 --> Write3
    
    Review -->|否| Continue1
    Continue1 --> Write2
    
    Continue1 --> End{完成写作?}
    End -->|否| Write2
    End -->|是| Final([写作完成!])
    
    style Start fill:#e1f5e1
    style Final fill:#e1f5e1
    style Step1 fill:#fff4e1
    style Step2 fill:#fff4e1
    style Step3 fill:#fff4e1
    style Step4 fill:#fff4e1
    style Step5 fill:#fff4e1
    style Review2 fill:#e1f0ff
    style Push1 fill:#ffe1f0
    style Commit3 fill:#ffe1f0
```


---

## 简略一图流

```mermaid
graph TB
    A([开始写作]) --> B[创建/打开 .md 文件]
    B --> C[编写内容]
    C --> D[保存 Ctrl+S]
    
    D --> E{需要 AI 审校?}
    
    E -->|是| F[GitForWriter: AI Review]
    F --> G[查看 AI 建议]
    G --> H[修改文字]
    H --> C
    
    E -->|否| I{内容完成?}
    
    I -->|否| C
    I -->|是| J[打开 Source Control]
    
    J --> K[输入 Commit Message]
    K --> L[点击 Commit]
    L --> M[点击 Push]
    M --> N([完成!])
    
    style A fill:#e1f5e1
    style N fill:#e1f5e1
    style F fill:#e1f0ff
    style L fill:#ffe1f0
    style M fill:#ffe1f0
```

---

## 第一步：安装必要软件

### 1.1 安装 VSCode

1. 访问 [VSCode 官网](https://code.visualstudio.com/)
2. 点击大大的 "Download" 按钮
3. 下载完成后，双击安装包
4. 一路点击"下一步"，使用默认设置即可
5. 安装完成后，打开 VSCode

### 1.2 安装 Git

1. 访问 [Git 官网](https://git-scm.com/)
2. 点击 "Download for Windows"（Mac 用户点击 "Download for Mac"）
3. 下载完成后，双击安装包
4. **重要**：安装过程中全部使用默认设置，一路点击"下一步"
5. 安装完成

### 1.3 安装 GitForWriter 插件

1. 打开 VSCode
2. 点击左侧边栏的"扩展"图标（四个小方块）
3. 在搜索框输入：`GitForWriter`
4. 找到 GitForWriter 插件，点击"安装"
5. 安装完成后会自动弹出欢迎页面

---

## 🔑 第二步：注册 GitHub 账号

### 2.1 注册 GitHub

1. 访问 [GitHub](https://github.com/)
2. 点击右上角 "Sign up"（注册）
3. 输入你的邮箱地址
4. 设置密码（建议使用密码管理器）
5. 设置用户名（这个用户名会公开显示）
6. 完成邮箱验证
7. 选择免费计划（Free）

### 2.2 配置本地 Git

1. 打开 VSCode
2. 按 `Ctrl + ~`（Mac 用户按 `Cmd + ~`）打开终端
3. 输入以下命令（替换成你自己的信息）：

```bash
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub邮箱"
```

例如：
```bash
git config --global user.name "zhangsan"
git config --global user.email "zhangsan@example.com"
```

---

## 🤖 第三步：配置 AI（推荐使用 DeepSeek）

### 3.1 注册 DeepSeek

1. 访问 [DeepSeek 平台](https://platform.deepseek.com/sign_in)
2. 点击"注册"或使用微信/GitHub 登录
3. 完成注册后登录

### 3.2 充值和获取 API Key

1. 登录后，点击"充值"
2. 充值 5-10 元即可（DeepSeek 很便宜，10 元能用很久）
3. 充值完成后，点击左侧菜单的 "API Keys"
4. 点击"创建新的 API Key"
5. 给 API Key 起个名字，比如 "GitForWriter"
6. 点击"创建"
7. **重要**：复制生成的 API Key（只会显示一次！），保存到记事本

### 3.3 在 GitForWriter 中配置

1. 在 VSCode 中，按 `Ctrl + Shift + P`（Mac 用户按 `Cmd + Shift + P`）
2. 输入 `GitForWriter: Configure AI Provider`，回车
3. 选择 `OpenAI Compatible`
4. 按照提示输入：
   - **API Key**: 粘贴刚才复制的 DeepSeek API Key
   - **Base URL**: `https://api.deepseek.com/v1`
   - **Model**: `deepseek-chat`
5. 配置完成！

---

## 📝 第四步：创建你的第一个写作项目

### 4.1 创建 GitHub 仓库

1. 访问 [GitHub](https://github.com/)，登录
2. 点击右上角的 "+" → "New repository"
3. 填写信息：
   - **Repository name**: 给你的项目起个名字，比如 `my-novel`
   - **Description**: 简单描述，比如"我的小说"
   - **Public/Private**: 选择 Private（私有，只有你能看到）
   - **勾选** "Add a README file"
4. 点击 "Create repository"
5. 创建完成后，点击绿色的 "Code" 按钮
6. 复制 HTTPS 链接（类似 `https://github.com/你的用户名/my-novel.git`）

### 4.2 克隆仓库到本地

1. 在 VSCode 中，按 `Ctrl + Shift + P`
2. 输入 `Git: Clone`，回车
3. 粘贴刚才复制的仓库链接
4. 选择一个文件夹保存（注：路径中最好不要有中文）
5. 克隆完成后，点击"打开"

### 4.3 初始化 GitForWriter

1. 按 `Ctrl + Shift + P`
2. 输入 `GitForWriter: Start Writing Project`，回车
3. 按照提示完成初始化
4. 完成！现在你可以开始写作了

---

## ✍️ 第五步：开始写作

### 5.1 创建文档

1. 在左侧文件浏览器中，右键点击空白处
2. 选择"新建文件"
3. 输入文件名，比如 `第一章.md`（必须以 `.md` 结尾）
4. 开始写作！

### 5.2 保存和提交

写完一段内容后：

1. 按 `Ctrl + S` 保存文件
2. 点击VSCode左侧有一个Source Control图标，这时你会看到本仓库的git树，上方的Changes中会显示你此次的更改
    - 在Message中输入你这次修改的内容的梗概（你可以点击输入框旁边的按钮，它会自动根据此次的修改生成注释。如果你尚未绑定github，这时应该会提示你绑定github来使用github提供的AI: Copilot，如果你是学生，你可以去[Github Education](https://github.com/education/students)申请免费的学生账号，然后你可以获得免费的Copilot Pro的使用权）
    - 点击Commit，这是“提交/暂存”，此时你的项目中的所有内容都会暂存到本地；
    - 此时原本Commit位置的按钮会变成`Push`，如果你点击它，它就会把你的项目中的这些文件上传到你之前在github中创建的仓库中。
3. Push完成！

### 5.3 使用 AI 审校

1. 本插件的机制是对比两个提交之间的diff（差异）后，对差异给出建议，因此，如果你此时的仓库状态是：

    - 有新的修改，并且尚未commit（提交）

2. 按 `Ctrl + Shift + P`
3. 输入 `GitForWriter: AI Review`，回车
4. 等待几秒（你可以按下`Ctrl` + `~`后，点击Terminal(终端)标签，这时你应该能够看到本插件给出的日志）
5. 等待一段时间后，AI 会给出修改建议，弹出一个审查页面
6. 查看建议，手动修改你的文字

---

## 🎉 完成！

现在你已经学会了 GitForWriter 的基本使用！

### 常用快捷键

- `Ctrl` + `S`: 保存文件
- `Ctrl` + `Shift` + `P`: 打开命令面板
- `Ctrl` + `~`: 打开/关闭终端

### 需要帮助？

- 查看 [完整文档](https://github.com/ydzat/GitForWriter/blob/main/README.md)
- 在 [GitHub Issues](https://github.com/ydzat/GitForWriter/issues) 提问

