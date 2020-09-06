# bus/strip arrays
#### These arrays are used to access [bus/strip methods]() to retrieve and change their parameters.

```ahk
    voicemeeter.bus[1]
    voicemeeter.strip[4]
```
## Remarks
The length of each array is determined by your Voicemeeter version (VM, VM Banana or VM Potato).
<details><summary><b>Voicemeeter (v1)</b></summary>

#### Voicemeeter (v1) has 2 output buses and 3 input strips

![](./vm.png)
###### from left to right: ` strip[1] | strip[2] | strip[3] | bus[1] | bus[2]` where `strip[1]` and`strip[2]` are physical (hardware) strips and both `bus[1]` and `bus[2]` are physical buses

</details>

<details><summary><b>Voicemeeter Banana (v2)</b></summary>

#### Voicemeeter Banana (v2) has 5 output buses and 5 input strips

![](./banana.png)
###### from left to right: ` strip[1] | strip[2] | strip[3] | strip[4] | strip[5] | bus[1] | bus[2] | bus[3] | bus[4] | bus[5] ` where `strip[1-3]` are physical (hardware) strips and `bus[1-3]` are physical buses

</details>

<details><summary><b>Voicemeeter Potato (v3)</b></summary>

#### Voicemeeter Potato (v3) has 8 output buses and 8 input strips

![](./potato.jpg)
###### from left to right: ` strip[1] | strip[2] | strip[3] | strip[4] | strip[5] | strip[6] | strip[7] | strip[8] | bus[1] | bus[2] | bus[3] | bus[4] | bus[5] | bus[6] | bus[7] | bus[8] ` where `strip[1-5]` are physical (hardware) strips and `bus[1-5]` are physical buses

</details>