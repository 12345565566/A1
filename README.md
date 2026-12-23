# A1 · 极简整合包仓库
「二源通道」清单源 + 极简整合包文件。极简包只包含模组工坊 ID 清单与排序文件，不含游戏本体，也不含模组文件。

> 当前为内部测试仓库，暂未对外发布。

## 仓库结构

```text
packs.json                         二源通道清单（固定文件名）
covers/
  default.jpg                      默认封面 800×500
  机械军团400.jpg                  整合包封面 800×500
packs/
  机械军团400/
    机械军团400.zip                极简整合包（玩家下载这个）
    模组列表.txt                   与 zip 内清单同源，便于人工核对
    ModsConfig.xml                 与 zip 内排序同源，便于人工核对
```

## 已收录

| 整合包 | 游戏版本 | 模组数 | ZipSize | UnzippedSize | 说明 |
|---|---|---|---|---|---|
| 机械军团400 | 1.7 | 407（401 工坊 + 6 官方节点） | 13 KB | 30 KB | 1.7.5037；实测进菜单约 117 秒；0 个本地模组，无 `Mods/` |

`机械军团400.zip` 根目录平铺 `模组列表.txt`、`ModsConfig.xml`、`pack.json` 三个文件；401 个数字工坊 ID，无 `local:` 条目；排序文件 407 条 `activeMods`（401 个工坊模组 + 6 个官方节点），全部有来源。

## 启动器接入

在启动器 设置 → 资源获取 → 二源通道 填入：

```text
https://raw.githubusercontent.com/12345565566/A1/main/packs.json
```

保存后回到资源页点「刷新」。raw 直链有 1–2 分钟缓存。国内访问 raw 不稳时，可换 ghproxy 形态：

```text
https://ghproxy.net/https://raw.githubusercontent.com/12345565566/A1/main/packs.json
```

## 更新顺序

1. 先替换 `packs/机械军团400/机械军团400.zip`，确认 raw 能下载到。
2. 再改 `packs.json` 里的 `ZipUrl` / `ZipSize` / `ModCount` 等字段。
3. 提交，等 1–2 分钟（raw）后在启动器里刷新。
4. 中文路径的链接必须做百分号编码（`packs.json` 中已编码）。

## 新增一个包（同一个仓库，不新建仓库）

一个仓库可以放多个包。加第二个包时，只在本仓库里做四件事：

1. 建 `packs/<包名>/`，放入 `<包名>.zip`（可选同放 `模组列表.txt`、`ModsConfig.xml` 便于核对）。
2. 放封面 `covers/<包名>.jpg`（800×500）。
3. 在 `packs.json` 数组里追加一条对象：字段与现有条目相同，`Name` 填包名，`ZipUrl` / `Cover` 填对应的 raw 直链，中文路径做百分号编码。
4. 提交推送，等 1–2 分钟 raw 缓存后在启动器里刷新。

二源通道地址始终是 `.../packs.json`，不用改。包多到手改 JSON 嫌麻烦时，再上文档第 11 章的发布台或脚本自动写清单。

## 清单约定

- `packs.json`：UTF-8 无 BOM，2 空格缩进，顶层数组，字段名用英文键。
- 必填 `Name`，且 `QuarkUrl` / `XunleiUrl` / `ZipUrl` 至少一个非空。
- 本仓库当前只收录极简包，`MiniPack` 写 `1`，下载链接走 `ZipUrl`。
- 极简包排序中的 packageId 必须全部来自 `模组列表.txt` 或压缩包内 `Mods/`。
