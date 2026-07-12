# Skills 索引

## 阅读顺序

1. `xunzhi-repo-map`：先路由，先判断主域与入口。
2. `业务对象词典-zh.md`：先统一名词、真相源、对象层级。
3. 进入具体领域 Skill：
   - `xunzhi-auth-user`：登录态、`@CurrentUser`、权限、归属。
   - `xunzhi-interview-domain`：面试会话、题目、答题、追问、恢复、归档。
   - `xunzhi-agent-domain`：通用 Agent 会话、消息、SSE、文件资产、场景绑定。
   - `xunzhi-media-domain`：实时转写、WebSocket 事件、TTS。
   - `xunzhi-ai-runtime`：限流、Guard、SingleFlight、恢复模式、线程池。
4. 如果一个需求跨两个以上域，切 `xunzhi-change-playbook`。
5. 如果一个问题是“现象不清楚但已经出故障”，切 `xunzhi-debug-playbook`。

## 一套统一读法

先问三个问题：

1. 这个对象是什么：主记录、运行态、快照、归档，还是接口契约？
2. 它的真相源在哪里：MySQL、MongoDB、Redis、YAML，还是 Java 常量？
3. 当前任务是在改对象语义、改流转规则、改接口契约，还是只在排障？

只要这三个问题没答清，就不要直接改代码。

## 先看什么

- 看到 `/api/xunzhi/v1/interview/**`、`questionNumber`、恢复、追问，先去面试域。
- 看到 `/api/xunzhi/v1/agents/**`、SSE 聊天、会话历史、场景绑定，先去通用 Agent 域。
- 看到 `@ServerEndpoint`、`transcription`、`tts`、WebSocket 推送，先去媒体域。
- 看到 `AI Guard`、`singleflight`、`flow-limit`、`loadMode`、`confidence`，先去运行时域。
- 看到 `@CurrentUser`、token、管理员、WebSocket 鉴权、归属校验，先去鉴权域。

## 统一原则

- 每个 Skill 都应该先回答“这个对象的真相源在哪里”。
- 修改任何对象前，先看它是主记录、派生结果、运行态缓存，还是契约对象。
- 如果同时影响两层以上，直接切 `xunzhi-change-playbook`。
- 如果现象比改动更明确，先切 `xunzhi-debug-playbook`。
- 如果名词都没对齐，先回到 `业务对象词典-zh.md`。

## 刷新规则

- 改接口、DTO、状态字段时，更新对应领域的对象词典和契约文档。
- 改工作流字段时，更新工作流契约和自动抽取结果。
- 改配置、stage、线程池时，更新运行时词典和配置索引。
- 改恢复、归档、缓存键时，更新真相源说明与排障剧本。
