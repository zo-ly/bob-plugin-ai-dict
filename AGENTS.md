# AGENTS.md

Bob 翻译插件：调用 OpenAI 兼容接口，单词走词典结构（`toDict`），整句走普通翻译，均流式输出。功能、配置、开发命令见 README。

## 设计原则：轻量

单端点小插件，厂商清单和多余选项都是负债；报错时引导用户换模型，比替用户兜底更符合定位。

- 不维护厂商清单，也不硬编码厂商 URL（PR #2 往请求里按厂商注入 `enable_thinking` 就是因此被拒）；不为不合适的选型加配置项。新增功能先问「能不能不加选项、不判断厂商」。
- 只承诺两件事：默认配置下主流端点可用；不可用时报错诚实，并给出方向。
- 任何请求都不传 `max_tokens`，输出边界交给服务端默认值。连通性验证只管能不能通，只返回思考内容（reasoning-only）的也放行。
- 细节写进 README。设置项的 desc 只写一句话；错误文案只写诊断和该怎么做，示例细节不进报错。

## 文案

- 设置项 desc 和插件 summary 结尾不加句号。
- 句中分隔用分号，例如「接口密钥；本地模型可留空」。

## 验证

`npm run typecheck && npm run lint && npm test`，与 CI（`ci.yml`）一致。

## 发版

推送 `v*` tag 会触发 `release.yml` 发布，用户的 Bob 会收到更新。发版（`npm run release` / `scripts/release.sh`、打 tag、推 tag）只由用户手工执行，agent 准备好后把命令交给用户。

推送 main 只跑 CI，不会发版，按全局约定执行。Dependabot 的 npm 小版本、补丁和安全更新在 CI 通过后自动合并到 main。
