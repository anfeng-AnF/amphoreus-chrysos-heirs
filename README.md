# 翁法罗斯Chrysos Heirs（黄金裔）角色扮演 Skill 集合

本仓库用于集中维护翁法罗斯Chrysos Heirs（黄金裔）角色扮演 Skill，便于批量校准、群聊测试和后续统一发布。

## 内容

- `aglaea.skill`：阿格莱雅
- `tribbie.skill`：缇里西庇俄丝/缇宝系列
- `mydei.skill`：万敌
- `anaxa.skill`：那刻夏 / 阿那克萨戈拉斯
- `hyacine.skill`：风堇
- `cipher.skill`：赛飞儿
- `phainon.skill`：白厄
- `hysilens.skill`：海瑟音
- `cerydra.skill`：刻律德菈
- `evernight.skill`：长夜月
- `cyrene.skill`：昔涟
- `castorice.skill`：遐蝶 / Castorice，作为 Git submodule 引入

## 遐蝶 submodule

遐蝶 Skill 独立维护，不在本仓库直接修改。

- 本地参考源：`C:\Users\Bronya\.openclaw\skills\castorice.skill`
- GitHub 远程：`git@github.com:anfeng-AnF/castorice.skill.git`
- 跟踪分支：`codex`

克隆本仓库后请使用：

```powershell
git submodule update --init --recursive
```

若需要同步遐蝶 submodule 到远程 `codex` 分支最新提交：

```powershell
git submodule update --remote castorice.skill
```

## 维护约定

- 本仓库直接维护除遐蝶外的 11 个Chrysos Heirs（黄金裔） Skill。
- 遐蝶只作为独立 submodule、完成范例、世界观基准、剧情资料库和群聊参照。
- 若需要维护遐蝶本体，请在遐蝶独立仓库中处理，再更新本仓库中的 submodule 指针。
- 统一世界观、证据等级、冲突记录和时间线边界应在各角色目录内保持一致。
- 群聊模拟记录与工具位于：`C:\Users\Bronya\.openclaw\work\amphoreus-golden-heirs\groupchat_io`。


