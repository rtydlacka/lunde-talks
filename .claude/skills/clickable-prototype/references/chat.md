# Reference: Chat / Conversational Interface

Conversational UI — no traditional forms, no navigation. Just message list + input. Used for assistants, FAQ bots, query tools.

## Layout

- **Container:** centered, max-width `max-w-2xl`, full height
  ```html
  <body class="bg-slate-50 min-h-screen flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-2xl h-[700px] rounded-2xl shadow-xl flex flex-col overflow-hidden border border-slate-200">
      <!-- Header / Messages / Input -->
    </div>
  </body>
  ```
- **Three vertical zones:**
  1. Header (top, fixed) — assistant name + status
  2. Message list (middle, scrollable) — takes remaining height
  3. Input bar (bottom, fixed)

## Header

```html
<header class="px-6 py-4 border-b border-slate-200 flex items-center gap-3">
  <div class="w-10 h-10 rounded-full bg-[primary] flex items-center justify-center">
    <!-- Inline SVG icon for assistant -->
  </div>
  <div>
    <div class="font-semibold">[Název asistenta]</div>
    <div class="text-xs text-emerald-600 flex items-center gap-1">
      <span class="w-2 h-2 rounded-full bg-emerald-500"></span> Online
    </div>
  </div>
</header>
```

## Message list

- Container: `flex-1 overflow-y-auto px-6 py-4 space-y-4`
- **User messages:** right-aligned, primary color background, white text, `rounded-2xl rounded-br-md`
- **Assistant messages:** left-aligned, `bg-slate-100`, dark text, `rounded-2xl rounded-bl-md`
- Max width per bubble: `max-w-[80%]`
- Optional timestamp below each message in `text-xs text-slate-400`

```html
<div class="flex justify-end">
  <div class="bg-[primary] text-white rounded-2xl rounded-br-md px-4 py-2.5 max-w-[80%]">
    [Zpráva uživatele]
  </div>
</div>

<div class="flex justify-start">
  <div class="bg-slate-100 text-slate-900 rounded-2xl rounded-bl-md px-4 py-2.5 max-w-[80%]">
    [Odpověď asistenta]
  </div>
</div>
```

## Pre-populated conversation

The prototype must include **a pre-populated conversation of 4–6 messages** that demonstrates the core use case. This is the "demo content" that sells the concept on first glance — without it, the prototype looks empty.

Example structure (in Czech):
1. Assistant: greeting + offer of help
2. User: typical request (matches a story from analysis)
3. Assistant: response with relevant info
4. User: follow-up question
5. Assistant: detailed follow-up
6. Optional: assistant offers next action

## Quick replies / suggested questions

Below the message list, above the input, show 2–3 **suggested questions** as clickable chips. These are pre-defined and, when clicked, append a new user message + canned assistant response to the conversation.

```html
<div class="px-6 py-3 border-t border-slate-200 flex gap-2 flex-wrap">
  <button class="px-3 py-1.5 rounded-full bg-slate-100 hover:bg-slate-200 text-sm"
          onclick="sendQuickReply('...')">[Návrh otázky 1]</button>
  <!-- ... -->
</div>
```

## Input bar

```html
<div class="px-4 py-3 border-t border-slate-200 flex items-center gap-2">
  <input type="text" placeholder="Napište zprávu..."
         class="flex-1 px-4 py-2.5 rounded-full bg-slate-100 focus:outline-none focus:ring-2 focus:ring-[primary]" />
  <button class="w-10 h-10 rounded-full bg-[primary] text-white flex items-center justify-center">
    <!-- Send icon -->
  </button>
</div>
```

Pressing Enter or clicking Send should add the typed message to the chat and append a generic "canned" assistant response. No real AI integration — just demonstration.

## Required interactions

1. At least one quick-reply chip works (clicks add real bubbles to the conversation)
2. Typing + Enter (or Send button) adds a user message and a canned assistant response
3. Conversation scrolls properly as it grows

## Anti-patterns specific to this form

- ❌ Traditional navigation, sidebars, tab bars (this form has none)
- ❌ Multiple "screens" — chat is **one screen**, the conversation IS the content
- ❌ Empty conversation on load (must have 4–6 pre-populated messages)
- ❌ Avatars on every message bubble (use header only, or small avatar on assistant only)
- ❌ Too-realistic canned responses pretending to be smart AI — keep them clearly templated
- ❌ Login screens, settings screens, profile screens (out of scope)
