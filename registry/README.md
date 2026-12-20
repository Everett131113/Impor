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
print(strbox.reverse("impor"))
```

也可以不写配置文件，临时用环境变量：`IMPOR_REGISTRY=https://everett131113.github.io/Impor/registry/`。

装完会做三件事：归档落到 `~/.impor/pkg/<名字>/`、拷一份到项目的 `lib/<名字>/`、在 `impor.toml` 里记依赖并刷新 `impor.lock`。

## 投稿自己的库

1. **建包**：`impor pkg init 你的库名`，把实现写进 `lib/<库名>.impor`。每个要对外用的 `def` 后面跟一行 `export <函数名>`，不 export 的话调用会报 `E1006 模块没有属性`。
2. **自测**：在包目录里 `impor run main.impor`，确认能跑再发。建议在 `main.impor` 里把每个函数都调一遍，打印结果肉眼比一遍。
3. **清产物**（重要）：删掉 `_build_tmp/`、`*.exe`、`*.impsrc`、`dist/`。第一次发时没清，归档 127 KB，里面塞了一份 444 KB 的中间 C 文件；清完只剩 1.4 KB。
4. **打包**：`impor pkg publish . --registry ./_out`，得到 `_out/index.json` 和 `_out/<库名>-<版本>.zip`。
5. **提 PR**：把 zip 放进本目录，再把 `_out/index.json` 里对应的那条合并进本目录的 `index.json`。`sha256` 必须与 zip 实际哈希一致，装的时候客户端会重算比对，不一致直接拒绝。
6. **合并后即可装**，不用等别的东西。

## 已有包

| 包 | 版本 | 说明 |
| --- | --- | --- |
| `strbox` | 0.1.0 | 字符串小工具：`reverse` / `is_palindrome` / `starts_with` / `ends_with` / `count_char` / `index_of` |

## 四个真实注意点

- **发布不能一键**：静态托管只支持 GET，没有 PUT，所以必须走 PR 或维护者自己 publish。
- **没有撤销**：同名同版本重发会直接覆盖，没有 yank。发之前把版本号改对。
- **缓存会遮蔽同名模块**：如果 `~/.impor/pkg/` 里已经有一个同名旧包，它会盖住你项目里刚改的模块，症状是“明明写了这个函数，却报 `E1006 模块没有属性`”。遇到先 `impor pkg remove <名字>` 再试。
- **模块名与本机缓存重名时先排查**：不是语言 bug，是搜索路径里缓存优先，别浪费时间怀疑编译器。
