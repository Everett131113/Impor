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

| 包 | 做什么 |
| --- | --- |
| strbox | 字符串小工具：反转 / 回文 / 前后缀 / 计字符 / 查下标 |
| arrx | 数组：分块 / 拍平 / 去重 / 去空 / 首尾取值 |
| csvx | CSV 字面处理：解析行 / 生成行 / 取表头 |
| datex | 日期：闰年 / 月天数 / 年内第几天 / 两日相隔 / ISO 串 |
| hashx | 哈希：FNV-1a 32 / DJB2 / 分桶 / 十六进制 |
| ini | INI：分段取值与段名列表 |
| jsonx | JSON 轻读：取字段 / 列键 / 判存在 / 转文本 |
| logx | 日志：按级别成行 / 追加写入 / 读末尾 N 行 |
| mathx | 数学：整数幂 / 开方 / 定点四舍五入 / 均值 / 中位数 / 标准差 / 百分比 |
| retryx | 重试与容错：试调用 / 有限次尝试 / 最后错误 / 成功判定 |
| strkit | 字符串：重复 / 居中 / 截断 / 词数 / slug / 标题化 |
| urlx | URL：解析 / 取查询参数 / 拼接 / 取主机名 |
| uuidx | 随机标识：36 位 id / 短 id / 带前缀 id |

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
