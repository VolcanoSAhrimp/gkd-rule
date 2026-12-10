# 火山虾的GKD订阅

订阅 id: 557。添加订阅时任选下面**一个能打开的链接**即可——GKD 的更新检查走相对路径，**以后自动从你添加时用的那个地址更新**，不需要再改。

## 订阅链接（复制整行到 GKD）

| 入口 | 链接 | 说明 |
| --- | --- | --- |
| GitHub Pages ⭐国内推荐 | `https://volcanosahrimp.github.io/gkd-rule/dist/gkd.json5` | 国内直连可达，更新延迟约 1-2 分钟 |
| GitHub raw | `https://raw.githubusercontent.com/VolcanoSAhrimp/gkd-rule/main/dist/gkd.json5` | 国内时常需代理，兜底 |
| jsdelivr(fastly) | `https://fastly.jsdelivr.net/gh/VolcanoSAhrimp/gkd-rule@main/dist/gkd.json5` | CDN 缓存最长约 12 小时，新版有延迟 |
| jsdelivr(gcore) | `https://gcore.jsdelivr.net/gh/VolcanoSAhrimp/gkd-rule@main/dist/gkd.json5` | 同上，国内可达性一般最好 |
| jsdelivr(testingcf) | `https://testingcf.jsdelivr.net/gh/VolcanoSAhrimp/gkd-rule@main/dist/gkd.json5` | 同上 |

## 已添加订阅的老用户想换线路

订阅卡片 → 右上角三个点 → 编辑 → 把链接整体换成新入口即可，组的启用/点击记录保留，不用删除重加。

## 更新流程

改 `src/` 下的 ts → push → GitHub Actions 机器人自动重建 `dist/` 并提交 `chore: vNN` → Pages 一两分钟内同步。

这是AI生成的。
