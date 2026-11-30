# Roleplay Chat

Private, mobile-only character chat app. Expo + TypeScript + SQLite (Drizzle), streaming
directly to the DeepSeek API. No backend, no accounts, no caps.

Spec source of truth: `docs/design-v2.md` (uploaded design document v2).

## Status

Phase 0 — foundations. Nothing built yet.

## Non-negotiables

- **No limits.** No message caps, no daily gates. The only ceiling is the API balance.
- **Local first.** Everything lives in one SQLite file on the device. The only network call is
  the model API.
- **The key stays on the device.** `expo-secure-store`, never in code, never in git.

## Architecture

```
[Expo app on the phone]
   ├─ SQLite (chats, characters, messages, settings)  ← source of truth
   ├─ Secure storage (API key)
   └─ HTTPS ──► DeepSeek API (streaming)
```

No server. Trade-off accepted: the key lives on the device.

## Stack

| Need | Choice |
| --- | --- |
| Framework | Expo SDK + TypeScript + Expo Router |
| Database | expo-sqlite + Drizzle ORM (versioned migrations) |
| Key | expo-secure-store |
| State | Zustand (UI only) |
| Lists | FlashList / inverted FlatList |
| Animation | react-native-reanimated |
| Tests | Jest (parser + prompt builder) |

## Build order

Phase 0 foundations → Phase 1 MVP (parser first) → Phase 2 chat feel → Phase 3 memory →
Phase 4 polish → Phase 5 optional.

## Known gaps in the v2 spec

Tracked here so they don't get lost; see `docs/decisions.md`.

1. Summaries and `summarized_until_message_id` are per chat, but history is per branch.
   Branching corrupts the summary. Needs per-branch memory.
2. Editing a user message in place leaves its existing children answering stale text.
3. Failure path when the summary call fails and history is only slightly over budget.
4. `chars/4` underestimates French by ~15%.
5. Reasoning-model output can leak or burn the token budget.

## Development

```bash
npm install
npx expo start
```

The API key is entered in Settings on the device and stored in the secure keystore.
