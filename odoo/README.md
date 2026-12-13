# Odoo 19.0 / 20.0 开发技能

同一套技能可用于两个版本的项目。每次处理任务时，先确认目标版本和实际运行环境，再按[版本选择指南](odoo-guidelines/references/versions.md)查阅对应规则。支持分别开发和迁移两版模块，不保证同一个插件包能直接在两版安装。

## 安装到 Codex

6 个技能互相引用，请装在同一目录下。以下命令适合首次安装，发现同名目录或符号链接会停止，避免覆盖本地修改。已有旧版时，先将同名目录备份到技能目录之外。

```bash
(
  set -eu
  git clone https://github.com/bluewms/skills.git bluewms-skills
  cd bluewms-skills/odoo
  dest="${CODEX_HOME:-$HOME/.codex}/skills"
  mkdir -p "$dest"
  for src in odoo-*; do
    test -f "$src/SKILL.md"
    if [ -e "$dest/$src" ] || [ -L "$dest/$src" ]; then
      echo "已存在 ${dest}/${src}，请先备份" >&2
      exit 1
    fi
  done
  cp -R odoo-* "$dest/"
)
```

重新开启 Codex 会话。其他支持 Agent Skills 的工具可将 6 个 `odoo-*` 文件夹复制到其技能目录。分发修改版时请一并保留本目录的许可、版权和修改说明。

## 使用示例

- “用 `$odoo-guidelines` 给 Odoo 19.0 的自研模块增加公司隔离和只读权限。”
- “用 `$odoo-web-guidelines` 把这个 Owl 2 组件迁移到 Odoo 20.0，保留 19.0 的实现。”
- “用 `$odoo-review` 分版本检查这个提交，说明哪些测试需要各自运行。”

| 技能 | 适用场景 |
| --- | --- |
| [odoo-guidelines](odoo-guidelines/SKILL.md) | 模块、ORM、控制器、视图、权限和 Python 测试 |
| [odoo-web-guidelines](odoo-web-guidelines/SKILL.md) | Owl 2 / 3、模板、资源包与 Hoot 测试 |
| [odoo-security](odoo-security/SKILL.md) | 权限、公司隔离、RPC、SQL 和模板安全审查 |
| [odoo-review](odoo-review/SKILL.md) | 按目标版本审查变更，区分移植问题和通用缺陷 |
| [odoo-git](odoo-git/SKILL.md) | 向 Odoo 上游提交代码时的分支、提交和 PR 规范 |
| [odoo-stable-policy](odoo-stable-policy/SKILL.md) | 上游稳定分支的修复限制和兼容性要求 |

自研插件的功能、升级和 Git 流程按各自仓库约定执行。若项目只包含 addon，可在项目说明中标明配套 Odoo 版本和源码位置。多版本工作区应分别标注，避免用相邻源码推断容器版本。

## 主要差异与核对依据

| 范围 | Odoo 19.0 | Odoo 20.0 |
| --- | --- | --- |
| 权限 | [ACL](https://github.com/odoo/odoo/blob/fd2d3ff0c0d6daeea561015810531d0351a1137e/odoo/addons/base/security/ir.model.access.csv) 加 [ir.rule](https://github.com/odoo/odoo/blob/fd2d3ff0c0d6daeea561015810531d0351a1137e/odoo/addons/base/models/ir_rule.py) | [ir.access](https://github.com/odoo/odoo/blob/ef61dbd2e967a67f3e094a4bdbf1d054d92f99ee/odoo/addons/base/security/ir.access.csv) 统一授权与限制 |
| 前端 | [Owl 2](https://github.com/odoo/odoo/blob/fd2d3ff0c0d6daeea561015810531d0351a1137e/addons/web/static/lib/owl/owl.js) 使用 `useState` 和 `useRef` | [Owl 3](https://github.com/odoo/odoo/blob/ef61dbd2e967a67f3e094a4bdbf1d054d92f99ee/addons/web/static/lib/owl/owl.js) 使用 `proxy` 和 `signal.ref()` |
| Bearer 路由 | [内置 rpc 作用域](https://github.com/odoo/odoo/blob/fd2d3ff0c0d6daeea561015810531d0351a1137e/odoo/addons/base/models/ir_http.py) | [声明 bearer_scope](https://github.com/odoo/odoo/blob/ef61dbd2e967a67f3e094a4bdbf1d054d92f99ee/odoo/http/routing_map.py) |
| 默认测试阶段 | [at_install](https://github.com/odoo/odoo/blob/fd2d3ff0c0d6daeea561015810531d0351a1137e/odoo/tests/common.py) | [post_install](https://github.com/odoo/odoo/blob/ef61dbd2e967a67f3e094a4bdbf1d054d92f99ee/odoo/tests/common.py) |

## 来源与许可

BlueWMS 于 2026-12-13 基于 [Odoo 20.0 官方技能目录](https://github.com/odoo/odoo/tree/ef61dbd2e967a67f3e094a4bdbf1d054d92f99ee/skills) 制作此社区适配版，保留[上游说明](UPSTREAM.md)。主要改动为共享版本选择指南、六个技能入口、两版 API 与测试示例，以及上游规范与独立项目的适用范围。后续同步时请按上述固定提交对比上游变化，并在对应版本重新核验差异。

本目录沿用上游 [GNU LGPL v3](LICENSE)，原始版权信息见 [COPYRIGHT](COPYRIGHT)。许可范围仅限本目录。
