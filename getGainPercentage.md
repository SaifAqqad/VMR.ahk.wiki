# getGainPercentage
#### Returns a bus/strip's current gain value as a scalar percentage
## Example
```ahk
    gain := voicemeeter.bus[1].getGainPercentage()
    gain := voicemeeter.strip[7].getGainPercentage()
```