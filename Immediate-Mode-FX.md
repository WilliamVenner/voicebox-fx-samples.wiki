"Immediate Mode FX" describes voice FX that is set during a [`PlayerCanHearPlayersVoice`](https://wiki.facepunch.com/gmod/GM:PlayerCanHearPlayersVoice) hook. It is intended for situations where it is unknown when a player starts or stops talking, or when only a subset of players should be able to hear the effect.

This type of voice FX is used by the Radio and Phone voice FX (and maybe more if I forgot to update this page) and allows for radio and phone scripts to easily integrate VoiceBox FX. Players nearby people speaking into a radio or phone will hear the player's normal, unmodified voice, whilst players on the other end of the radio or phone will hear the voice effect!

Each Immediate Mode FX has a function called `VoiceBox.FX.Is<FXName>Comm()` which activates this behaviour. You don't need to worry about the arguments of this function, you just need to know where to put it.

Copy the example below exactly, only change the logic to match your script's logic.

```lua
-- Your original PlayerCanHearPlayersVoice hook
local function canHear(listener, speaker)
    if listener.RadioFrequency == speaker.RadioFrequency then
        return true
    end
end
hook.Add("PlayerCanHearPlayersVoice", "YourRadioScriptName", canHear)

-- This hook will be activated when/if VoiceBox FX loads
local function voiceboxCanHear(listener, speaker)
    if listener.RadioFrequency == speaker.RadioFrequency then
        VoiceBox.FX.IsRadioComm(listener:EntIndex(), speaker:EntIndex(), not VoiceBox.FX.__PlayerCanHearPlayersVoice(listener, speaker))
        return true
    end

    VoiceBox.FX.IsRadioComm(listener:EntIndex(), speaker:EntIndex(), false) -- Always tell VoiceBox FX that this isn't a radio communication if it isn't otherwise weird things will happen.
end

if VoiceBox and VoiceBox.FX then
    hook.Add("PlayerCanHearPlayersVoice", "YourRadioScriptName", voiceboxCanHear)
else
    hook.Add("VoiceBox.FX", "YourRadioScriptName", function()
        VoiceBox.FX.SetRadioStaticEnabled(true or false) -- You can enable or disable VoiceBox FX's radio static with this if your radio script adds its own
        hook.Add("PlayerCanHearPlayersVoice", "YourRadioScriptName", voiceboxCanHear)
    end)
end
```