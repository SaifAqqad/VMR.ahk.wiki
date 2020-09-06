## Getting Started
1.  To use `VMR` in your script, include it using `#Include VMR.ahk` or copy it to a [library folder](https://www.autohotkey.com/docs/Functions.htm#lib) and use `#Include <VMR>`

2.  create an object of the VMR class:
     ```ahk
        voicemeeter := new VMR() ; you can optionally pass the path for voicemeeter's folder -> new VMR(path)
     ```
3.  call the `login()` method:
    ```ahk
        voicemeeter.login()
    ```
4. The `VMR` object will have two arrays, `bus` and `strip`, The length of each array is determined by your Voicemeeter version (VM, VM Banana or VM Potato), [more info here](./bus_strip_arrays.md/#Remarks).
    
    You can use the [bus/strip methods](#bus%2Fstrip%20methods) through these arrays:
    ```ahk
        voicemeeter.bus[1].setMute(True)
    ```
## VMR Object
* [bus/strip arrays](./bus_strip_arrays.md)
* [login](./login.md)
* [restart](./restart.md)
* [getType](./getType.md)
## bus/strip methods
* Gain methods
    * [setGain](./setGain.md)
    * [getGain](./getGain.md)
    * [getGainPercentage](./getGainPercentage.md)
    * [incGain](./incGain.md)
    * [decGain](./decGain.md)
* Mute methods
    * [setMute](./setMute.md)
    * [getMute](./getMute.md)
    * [toggleMute](./toggleMute.md)
* Device methods
    * [setDevice](./setDevice.md)
    * [getDevice](./getDevice.md)
* Generic parameter methods
    * [setParameter](./setParameter.md)
    * [getParameter](./getParameter.md)