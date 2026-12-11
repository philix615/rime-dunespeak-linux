# 沙丘语输入方案 · Linux 移植版

本仓库是 [APIDYAHan/rime-dunespeak](https://github.com/APIDYAHan/rime-dunespeak) 的 **Linux 移植版**，
原方案与词库版权归原作者所有（MIT License，见 LICENSE）。

## 原理（未改动）

- `dunespeak.schema.yaml`：Rime 方案，词库复用 `luna_pinyin`，经 t2s 转简体
- `lua/dune.lua`：librime-lua 过滤器，把候选词改写成《未知伤亡》Dune 的说话方式
- `dunespeak.custom.yaml`：强度微调（`dune/strength`: 1/2/3）

以上文件与原版完全一致，未做修改。

## Linux 安装

### 依赖（Arch 系示例，其他发行版请换成对应包名）

```bash
# fcitx5 用户
sudo pacman -S --needed fcitx5-rime librime-data
# ibus 用户
sudo pacman -S --needed ibus-rime librime-data
```

`librime-data` 提供 `luna_pinyin` 词库与 `librime-lua` 插件，缺一不可。

### 安装步骤

1. 把 `dunespeak.schema.yaml`、`dunespeak.custom.yaml` 复制到 Rime 用户目录：
   - fcitx5：`~/.local/share/fcitx5/rime/`
   - ibus：`~/.config/ibus/rime/`
2. 把 `lua/dune.lua` 复制到用户目录下的 `lua/` 子目录。
3. 在用户目录的 `default.custom.yaml` 的 `schema_list` 中加入：
   ```yaml
   patch:
     schema_list:
       - schema: dunespeak
   ```
4. 部署：
   ```bash
   rime_deployer --build <用户目录> /usr/share/rime-data <用户目录>/build
   ```
   或在输入法设置里点「重新部署」。
5. 切换到「沙丘语·Dune」方案，打 `woele` 试试。

## 使用

| 想打 | 拼音键序 |
|---|---|
| 沙丘饿饿 | `woele` 后按空格（整句连写，中途不要按空格） |

强度调整：编辑 `dunespeak.custom.yaml` 中 `"dune/strength"`（1=只换词，2=默认，3=重口吃），改完重新部署。
