**Miscellaneous**

* 📂 [Voice FX Stack](Lua-API#voice-fx-stack)
* 🔊 [Immediate Mode FX](Immediate-Mode-FX)

**Available FX**

* 📻 [`Radio`](Available-FX#-radio)
* 📞 [`Phone`](Available-FX#-phone)
* 🌌 [`Stormtrooper`](Available-FX#-stormtrooper)
* ☢ [`Combine`](Available-FX#-combine)
* 📣 [`PASystem`](Available-FX#-pasystem-and-pasystemloud)
* 🤫 [`Muffled`](Available-FX#-muffled)
* 😷 [`Masked`](Available-FX#-masked)
* ⚙️ [`Custom Voice FX`](Custom-Voice-FX)

**Lua API**

![Server Side][sv] [`VoiceBox.FX.SetRadioStaticEnabled(enabled: bool)`](Lua-API#voiceboxfxsetradiostaticenabledenabled-bool)

![Server Side][sv] [`VoiceBox.FX.IsValidVoiceFX(fx: string) -> bool`](Lua-API#voiceboxfxisvalidvoicefxfx-string---bool)

![Server Side][sv] [`PLAYER:AddVoiceFX(fx: string)`](Lua-API#playeraddvoicefxfx-string)

![Server Side][sv] [`PLAYER:RemoveVoiceFX(fx: string) -> bool`](Lua-API#playerremovevoicefxfx-string---bool)

![Server Side][sv] [`PLAYER:ClearVoiceFX()`](Lua-API#playerclearvoicefx)

![Server Side][sv] [`PLAYER:GetVoiceFX() -> table { string, .. }`](Lua-API#playergetvoicefx---table--string--)

![Server Side][sv] [`PLAYER:GetActiveVoiceFX() -> string | nil`](Lua-API#playergetactivevoicefx---string--nil)

![Server Side][sv] [`PLAYER:HasVoiceFX(fx: string) -> bool`](Lua-API#playerhasvoicefxfx-string---bool)

![Server Side][sv] [`PLAYER:SetVoiceFXDisabled(disabled: bool)`](Lua-API#playersetvoicefxdisableddisabled-bool)

![Server Side][sv] [`PLAYER:GetVoiceFXDisabled() -> bool`](Lua-API#playergetvoicefxdisabled---bool)

[sv]: https://i.imgur.com/ms7VOvb.png "Server Side"