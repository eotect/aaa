## Asked: lua找不到luarocks的lib
## Answered: By DeepSeek, 20261219
---------------------------------

Lua 找不到 LuaRocks 安装的库，通常是因为 **Lua 的模块搜索路径（`package.path` / `package.cpath`）没有包含 LuaRocks 的安装目录**。LuaRocks 安装完模块后，并不会自动修改 Lua 的搜索路径，需要你手动配置环境变量或让脚本加载 LuaRocks 的 loader。

### 最快验证：让 LuaRocks 告诉你正确路径

在终端执行：

```bash
luarocks path
```

它会输出当前 LuaRocks 配置下应该设置的 `LUA_PATH` 和 `LUA_CPATH` 值。把输出内容复制到你的 shell 配置文件（如 `~/.bashrc` 或 `~/.zshrc`）中即可。

### 方案一：配置环境变量（永久生效）

如果你是用 `--local` 参数安装的（模块在 `~/.luarocks/` 下），需要把用户目录加入搜索路径。以 Lua 5.4 为例：

```bash
export LUA_PATH="$HOME/.luarocks/share/lua/5.4/?.lua;$HOME/.luarocks/share/lua/5.4/?/init.lua;;"
export LUA_CPATH="$HOME/.luarocks/lib/lua/5.4/?.so;;"
```

关键点：
- **版本号要匹配**：把 `5.4` 换成你实际使用的 Lua 版本（用 `lua -v` 查看）。
- **末尾的双分号 `;;` 不能省**：它表示“追加到 Lua 内置的默认搜索路径之后”，否则可能会覆盖掉系统自带的模块路径。
- 如果是全局安装（没用 `--local`），路径通常是 `/usr/local/share/lua/5.x/` 和 `/usr/local/lib/lua/5.x/`。

### 方案二：在脚本内自动加载（最省事）

不想折腾环境变量的话，在 Lua 脚本的**第一行**加上：

```lua
require "luarocks.loader"
```

这行代码会自动加载 LuaRocks 的路径配置，让后续的 `require` 能识别到 LuaRocks 安装的模块（无论全局还是本地安装）。

### 针对 `luasystem` 的特殊注意

`luasystem` 是一个包含 C 模块的包。根据其打包结构，`require "system"` 实际加载的是 `system/init.lua`（wrapper），而底层 C 模块是 `system/core.so`。因此：

- **`LUA_PATH` 必须包含 `?/init.lua` 模式**，否则 `require "system"` 找不到入口文件。
- **`LUA_CPATH` 必须包含 `?.so` 或 `?/core.so` 模式**，否则底层 C 库加载失败。

如果你只配置了 `?.lua` 而漏了 `?/init.lua`，就会报 `module 'system' not found`。

### 快速排查步骤

1. 终端运行 `lua -e "print(package.path)"`，看输出里是否包含 LuaRocks 的目录。
2. 运行 `luarocks path`，对比你当前环境变量是否一致。
3. 确认 Lua 版本与 LuaRocks 安装时使用的版本一致（`lua -v` 和 `luarocks --version` 输出中的 Lua 版本）。
