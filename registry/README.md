# Impor 官方包源（静态托管）

这是 Impor 的官方包索引，跑在 GitHub Pages 上。整个源只需要两类文件：

- `index.json` —— 全量索引（包名 → 版本 → `{url, sha256, …}`）
- `<名字>-<版本>.zip` —— 包归档

## 怎么用

在项目 `impor.toml` 里加一段：

```toml
[registry]
url = "https://everett131113.github.io/Impor/registry/"
```

然后装：

```text
impor pkg install strbox
```

代码里直接调：

```impor
import strbox
print(strbox.core.reverse("impor"))
```

也可以不写配置文件，临时用环境变量：`IMPOR_REGISTRY=https://everett131113.github.io/Impor/registry/`。

装完会做三件事：归档落到 `~/.impor/pkg/<名字>/`、拷一份到项目的 `lib/<名字>/`、在 `impor.toml` 里记依赖并刷新 `impor.lock`。

## 包长什么样（已经实测能装能跑的形状）

```text
strbox/                 ← 包工程根，也是装完后 lib/strbox/ 的内容
├─ impor.toml           ← name / version / entry
├─ __pkg__.impor        ← 包入口，可以只有一行注释
├─ core.impor           ← 真正的实现，每个要对外用的 def 后面跟一行 export <函数名>
└─ main.impor           ← 示例，装完不影响使用
```

调用写法是 `import 包名` + `包名.子模块.函数()`，例如 `strbox.core.reverse("impor")`。

**不要把实现放进 `lib/` 子目录。** 那样装到别人工程后搜索根对不上，`import strbox` 会直接报 `E1015 找不到模块`——这条是踩过的坑，不是推测。

## 投稿自己的库

1. **建包**：`impor pkg init 你的库名`。
2. **改结构**：删掉模板生成的 `lib/<库名>_lib.impor` 和 `lib/` 目录；在包根新建 `__pkg__.impor`（写一行注释即可）和 `core.impor`（实现）。每个要对外用的 `def` 后面跟一行 `export <函数名>`，不 export 会报 `E1006 模块没有属性`。
3. **改路径**：`impor.toml` 里把 `paths` 写成 `[".", "./lib"]`。
4. **自测**：这种结构没法在包目录里直接 `import` 自己（搜索根不匹配）。开一个外部工程，`paths` 里加上指向包工程父目录的路径，再 `import 包名` 验证。
5. **清产物**（重要）：删掉 `_build_tmp/`、`*.exe`、`*.impsrc`、`dist/`。第一次发时没清，归档 127 KB，里面塞了一份 444 KB 的中间 C 文件；清完只剩 1.3 KB。
6. **打包**：`impor pkg publish . --registry ./_out`，得到 `_out/index.json` 和 `_out/<库名>-<版本>.zip`。
7. **提 PR**：把 zip 放进本目录，再把 `_out/index.json` 里对应的那条合并进本目录的 `index.json`。`sha256` 必须与 zip 实际哈希一致，装的时候客户端会重算比对，不一致直接拒绝。
8. **合并后即可装**，不用等别的东西。

## 已有包

| 包 | 版本 | 说明 |
| --- | --- | --- |
| `strbox` | 0.1.0 | 字符串小工具：`reverse` / `is_palindrome` / `starts_with` / `ends_with` / `count_char` / `index_of`。用法 `import strbox` → `strbox.core.xxx()` |

## 五个真实注意点

- **发布不能一键**：静态托管只支持 GET，没有 PUT，所以必须走 PR 或维护者自己 publish。
- **没有撤销**：同名同版本重发会直接覆盖，没有 yank。发之前把版本号改对。
- **缓存会遮蔽同名模块**：如果 `~/.impor/pkg/` 里已经有一个同名旧包，它会盖住你项目里刚改的模块，症状是“明明写了这个函数，却报 `E1006 模块没有属性`”。遇到先 `impor pkg remove <名字>` 再试。
- **改完模块要清侧车**：`main.impor` 旁边会有 `main__run.exe.impsrc`，不清掉的话编译器认为“已是最新”并复用旧产物，你改的代码不会生效。
- **包内 `impor.toml` 的 paths 不决定安装后的搜索根**：决定搜索根的是使用方工程的 `impor.toml`，安装器只会往里补 `./lib`。
