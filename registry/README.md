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

## 包长什么样（这个形状已经装过、跑过）

```text
strbox/                 ← 包工程根
├─ impor.toml           ← name / version / entry
├─ strbox.impor         ← 真正的实现，每个要对外用的 def 后面跟一行 export <函数名>
└─ main.impor           ← 用法示例，装完不影响使用
```

装完在项目里是 `lib/strbox/strbox.impor`，`import strbox` 直接命中，调用写成 `strbox.reverse("impor")`。

**两条弯路已经踩过，别再走：**

- 实现不要放进 `lib/` 子目录（`lib/strbox/lib/strbox.impor`）。装到别人工程后搜索根对不上，直接 `E1015 找不到模块`。
- 不要用 `__pkg__.impor` 当入口。5.17 里它只会被解析成一个空字典，`strbox.core` 和 `strbox.reverse` 都报 `E1006 模块没有属性`。

## 投稿自己的库

1. **建包**：`impor pkg init 你的库名`。
2. **改结构**：删掉模板生成的 `lib/` 目录；在包根新建 `<库名>.impor` 写实现，每个要对外用的 `def` 后面跟一行 `export <函数名>`。
3. **自测**：开一个外部工程，把包目录整个拷到它的 `lib/<库名>/` 下，`import <库名>` 调一遍。不要只在包目录里自测，搜索根不一样。
4. **清产物**（重要）：删掉 `_build_tmp/`、`*.exe`、`*.impsrc`、`dist/`。第一次发时没清，归档 127 KB，里面塞了一份 444 KB 的中间 C 文件；清完只剩 1.2 KB。
5. **打包**：`impor pkg publish . --registry ./_out`，得到 `_out/index.json` 和 `_out/<库名>-<版本>.zip`。
6. **提 PR**：把 zip 放进本目录，再把 `_out/index.json` 里那条合并进本目录的 `index.json`。`sha256` 必须与 zip 实际哈希一致，装的时候客户端会重算比对，不一致直接拒绝。
7. **合并后即可装**。

## 已有包

| 包 | 版本 | 说明 |
| --- | --- | --- |
| `strbox` | 0.1.0 | 字符串小工具：`reverse` / `is_palindrome` / `starts_with` / `ends_with` / `count_char` / `index_of`。用法 `import strbox` → `strbox.reverse("impor")` |

## 六个真实注意点

- **发布不能一键**：静态托管只支持 GET，没有 PUT，所以必须走 PR 或维护者自己 publish。
- **没有撤销**：同名同版本重发会直接覆盖，没有 yank。发之前把版本号改对。
- **缓存会遮蔽同名模块**：如果 `~/.impor/pkg/` 里已经有一个同名旧包，它会盖住项目里的模块，症状是“明明写了这个函数，却报 `E1006 模块没有属性`”。遇到先 `impor pkg remove <名字>` 再试。这条坑过一次，排查花了很久。
- **改完模块要清侧车**：`main.impor` 旁边会有 `main__run.exe.impsrc`，不清掉的话编译器认为“已是最新”并复用旧产物，改的代码不生效。
- **包内 `impor.toml` 的 paths 不决定安装后的搜索根**：决定搜索根的是使用方工程的 `impor.toml`，安装器只往里补 `./lib`。
- **模块名不要和本机缓存里的包重名**：重名时缓存优先，而且报错指向的是你的代码，很容易误判成语言 bug。
