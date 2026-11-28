# ai-constitution

给 Claude Code 用的用户级工程准则：一份全局宪法，加两份按需阅读的附录。

立场是「代码是要交接的资产」：没有上下文的接手者，不问原作者，也能看懂、改对、不踩雷。约束尽量交给类型、编译、测试去守，不靠人记得。

## 文件

| 文件 | 内容 | 何时生效 |
|---|---|---|
| `CLAUDE.md` | 全局宪法：冲突裁决顺序、适用范围，以及十节准则（扁平化、类型即法律、规则显式化、约束交给机器守、改动纪律、验证、数据并发与安全、演进与运维、排查与修复方案、输出契约） | 放在 `~/.claude/CLAUDE.md`，每个会话自动加载 |
| `constitution/stack-notes.md` | 技术栈附录：Java / Spring、MySQL / MyBatis-Plus、Vue / TS / Node、部署，按栈记具体的坑 | 宪法要求动到相关栈之前先读，不自动加载 |
| `constitution/review-checklist.md` | 代码审查清单：按问题类型记审代码时要找什么，每条是「现象 → 原因 → 做法 → 怎么找」 | 审查或写对应代码时按需读 |

条目都来自真实项目里踩过的坑，多数是测试全绿、线上也不报错的那一类。

## 使用

宪法正文按 `~/.claude/constitution/...` 引用附录，所以要装到这个位置。建议用软链，这样改动直接落在仓库里：

```bash
git clone git@github.com:weolwo/ai-constitution.git ~/workspace/ai-constitution
```

```bash
ln -s ~/workspace/ai-constitution/CLAUDE.md ~/.claude/CLAUDE.md
```

```bash
ln -s ~/workspace/ai-constitution/constitution ~/.claude/constitution
```

`~/.claude/CLAUDE.md` 已经存在时，先备份再链接。只想参考的话，直接读或挑几条抄进自己的 CLAUDE.md 也行。

## 与项目级 CLAUDE.md 的关系

- 用户当场的明确要求优先于宪法。
- 项目级 CLAUDE.md 可以按技术栈细化或收紧宪法，但不得放宽「三、规则显式化」与「十、输出契约」；其余各节项目有相反约定时照项目做。
- 宪法默认面向业务应用代码；写对外发布的库、框架、SDK 时，扁平化让位于兼容性。
