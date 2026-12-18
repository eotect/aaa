## Asked: git 怎么从cached中复制一个文件出来，并保存为别的名字
## Answered by DeepSeek, 20261219
----------------------------------------------------------

如果你说的是 **Git 暂存区（index / cached）** 里的文件，想把它取出来另存为别的名字，用 `git show` 最直接：

```bash
git show :路径/文件名 > 新文件名
```

`:` 前缀表示从暂存区读取。例如暂存区里有 `src/config.py`，想另存为 `config_backup.py`：

```bash
git show :src/config.py > config_backup.py
```

### 几个常见变体

**从最近一次提交（HEAD）取，而不是暂存区：**

```bash
git show HEAD:src/config.py > config_backup.py
```

**从某个历史提交取：**

```bash
git show <commit-hash>:src/config.py > config_backup.py
```

**保留二进制内容（图片、压缩包等）**：`git show` 默认按文本输出，二进制文件建议用 `git cat-file` 更稳：

```bash
git cat-file -p :src/logo.png > logo_copy.png
```

`-p` 会按对象内容原样输出，适合二进制。

### 注意

- `git show :file` 里的路径是**相对于仓库根目录**的，不是当前目录。如果你在子目录里，要么写全路径，要么先 `cd` 到仓库根目录。
- 如果暂存区里没有这个文件（比如只 `git add` 过又删了），会报 `fatal: path 'xxx' does not exist in ':'`，先用 `git ls-files --stage` 确认暂存区里有哪些文件。
- 重定向 `>` 会覆盖目标文件，想追加用 `>>`，想先确认内容可以先 `git show :file | less` 看一眼。



