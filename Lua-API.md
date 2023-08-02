# 👨‍💻 Realms

All of VoiceBox FX's Lua API is entirely serverside. You cannot call these functions from the client.

# 📂 Voice FX Stack

The Voice FX stack is an internal stack maintained by VoiceBox FX that allows for voice FX to dynamically stack on top of each other. This prevents addons from overriding each other's voice FX, provided they call the functions correctly.

**Do not be mislead by the name**, VoiceBox FX does not actually merge voice FX. The voice FX at the top of the stack (or the end of the list, in layman's terms) is chosen as the active voice FX. You can get a player's active voice FX with [`PLAYER:GetActiveVoiceFX`](#playergetactivevoicefx---string--nil) and a list of the voice FX in the stack using [`PLAYER:GetVoiceFX`](#playergetvoicefx---table--string--).

# 📌 Functions

## `VoiceBox.FX.SetRadioStaticEnabled(enabled: bool)`

Sets whether the radio voice FX should generate static noise or not. If your addon already supplies this and you want to turn VoiceBox FX's off, use this function.

Radio static is on by default.

## `VoiceBox.FX.IsValidVoiceFX(fx: string) -> bool`

Returns whether the supplied voice FX is a valid voice FX or not.

For a full list of voice FX [click here](Available-FX).

# 🕴 Methods

## `PLAYER:AddVoiceFX(fx: string)`

Adds the specified voice FX to the player's [voice FX stack](#Voice-FX-Stack).

For a full list of voice FX [click here](Available-FX).

## `PLAYER:RemoveVoiceFX(fx: string) -> bool`

Removes the specified voice FX from the player's [voice FX stack](#Voice-FX-Stack).

The last of this voice FX in the stack will be removed. If the voice FX is in the stack multiple times it will only remove one.

Returns whether the voice FX was in the stack or not (and was removed.)

## `PLAYER:ClearVoiceFX()`

Clears the player's [voice FX stack](#Voice-FX-Stack).

This is potentially dangerous as it could mess up the logic of other addons. Use with caution, if that's a concern for you.

## `PLAYER:GetVoiceFX() -> table { string, .. }`

Returns a list representing the player's [voice FX stack](#Voice-FX-Stack).

The voice FX at the end of the list is the currently active voice FX.

Modifying the table will have no effect.

## `PLAYER:GetActiveVoiceFX() -> string | nil`

Returns the currently active voice FX of a player or `nil`. I.e., the voice FX at the top of the stack.

For a full list of voice FX [click here](Available-FX).

## `PLAYER:HasVoiceFX(fx: string) -> bool`

Returns whether this player has the specified voice FX in their [voice FX stack](#Voice-FX-Stack).

**This does NOT necessarily mean that the specified voice FX is actually active. See [`PLAYER:GetActiveVoiceFX`](#playergetactivevoicefx---string--nil)!**

For a full list of voice FX [click here](Available-FX).

## `PLAYER:SetVoiceFXDisabled(disabled: bool)`

Sets whether voice FX should be disabled for this player.

Use this when you want to temporarily make a player speak normally, but not affect their voice FX stack.

## `PLAYER:GetVoiceFXDisabled() -> bool`

Returns whether voice FX has been disabled on this player.