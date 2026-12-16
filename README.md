# [VIP] Tag

A [VIP-Core](https://github.com/srcdslab/sm-plugin-VIP-Core) module for Counter-Strike: Source that gives VIPs a
clan tag (scoreboard tag).

- Feature `Tag` (string, togglable from the `!vip` menu): the tag set for the player's VIP group.
- The player's own Steam group tag (`cl_clanid`) wins over the VIP tag. Without one, the VIP tag is shown.
- When the plugin is unloaded, or the VIP is removed or turned off, players get their own tag back.

## Requirements

- SourceMod 1.12 or 1.13, and see [CS:S 11345315 and SourceMod](#css-11345315-and-sourcemod) below.
- [VIP-Core](https://github.com/srcdslab/sm-plugin-VIP-Core).

## Installation

1. Download the archive for your SourceMod version (`-sm1.12` or `-sm1.13`) from the
   [releases](https://github.com/srcdslab/sm-plugin-VIP_Tag/releases) and extract it to `cstrike/`.
2. Add the feature to a group in `addons/sourcemod/data/vip/cfg/groups.ini`:

   ```
   "VIP_GROUPS"
   {
   	"vip1"
   	{
   		"Tag"	"[VIP]"
   	}
   }
   ```

3. Reload the VIP configuration (`sm_reload_vip_cfg`) or change map.

## CS:S 11345315 and SourceMod

The CS:S update of December 15, 2026 (build 11345315) changed the layout of the engine's `KeyValues`. A
SourceMod built before it reads the `KeyValues` a client sends (`OnClientCommandKeyValues`) wrongly, and on
32-bit servers the server crashes as soon as a player joins with a clan tag or changes it (`cl_clanid`):

```
#0 CKeyValuesGrowableStringTable::GetSymbolForString(char const*, bool)  sourcemod.2.css.so
#1 KeyValues::FindKey(char const*, bool)                                 sourcemod.2.css.so
#2 KeyValues::GetString(char const*, char const*)                        sourcemod.2.css.so
#3 smn_KvGetString                                                        sourcemod.2.css.so
```

VIP_Tag has to read that `KeyValues` (the `tag` key of `ClanTagChanged`) to know the player's own tag, so on
CS:S 11345315 it needs a SourceMod built against the new layout:

| SourceMod | First build with the new layout |
| --- | --- |
| 1.12 (AlliedModders) | 1.12.0.7267 |
| 1.13 (AlliedModders) | 1.13.0.7508 |
| 1.13 (srcdslab) | 1.13.0.7495-srcdslab |

Older builds, such as 1.12.0.7266 or 1.13.0.7507, crash. The reverse is also true: these builds expect the
new layout, so keep them with CS:S 11345315 or later. Other plugins that read client `KeyValues` are affected
in the same way.
