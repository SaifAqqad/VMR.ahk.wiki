## Getting Started
1.  To use `VMR` in your script, include it using `#Include VMR.ahk` or copy it to a library folder and use `#Include <VMR>`

2.  create an object of the VMR class:
     ```ahk
        voicemeeter := new VMR() ; you can optionally pass the path for voicemeeter's folder -> new VMR(path)
     ```
3.  call the `login()` method:
    ```ahk
        voicemeeter.login()
    ```
4. The `VMR` object will have two arrays, `bus` and `strip`, The [length of each array]() is determined by your Voicemeeter version (VM, VM Banana or VM Potato) .
    
    You can use the [bus/strip methods]() through these arrays:
    ```ahk
        voicemeeter.bus[1].setMute(True)
    ```
