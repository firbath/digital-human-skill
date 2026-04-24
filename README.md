# Digital-Human-Skill

数字人视频生成 skill，使用 duix-cli 工具，让视频中的人物开口说指定音频内容。

## 功能特性

- 🎬 **数字人生成**: 让视频中的人物开口说指定音频内容
- 🔄 **异步任务**: 创建任务后轮询状态，完成后下载
- 📋 **任务管理**: 查看所有任务状态，删除任务记录
- 📝 **调试日志**: 完整记录请求/响应报文

## 前置条件

1. 配置 npm 国内镜像:
```bash
npm config set registry https://registry.npmmirror.com
```

2. 安装 bun 运行时:
```bash
npm install -g bun
```

3. 安装 duix-cli:
```bash
npm i duix-cli -g
```

4. 配置 API Key:
```bash
./scripts/duix_run.sh --config <your_api_key>
```

## 使用示例

```
用户: "帮我生成一个数字人视频"
Agent: [使用 digital-human skill 创建任务并等待完成]
```

### 使用脚本 (推荐)

```bash
# 配置 API Key
./scripts/duix_run.sh --config sk-xxxxxxxxxx

# 运行任务
./scripts/duix_run.sh person.mp4 voice.wav ./output
```

### 直接使用 duix-cli

```bash
# 创建任务
duix-cli compose create --video person.mp4 --audio voice.wav

# 查询状态
duix-cli compose status <task_id>

# 下载结果
duix-cli compose download <task_id>

# 查看所有任务
duix-cli compose status ls

# 删除任务
duix-cli compose delete <task_id>
```

## 工作流程

```
1. create  → 上传文件到云端 → 返回 taskId (PENDING)
2. status  → 轮询状态 → SUCCEEDED 时获取 outputUrl
3. download → 下载视频到本地
```

## 目录结构

```
digital-human/
├── SKILL.md              # Skill 主文件
└── scripts/
    └── duix_run.sh       # 自动化脚本
```

## 配置文件

API Key 保存在 `~/.duixrc`，格式：
```
DUIX_API_KEY="sk-xxxxxxxxxx"
```

优先级: 环境变量 > ~/.duixrc

## 输出

- 文件格式: MP4
- 文件名: `{remote_id}-{task_id}.mp4`
- 日志: `duix_run_<timestamp>.log`

## 发布到 ClawHub

```bash
python3 ~/.npm-global/lib/node_modules/openclaw/skills/skill-creator/scripts/package_skill.py digital-human
clawhub publish digital-human.skill
```
