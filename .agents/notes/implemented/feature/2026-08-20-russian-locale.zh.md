# Agent Note: 俄语 GUI 语言作为第三种内置语言

Status: implemented

[English](2026-08-20-russian-locale.md) | 中文

## 问题

浏览器客户端的语言注册表只内置两种可选语言：`packages/client/locale` 在私有且冻结的 `LOCALES` 列表中硬编码 `zh` 与 `en`，`LocaleRuntime.setLocale(id)` 对列表之外的任何 id 都会抛错，持久化的 `LocaleSettingsSchema` 也只接受已内置的 id。没有任何公开 API 能注册或激活第三种语言，且动态客户端插件不暴露 `document`/`window`（客户端 Builtins 为 `ctx`、`React`、`host`、`styles`、`console`），因此基于 DOM 文本改写的翻译层也不可用。俄语读者因而无法通过任何插件获得俄语界面；只有在源码中扩展语言系统才能满足这一需求。

## 决策

新增 `ru` 作为第三种一等内置语言，扩展[客户端文案 rollout note](../architecture/2026-07-30-client-locale-full-rollout.zh.md) 确立的规范：

- `packages/client/locale` 在 `LOCALE_IDS`、`LOCALES`（`label: 'Русский'`）与 `DOCUMENT_LANGUAGE`（`ru`）中加入 `'ru'`，并为 `common` 与 `settings.locale` 命名空间注册 `ru` 字典。
- 每个 feature 命名空间（`conversation`、`sidebar`、`workspace`、`settings.*`、`model`、`job`、`goal`、`skill`、`subagent`、`cordis`、`session-log-export` 等）新增 `export const ru`，按 `zh` 键集与顺序镜像，并把类型化的 `register(ns, { zh, en })` 改为 `{ zh, en, ru }`。
- 两种 `locales.ts` 之外的注册形态（`ui-directory-picker-browse` 的内联 `dictionaries` 数组、`ui-permission-presets` 的内联单语言 `permission.access` 注册）各自加入 `ru` 条目；`ui-settings-models` 的共享欢迎通知文案在 `onboarding-copy.ts` 中新增 `ru` 分支。
- `zh` 仍是键集唯一来源；`en` 与 `ru` 各自对照 `zh` 做完整性检查，类型化 `register` 签名中的 `Record<LocaleId, …>` 在类型检查时强制三语平衡。

## 曾考虑的替代方案

**用插件注册 `ru` 字典。** 否决：非类型化的 `register(ns, locale, dict)` 能登记 `ru` 条目，但 `setLocale('ru')` 会抛 `locale "ru" is not registered`，且没有 API 能扩展私有的 `LOCALES` 列表——因此这些字典永远无法被激活。

**DOM 翻译覆盖层。** 否决：动态客户端插件不暴露 `document`、`window` 或 `MutationObserver`，文本改写层会与渲染器冲突，且每次重渲染都会破坏它。

**只翻译 `common` 命名空间。** 否决：只覆盖共享词汇；几乎所有可见文案位于 feature 命名空间，仍将保持未翻译。

## 后果

俄语成为一等可选语言：它出现在「设置 → 通用 → 语言」中，会被 `ru` 浏览器自动识别，并像其他内置语言一样持久化。代价是每个命名空间都要永久维护第三份字典——缺失 `ru` 现在会成为类型错误，因此未来的命名空间必须交付全部三种语言。对于使用 `one`/`other` 键结构的条目，俄语复数形式是近似的（三档俄语复数被压缩为两档）。
