# Agent Note: Russian GUI locale as a third shipped language

Status: implemented

English | [中文](2026-08-20-russian-locale.zh.md)

## Problem

The browser client's locale registry ships exactly two selectable languages: `packages/client/locale` hard-codes `zh` and `en` in a private, frozen `LOCALES` list, `LocaleRuntime.setLocale(id)` throws for any id outside that list, and the durable `LocaleSettingsSchema` accepts only the shipped ids. No public API registers or activates a third locale, and dynamic client plugins expose no `document`/`window` (the client Builtins are `ctx`, `React`, `host`, `styles`, `console`), so a DOM-text-rewriting translation layer is unavailable too. A Russian reader therefore cannot get a Russian interface through any plugin; only extending the locale system in source satisfies the request.

## Decision

Add `ru` as a third first-class shipped locale, extending the canon the [client copy rollout note](../architecture/2026-07-30-client-locale-full-rollout.md) established:

- `packages/client/locale` adds `'ru'` to `LOCALE_IDS`, `LOCALES` (`label: 'Русский'`), and `DOCUMENT_LANGUAGE` (`ru`), and registers `ru` dictionaries for the `common` and `settings.locale` namespaces.
- Every feature namespace (`conversation`, `sidebar`, `workspace`, `settings.*`, `model`, `job`, `goal`, `skill`, `subagent`, `cordis`, `session-log-export`, …) adds an `export const ru` mirroring its `zh` key set in order, and its typed `register(ns, { zh, en })` becomes `{ zh, en, ru }`.
- The two registration shapes outside `locales.ts` (`ui-directory-picker-browse`'s inline `dictionaries` array and `ui-permission-presets`'s inline single-locale `permission.access` registers) each gain a `ru` entry; `ui-settings-models`'s shared welcome-notice copy gains a `ru` branch in `onboarding-copy.ts`.
- `zh` stays the key-set source of truth; `en` and `ru` are each checked complete against it, and the typed `register` signature's `Record<LocaleId, …>` now enforces trilingual balance at typecheck.

## Alternatives considered

**A plugin registering `ru` dictionaries.** Rejected: the untyped `register(ns, locale, dict)` can record `ru` entries, but `setLocale('ru')` throws `locale "ru" is not registered`, and no API extends the private `LOCALES` list — so the dictionaries can never become active.

**A DOM translation overlay.** Rejected: dynamic client plugins expose no `document`, `window`, or `MutationObserver`, and a text-rewriting layer would fight the renderer and break on every re-render.

**Translating only the `common` namespace.** Rejected: it covers only shared vocabulary; nearly all visible copy lives in feature namespaces and would stay untranslated.

## Consequences

Russian is a first-class selectable language: it appears in Settings → General → Language, is auto-detected for `ru` browsers, and persists like the other shipped locales. The cost is a permanent third dictionary per namespace — a missing `ru` is now a type error, so future namespaces must ship all three locales. Russian pluralization is approximate where a key uses the `one`/`other` schema (three-form Russian plurals collapse to two forms).
