# 安装方式

## 初次安装 / 手动更新

1. 从 [GitHub Releases](https://github.com/chr233/ASFEnhance/releases) 下载插件的最新版本
2. 解压后将 `ASFEnhance.dll` 丢进 `ArchiSteamFarm` 目录下的 `plugins` 文件夹
3. 重新启动 `ArchiSteamFarm` , 使用命令 `ASFEnhance` 或 `ASFE` 来检查插件是否正常工作

## 子模块

> ASFEnhance 2.0.0.0 之后, 增加了子模块系统, 可以管理并更新受支持的插件

受支持的插件列表:

- [ASFBuffBot](https://github.com/chr233/ASFBuffBot) (Bugfix WIP)
- [ASFOAuth](https://github.com/chr233/ASFOAuth)
- [ASFTradeExtension](https://github.com/chr233/ASFTradeExtension) (Bugfix WIP)
- [ASFAchievementManagerEx](https://github.com/chr233/ASFAchievementManagerEx) (Bugfix WIP)
- ...

> 接入示例插件: [ASFEnhanceAdapterDemoPlugin](https://github.com/chr233/ASFEnhanceAdapterDemoPlugin)

## 插件更新 & 子模块更新

| 命令                      | 缩写 | 权限       | 说明                                                                 |
| ------------------------- | ---- | ---------- | -------------------------------------------------------------------- |
| `PLUGINSLIST`             | `PL` | `Operator` | 获取当前安装的插件列表, 末尾带 [] 的为可被 ASFEnhance 管理的子模块   |
| `PLUGINLIST`              | -    | `Operator` | 同 `PLUGINSLIST`                                                     |
| `PLUGINSVERSION [插件名]` | `PV` | `Master`   | 获取指定模块的版本信息, 未指定插件名时检查所有受支持的插件的版本信息 |
| `PLUGINVERSION`           | -    | `Master`   | 同 `PLUGINSVERSION`                                                  |
| `PLUGINSUPDATE [插件名]`  | `PU` | `Master`   | 自动更新指定模块, 未指定插件名时自动更新所有受支持的插件             |
| `PLUGINUPDATE`            | -    | `Master`   | 同 `PLUGINSUPDATE`                                                   |