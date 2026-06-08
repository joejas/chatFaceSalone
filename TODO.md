# TODO - Fix repo errors/lint

## Lint errors to fix (from `npm run lint`)

### 1) Remove `require()` from tailwind config
- File: `tailwind.config.ts`
- Error: `@typescript-eslint/no-require-imports`

### 2) Remove `any` and `no-empty` blocks
Fix `@typescript-eslint/no-explicit-any` and `no-empty` in:
- `src/hooks/usePresence.ts`
- `src/hooks/useWebRTCCall.ts`
- `src/pages/AuthPage.tsx`
- `src/components/ChatWindow.tsx`
- `src/components/ConversationList.tsx`
- `src/components/DirectChatWindow.tsx`
- `src/components/IncomingCallListener.tsx`
- `src/components/RoomsTab.tsx`
- `src/components/SettingsPage.tsx`

### 3) Fix `@typescript-eslint/no-empty-object-type` in UI components
- `src/components/ui/command.tsx`
- `src/components/ui/textarea.tsx`

## 4) Optional: warnings cleanup (react-hooks/exhaustive-deps, react-refresh)
- Don’t block build, but can tidy later.

