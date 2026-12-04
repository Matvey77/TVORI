# Подтверждение авторства / Proof of Authorship

[🇷🇺 Русский](#как-проверить-авторство-ru) · [🇬🇧 English](#how-to-verify-authorship-en)

---

## Как проверить авторство (RU)

Поскольку **TVORI** — коммерческий проект с закрытым исходным кодом, в публичной витрине не публикуются исходники, AI-промпты и персональные реквизиты. Вместо этого в файле [`proof/build-manifest.json`](./proof/build-manifest.json) зафиксированы криптографические отпечатки приватного репозитория на момент сборки витрины:

| Поле | Опубликованное значение |
|---|---|
| Автор (GitHub) | [`@Matvey77`](https://github.com/Matvey77) |
| Дата среза приватного `HEAD` (UTC) | `2026-11-19T12:17:36Z` |
| `private_git_head_sha` | `da900db7e3d1bd57ea44eeb7dd7e4271f037cdc3` |
| `private_git_tree_sha` | `bf1dce2708fe5bcc70a93d69d55e67211d8a5cdb` |
| Количество коммитов в истории | `163` |
| `source_structure_sha256` | `0203b5d303667ecf5584fc39d97fc119c9c36533da8f402345d13e8e44a9b6ea` |
| Проверенный объём тестов | `617` тестов в `45` наборах |

### Проверка на техническом собеседовании или под NDA

Во время созвона (или при временном гостевом доступе к приватному репозиторию) автор выполняет две команды в корне приватного репозитория:

```bash
git rev-parse da900db7e3d1bd57ea44eeb7dd7e4271f037cdc3
git rev-parse da900db7e3d1bd57ea44eeb7dd7e4271f037cdc3^{tree}
```

И при необходимости пересчитывает `source_structure_sha256` (SHA-256 от отсортированного реестра отслеживаемых исходных файлов приватного репозитория), а также запускает `npm run check && npm test` в реальном времени. Совпадение Git-хешей математически невозможно подделать задним числом без владения точным деревом исходного кода и историей коммитов.

---

## How to Verify Authorship (EN)

Because **TVORI** is a proprietary commercial product, its private source code, AI prompts, and personal operator credentials are intentionally omitted from this public showcase. Instead, [`proof/build-manifest.json`](./proof/build-manifest.json) publishes immutable cryptographic fingerprints of the private repository at showcase build time:

| Field | Published Value |
|---|---|
| Author (GitHub) | [`@Matvey77`](https://github.com/Matvey77) |
| Private `HEAD` Timestamp (UTC) | `2026-11-19T12:17:36Z` |
| `private_git_head_sha` | `da900db7e3d1bd57ea44eeb7dd7e4271f037cdc3` |
| `private_git_tree_sha` | `bf1dce2708fe5bcc70a93d69d55e67211d8a5cdb` |
| Private Commit History | `163` commits |
| `source_structure_sha256` | `0203b5d303667ecf5584fc39d97fc119c9c36533da8f402345d13e8e44a9b6ea` |
| Automated Test Suite | `617` tests across `45` suites |

### Live Verification During Review or Technical Interview

On a live call (or under NDA repository access), the author runs:

```bash
git rev-parse da900db7e3d1bd57ea44eeb7dd7e4271f037cdc3
git rev-parse da900db7e3d1bd57ea44eeb7dd7e4271f037cdc3^{tree}
```

and optionally re-computes `source_structure_sha256` (SHA-256 of the sorted tracked source file manifest in the private repository) plus runs `npm run check && npm test` live. Matching Git commit and tree hashes cannot be forged retroactively without possessing the exact underlying repository.
