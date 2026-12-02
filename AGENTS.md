# Cursor Crosshair development

The addon owns a single Lua file, `CursorCrosshair.lua`. Run StyLua 2.5.2,
Selene 0.31.0, and Lua 5.1.5 from the repository root.

Format with `stylua --verify .`. Use four spaces, LF line endings, and an
80-column wrapping guide. Group related statements and separate multiline
blocks from neighboring statements at the same scope with a blank line.
Keep nonempty functions, loops, and multi-branch conditionals multiline.
A short single-branch conditional may fit on one line.

Keep `wow.yml` limited to the WoW globals the addon uses. Verify additions
against the matching local Blizzard code export.

Run these checks after changing Lua.

```powershell
stylua --check .
selene .
luac -p CursorCrosshair.lua
git diff --check
```
