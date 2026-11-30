# rime-genshin-dicts

《原神》Rime 词库。

## 简介

- `yuanshen.dict.yaml` — 原神词库,当前版本 **7.3.0**,共 **23176** 条词条,均带拼音
- 词条以自编词库为基础,用 [bilibili「更好的原神·狛荷屋」词典](https://www.bilibili.com/toy/Komaniya) 补充合并,二者取并集
- 拼音结合词典官方生僻字注音与多音字修正,例如:
  - 杉木 → `sha mu`(官方注音 杉=shā)
  - 八重神子 → `ba chong shen zi`、白术 → `bai zhu`、咖喱虾 → `ga li xia`

## 词库格式

标准 Rime 词典格式:每行「词条 + 制表符 + 拼音」,拼音按字用空格分隔,无频率列:

```
艾弗提尔维特	ai fu ti er wei te
若陀龙王	ruo tuo long wang
八重神子	ba chong shen zi
```

词库头部 `sort: original` 保持词典原始顺序。

## 使用方法

1. 将 `yuanshen.dict.yaml` 复制到你的 Rime 用户目录(小狼毫 Weasel 通常为 `%APPDATA%\Rime`);
2. 在所用输入方案的词典文件(如 `rime_frost.dict.yaml`)的 `import_tables:` 中添加:

```yaml
import_tables:
  - yuanshen # 原神词库
```

3. 重新部署(小狼毫:右键托盘图标 → 重新部署)。

## 说明

本词库仅为玩家非官方爱好者交流使用，所有游戏相关商标和内容版权归米哈游所有，不得用于商业用途
