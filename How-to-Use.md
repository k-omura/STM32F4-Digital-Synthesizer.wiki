Describes writing and wiring for controller developers.  
For the control method, refer to the [SPI data table](https://github.com/k-omura/Open-Digital-Synthesizer/wiki/SPI-Data-table), etc.  

## 1. Download binary file and write to board
- Download the latest version from [here](https://github.com/k-omura/Open-Digital-Synthesizer/releases).  
- Write binaries to the STM32F407VET6 board using [STM32CubeProg](https://www.st.com/ja/development-tools/stm32cubeprog.html) or [stm32flash](https://sourceforge.net/p/stm32flash/wiki/Home/).  
- Recommended to write from STM32CubeProg via USB port.  

## 2. Connect LCD, your controller and audio amp. to STM32F407 board
- Connection location
![pin setting](https://github.com/k-omura/Open-Digital-Synthesizer/blob/main/image/pin_setting2.png "pin setting")