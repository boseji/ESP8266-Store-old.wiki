# STM8S Related data and tool-chain

This page is dedicated to helping people with getting started on STM8S development. We found that this is the cheapest process to go with **ESP8266** to enable external control functions that can't be done internally.

## Documents

#### Datasheets

[STM8S003/5][1]

[STM8S105][2]

#### Errata

[STM8S Errata][3]

#### Reference Manuals

[STM8S Reference Manual][4]

[STM8S Software Programmers Manual][5]

[STM8S Flash Programmers Guide][6]


## Debugger - Programmer

This section includes the info about the Programmer used for STM8S microcontroller. In general all ST devices be it *STM32* or *STM8S* they can be programmed using [**ST-Link/V2**][7] Programmer/Debugger.

Good this is that the [**ST-Link/V2**][7] is not just a programmer but its a full fledged debugger as well.

In most of the [*Neucleo* boards][8] or [*STM8S* Development board][9] this **ST-Link/V2** can be found included freely.

[Driver for ST-Link/V2 (Windows)][10]

[ST-Link/V2 Firmware Upgrade][11]

[ST-Link/V2 Config Utility][12]

## Software Libraries

STM8S has some great support from standard libraries point of view. And most code can be written in C.

[Standard Peripheral Libraries][13]

[Software Examples Optimized for STM8S][14]

## Development Software and IDE

[ST Visual Program][15] - Powerful manual configuration and programming tool with advanced features

[ST Visual Develop][16] - Development IDE for STM8S, provides integration with compilers and debugging support with **ST-Link/V2**

## Compiler Tool-chain

As mentioned earlier the programming for STM8S can be done via C. There is good free C compiler available from [**Cosmic**][17]. This compiler is ***free*** up to **32Kb of STM8S Code** which is enough for most applications and ICs. 

One needs to [*signup* at **Cosmic** website][18] to get the download link.

Once the compiler software is installed it would provide an License info to be saved into the PC. 

After saving the License info one needs to send an email to ***stm8_Free at cosmic.fr*** to get the ***Free license file*** that would enable the **Cosmic** compiler to compiler up to **32Kb of STM8S Code**.

  [1]: http://www.st.com/st-web-ui/static/active/en/resource/technical/document/datasheet/DM00024550.pdf
  [2]: http://www.st.com/st-web-ui/static/active/en/resource/technical/document/datasheet/CD00200092.pdf
  [3]: http://www.st.com/st-web-ui/static/active/en/resource/technical/document/errata_sheet/CD00270741.pdf
  [4]: http://www.st.com/st-web-ui/static/active/en/resource/technical/document/reference_manual/CD00190271.pdf
  [5]: http://www.st.com/st-web-ui/static/active/en/resource/technical/document/programming_manual/CD00161709.pdf
  [6]: http://www.st.com/st-web-ui/static/active/en/resource/technical/document/programming_manual/CD00191343.pdf
  [7]: http://www.st.com/web/en/catalog/tools/PF251168
  [8]: https://developer.mbed.org/platforms/?tvend=10
  [9]: http://www.st.com/web/en/catalog/tools/PF247087
  [10]: http://www.st.com/web/en/catalog/tools/PF260219
  [11]: http://www.st.com/web/en/catalog/tools/PF258194
  [12]: http://www.st.com/web/en/catalog/tools/PF258168
  [13]: http://www.st.com/web/en/catalog/tools/PF258009
  [14]: http://www.st.com/web/en/catalog/tools/PF257966
  [15]: http://www.st.com/web/en/catalog/tools/PF210568
  [16]: http://www.st.com/web/en/catalog/tools/PF210567
  [17]: http://www.cosmic-software.com/
  [18]: http://www.cosmicsoftware.com/download_stm8_32k.php
