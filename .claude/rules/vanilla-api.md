---
paths:
  - "gamedata/**/*.script"
  - "gamedata/**/*.ltx"
  - "gamedata/**/*.xml"
---

# The vanilla API is the contract

Support everything vanilla accepts, require nothing vanilla doesn't, even if no one uses it.

- **Wrapping a vanilla feature:** handle every parameter, optional key and argument it accepts. A
  reskinned `sr_timer` handles any `timer_id`, not just the default.
- **Reading vanilla data:** a key is optional unless a vanilla script fails without it. Read it with
  vanilla's own fallback (`ini:r_string_ex(section, "timer_id") or "hud_timer"`).

Decide what is optional from how `$VANILLA_GAMEDATA_DIR\scripts` (or the engine, for engine-read
keys) consumes it, not from how configs happen to use it. If full support costs UX, performance or
coupling, raise it before building instead of dropping the option.
