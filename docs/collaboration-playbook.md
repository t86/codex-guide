# 协作手册（多设备 + AI）

## 核心规则
- 线程用于协作沟通。
- Git 仓库是事实来源。

## 一次性初始化
1. 创建远程仓库（`GitHub`/`GitLab`）。
2. 在每台设备用同一账号克隆仓库。
3. 每台设备配置 Git 身份：
   ```bash
   git config user.name "Your Name"
   git config user.email "you@example.com"
   ```

## 开工清单（任意设备）
1. `git checkout main`
2. `git pull --rebase`
3. 阅读：
   - `docs/current-task.md`
   - `docs/decisions.md`
4. 创建或切换任务分支（建议前缀 `codex/`）：
   ```bash
   git checkout -b codex/<short-task-name>
   ```

## 收工清单
1. 更新 `docs/current-task.md`（状态、工作日志、下一步）。
2. 若有重要取舍，追加到 `docs/decisions.md`。
3. 运行测试，并把命令与结果写进 `docs/current-task.md`。
4. 小步提交、语义清晰：
   ```bash
   git add .
   git commit -m "feat: <what changed>"
   ```
5. 推送：
   ```bash
   git push -u origin codex/<short-task-name>
   ```

## 线程交接规则
- 切换设备或新开线程时，先让 AI 读取：
  - `docs/current-task.md`
  - `docs/decisions.md`
- 然后从 `交接` 小节继续执行。

## 提交信息约定
- `feat:` 新功能
- `fix:` 缺陷修复
- `refactor:` 重构（不改行为）
- `docs:` 文档更新
- `test:` 测试相关
- `chore:` 工具链/维护

## 最小分支策略
- `main`：始终保持稳定可发布
- `codex/*`：短生命周期任务分支
- 尽量通过 PR 合并，保留审查与追踪记录
