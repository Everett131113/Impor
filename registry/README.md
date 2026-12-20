# Impor 官方包源

源地址（已内置在 5.17.4 起的原生 CLI 里，装包不用配置）：

```
https://everett131113.github.io/Impor/registry
```

索引：`index.json` · 每个包：`<包名>/<包名>.zip` · 每个包都有 sha256，装的时候会打印并校验。

## 装一个

```
impor pkg init app
cd app
impor pkg add mathx
```

然后在脚本里直接 `import mathx` 就能用。装下来的库放在工程的 `lib\` 里，`impor pkg list` 看装了哪些。

想要别的源（内网、离线机器）：`impor pkg registry <地址|本地目录>`。

## 现有的包

17 个包（`impor pkg search` 看到的就是这份）。

| 包 | 做什么 |
| --- | --- |
| argkit | 命令行参数解析：旗标、位置参数、默认值回退 |
| arrx | 数组：分块 / 拍平 / 去重 / 去空 / 首尾取值 |
| csvx | CSV 字面处理：解析行 / 生成行 / 取表头 |
| datex | 日期：闰年 / 月天数 / 年内第几天 / 两日相隔 / ISO 串 |
| demo_pkg | 演示包：最小可装结构示例（照着它抄结构最快） |
| filekit | 文件与路径：读写、扩展名、路径拼接、目录枚举 |
| hashx | 哈希：FNV-1a 32 / DJB2 / 分桶 / 十六进制 |
| ini | INI：分段取值与段名列表 |
| jsonx | JSON 轻读：取字段 / 列键 / 判存在 / 转文本 |
| logx | 日志：按级别成行 / 追加写入 / 读末尾 N 行 |
| mathx | 数学：整数幂 / 开方 / 定点四舍五入 / 均值 / 中位数 / 标准差 / 百分比 |
| retryx | 重试与容错：试调用 / 有限次尝试 / 最后错误 / 成功判定 |
| strbox | 字符串小工具：反转 / 回文 / 前后缀 / 计字符 / 查下标 |
| strkit | 字符串：重复 / 居中 / 截断 / 词数 / slug / 标题化 |
| urlx | URL：解析 / 取查询参数 / 拼接 / 取主机名 |
| uuidx | 随机标识：36 位 id / 短 id / 带前缀 id |
| webkit | HTML 转义与标签组装：转义文本、编码属性、拼装元素 |

## 投稿你自己的库

一个小工具、一个算法、一段你反复写的东西，都可以发上来。步骤只有三步：

**1. 写**

```
impor pkg init mylib
```

工程里会有 `mylib\impor.toml` 和 `mylib\mylib.impor`。实现写在 `mylib.impor` 里，**每个要给别人用的函数，函数体下面空一行，跟一行 `export 函数名`**：

```
def twice(n: int) -> int
    return n * 2

export twice
```

**2. 打包**

把 `impor.toml` 和 `mylib.impor` 两个文件压成一个 zip —— 两个文件直接放包根，**不要再套一层目录**：

```
mylib.zip
├─ impor.toml
└─ mylib.impor
```

算一下 sha256：

```
certutil -hashfile mylib.zip SHA256
```

**3. 提 PR**

- 把 zip 放到 `registry/mylib/mylib.zip`
- 在 `registry/index.json` 的 `packages` 里加一项（照现有条目的样子写，`url` 写 `mylib/mylib.zip`，`sha256` 用上一步的值）
- 在 `registry/names.txt` 里加一行：`包名 · 一句话说明`（`impor pkg search` 就是读这个文件）
- 提一个 Pull Request，说明这个库干什么用

合并之后，任何人 `impor pkg add mylib` 就装上了。合并前你自己也可以先测：`impor pkg registry <本地目录>` 指到你自己的源上试。

## 几个坑（都是实测踩出来的）

- **入口必须是一个文件**：实现放 `lib/` 子目录里，装到别人的工程会报 `E1015 找不到模块`。`__pkg__.impor` 当入口在 5.17 里会解析成空表，报 `E1006`。
- **每个对外函数都要 `export`**：漏了就是 `E1006 模块没有属性`，而且报的是调用方那一行，很难找。
- **发布前清掉 `_build_tmp`**：编译器会在包里留几百 KB 的中间 C 文件，不清就会打进 zip。
- **本机同名缓存会遮蔽**：`~\.impor\pkg\<名字>` 里有旧版本时，运行时会优先找到它，症状是"我明明改了却没生效"。删掉缓存目录再试。

## 这个源是什么

静态文件，放在 GitHub Pages 上，没有服务器、没有数据库、没有登录。任何人可以 fork 一份，也可以把它整个复制到自己的内网目录里用 `impor pkg registry` 指过去。

包的内容由投稿者负责。这里只保证：索引里写的 sha256 和你下载到的文件的 sha256 一致 —— 装的时候会当场校验并打印出来。

## 维护者须知：两份索引、三种布局、弃用

5.17.0 的原生 `impor pkg` 读索引的顺序是 **`index.txt` → `index.json` → 现场扫目录**。`index.txt` 一行一个版本：

```
包名|版本|sha256|相对路径[|弃用消息]
```

（`#` 开头的行是注释。）它优先于 json，是因为按 `|` 切四刀不可能解析错；json 留给别的工具和网页读。

推送前唯一的闸门：

```
pwsh -File tools\publish_registry.ps1 -Check
```

它会校验每一行的 zip 存在、sha 对得上、没有重复条目，并且 txt 与 json 说的是同一批包（不一致退 2）。两份索引不同步，装包结果会因读哪份而不同。

三种布局都认：

```
<包>\<包>.zip             无版本号（早期 13 个包是这种）
<包>\<包>-<版本>.zip      带版本号（新包一律用这个）
<包>-<版本>.zip           平铺在根目录（早期格式，仍认，不再新增）
```

**版本号不可重用**：目标 zip 已存在时 `pkg publish` 直接拒绝 —— tar 带 mtime，同内容打两次 sha 都不一样，覆盖会让已经装过的人的锁突然失配。

弃用不删行：

```
impor pkg deprecate <包名> "改用 xxx"    装得上，装的时候看到提醒
impor pkg deprecate <包名>              清除标记
impor pkg unpublish <包名>@<版本>         撤版，必须写明版本，防手滑撤整包
```

删行的话，已经写了 `>=1.0.0` 的工程再 install 会得到「源上没有这个版本」，而且看不出原因。

已知限制：索引和 zip 都不签名（防手滑，不防故意替换）；支持 `^1.0.0`、`>=1.0.0` 这类比较，不支持 `>=1.0.0 <1.2.0` 空格并列的 range；install 取约束交集里的最高可装版本，不做回溯求解；`index.json` 由 `tools\publish_registry.ps1` 维护，`impor pkg index` 只写 txt。

