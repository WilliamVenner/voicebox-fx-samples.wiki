# Realms

All of VoiceBox FX's Lua API is entirely serverside. You cannot call these functions from the client.

# Voice FX Stack

The Voice FX stack is an internal stack maintained by VoiceBox FX that allows for voice FX to dynamically stack on top of each other. This prevents addons from overriding each other's voice FX, provided they call the functions correctly.

**Do not be mislead by the name**, VoiceBox FX does not actually merge voice FX. The voice FX at the top of the stack (or the end of the list, in layman's terms) is chosen as the active voice FX. You can get a player's active voice FX with [`PLAYER:GetActiveVoiceFX`](#PLAYER-GetActiveVoiceFX) and a list of the voice FX in the stack using [`PLAYER:GetVoiceFX`](#PLAYER-GetVoiceFX).

# Functions

## `VoiceBox.FX.SetRadioStaticEnabled(enabled: bool)`

Sets whether the radio voice FX should generate static noise or not. If your addon already supplies this and you want to turn VoiceBox FX's off, use this function.

Radio static is on by default.

## `VoiceBox.FX.IsValidVoiceFX(fx: string) -> bool`

Returns whether the supplied voice FX is a valid voice FX or not.

For a full list of voice FX [click here](Available-FX).

# Methods

## `PLAYER:AddVoiceFX(fx: string)`

Adds the specified voice FX to the player's [voice FX stack](#Voice-FX-Stack).

For a full list of voice FX [click here](Available-FX).