# setGain
#### set a bus/strip's gain to a specific dB value 
## Parameters
`gain` : gain value in dB (range between -60.0 and 12.0)
## Example
```ahk
    voicemeeter.bus[1].setGain(12)
    voicemeeter.strip[2].setGain(2.4)
```