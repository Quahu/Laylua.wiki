## Terminology
- Lua refers to the programming language.
- `Lua` refers to the `Laylua.Lua` type.
- Lua interactions rely on the usage of a Lua state. In Laylua, the following types all represent a Lua state:
  - `Laylua.Lua` represents the high-level state and encompasses the low-level state.
  - `Laylua.Moon.LuaState` represents the low-level state.
  - `Laylua.Moon.lua_State` passed using a pointer is required by every Lua C API method

  Throughout this wiki, the term "Lua state" will generally refer to `Laylua.Lua`, unless specified otherwise.