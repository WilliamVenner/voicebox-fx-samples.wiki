# Stack

# Functions

## `VoiceBox.FX.SetRadioStaticEnabled`

`VoiceBox.FX.SetRadioStaticEnabled(enabled: bool)`

Sets whether the radio voice FX should generate static noise or not. If your addon already supplies this and you want to turn VoiceBox FX's off, use this function.

Radio static is on by default.

## `VoiceBox.FX.IsValidVoiceFX`

`VoiceBox.FX.IsValidVoiceFX(fx: string) -> bool`

Returns whether the supplied voice FX is a valid voice FX or not.

For a full list of voice FX [click here](Available-FX).

# Methods

## `PLAYER:AddVoiceFX`

`PLAYER:AddVoiceFX(fx: string)`

Adds the specified voice FX to the player's voice FX stack.

For a full list of voice FX [click here](Available-FX).