# DeepSeek Harness 插件模板

[English](README.md) | 中文

面向 DeepSeek Harness 的独立 ESM
Cordis 插件模板。样例只有宿主侧，构建不需要 DSH 源码仓库。DSH、Node.js 和 pnpm 的版本以
[manifest](package.json) 为准。

## 运行样例

在仓库根目录运行：

```sh
pnpm install --frozen-lockfile
pnpm test
pnpm run build
```

要把 tarball 安装到隔离的 DSH Profile 中并验证激活，参见
[Profile 组合](.agents/skills/dsh-plugin-compose/SKILL.md)。

## 创建插件

1. 从本模板创建仓库，保留随仓 skills。
2. 按[脚手架步骤](.agents/skills/dsh-plugin-scaffold/SKILL.md)替换样例身份，对齐目标宿主版本。
3. 参考[源码布局](src/LAYOUT.md)和[测试布局](tests/LAYOUT.md)实现并验证功能。包元数据、Loader、展示、生命周期与客户端集成见[插件契约](docs/dsh-plugin-contracts.md)。

从 [dsh-plugin-development](.agents/skills/dsh-plugin-development/SKILL.md)
选择所需阶段。需要修改依赖或 DSH 宿主时，参见[补丁约定](patches/LAYOUT.md)。

## 分发

分发前完成[发布检查](.agents/skills/dsh-plugin-release/SKILL.md)。普通 `main`
推送只运行检查；[测试和正式构建可触发 npm 发布](.agents/skills/dsh-plugin-release/SKILL.md#npm-trusted-publishing)。
