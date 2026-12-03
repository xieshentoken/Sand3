# 测试数据：pdf2.dat（JADE PDF2 卡片数据库）

原始文件 `pdf2.dat` 为 587,999,120 字节（561 MB）的 80 字节定长记录流
（7,349,989 张卡片），超出 GitHub 单文件 100 MB 限制，因此这里存放的是

**xz 压缩后按 30 MiB 分卷** 的 3 个分片。

## 文件

| 文件 | 大小（字节） |
| --- | --- |
| `pdf2.dat.xz.part000` | 31,457,280 |
| `pdf2.dat.xz.part001` | 31,457,280 |
| `pdf2.dat.xz.part002` | 24,080,560 |

合并后 `pdf2.dat.xz` 为 86,995,120 字节（83 MB，压缩比约 6.8:1）。

## 校验值（SHA-256）

分片：

```text
8a1fa8737fc2d6f456b73fe513e80c6d6c60e0feb1b1caef9fc4c898284a07ff  pdf2.dat.xz.part000
697447ca07840aeb874e91be4a5370354cda14cef49223e9469825b878cfba54  pdf2.dat.xz.part001
be0d390b983749e33c71d6b431a9c27f9dbbe9b2963b10d86f649cffa7cc6d0d  pdf2.dat.xz.part002
```

合并后的压缩包：

```text
2cc6dd184ee3ac139f98bb1b56c54147491fb9d874a3387051354a674e2e95ce  pdf2.dat.xz
```

还原出的原始文件：

```text
e25b521c4b8175902dce440ef2f63e8f44dce141445888d1e7cec06f930a4dbd  pdf2.dat
```

## 还原方法

macOS / Linux（在 `test data/` 目录内）：

```bash
cat pdf2.dat.xz.part* | xz -dc > pdf2.dat
shasum -a 256 pdf2.dat
```

Windows PowerShell：

```powershell
Get-Content pdf2.dat.xz.part000,pdf2.dat.xz.part001,pdf2.dat.xz.part002 -AsByteStream -Raw |
  Set-Content pdf2.dat.xz -AsByteStream -NoNewline
tar -xf pdf2.dat.xz 2>$null   # 若无 xz 命令，可先安装 7-Zip 再解压
```

校验值与上表一致后，把 `pdf2.dat` 放到 Sand3 启动目录，在界面中导入即可
（程序按 80 字节定长记录流式解析，不会修改原文件）。

## 注意

PDF2 卡片数据库可能受许可约束，仅用于本地测试；本仓库 `test data/` 下的
压缩分片不应随 Sand3 程序一起分发。
