[[Nucleo+Emblocks]6. FW 작성 - 1. 시스템 클럭 설정 [출처] [Nucleo+Emblocks]6. FW 작성 - 1. 시스템 클럭 설정 (오픈소스 소프트웨어 & 하드웨어: 로봇 기술 공유 카페 (오로카)) |작성자 GroundZero]( http://cafe.naver.com/openrt/8840)

Table 15. RCC Register map and reset values
![RCC Register map and reset values](https://DL.dropbox.com/s/vxlljapci57ta4j/RCC%20Register%20map%20and%20reset%20values.JPG?dl=0)

### 6.3 RCC registers
   Refer to Section 1.1 on page 32 for a list of abbreviations used in register descriptions.

#### 6.3.1 Clock control register(RCC_CR)

* Address offset: 0x00
* Reset value: 0x0000 XX83 where X is undefined.
* Access: no wait state, word, half-word and byte access

![Clock control register](https://dl.dropbox.com/s/vnjcwhe1wvhx5ns/Clock%20control%20register.JPG?dl=0)

|  |  |
|------------------|------------------------------------------------------|
|Bits 31:26  | Reserved, always read as 0. |
|Bit 25      |PLLRDY: PLL clock ready flag|
|            |Set by hardware to indicate that the PLL is locked|
|            |PLL Clock 사용 준비가 않되었을 경우 0, 사용 준비 완료일 경우 1의 값을 가진다.|
|                  |0: PLL unlocked|
|                  |1: PLL locked         |
|Bit 24            |PLLON: PLL enable            |
|                  |Set and cleared by software to enable PLL.            |
|                  |Cleared by hardware when entering Stop or Standby mode. This bit can not be reset if the|
|                  |PLL clock is used as system clock or is selected to become the system clock.            |
|                  |이비트가 0이면 PLL 비활성화 1이면 활성화된다. |
|                  |0: PLL OFF            |
|                  |1: PLL ON            |
|Bits 23:20        |Reserved, always read as 0.|
|Bit 19            |CSSON: Clock security system enable|
|                  |Set and cleared by software to enable the clock security system. When CSSON is set, the|
|                  |clock detector is enabled by hardware when the HSE oscillator is ready, and disabled by|
|                  |hardware if an HSE clock failure is detected.|
|                  |0: Clock detector OFF|
|                  |1: Clock detector ON (Clock detector ON if the HSE oscillator is ready , OFF if not).|
|Bit 18            |HSEBYP: External high-speed clock bypass|
|                  |Set and cleared by software to bypass the oscillator with an external clock. The external|
|                  |clock must be enabled with the HSEON bit set, to be used by the device. The HSEBYP bit |
|                  |can be written only if the HSE oscillator is disabled.|
|                  |0: HSE oscillator not bypassed|
|                  |1: HSE oscillator oscillator bypassed with external clock|
|Bit 17            |HSERDY: External high-speed clock ready flag|
|                  |Set by hardware to indicate that the HSE oscillator is stable. This bit needs 6 cycles of the|
|                  |HSE oscillator clock to go to zero after HSEON is reset.|
|                  |0: HSE oscillator not ready|
|                  |1: HSE oscillator ready|
|Bit 16            |HSEON: External high-speed clock enable|
|                  |Set and cleared by software.|
|                  |Cleared by hardware to stop the HSE oscillator when entering in Stop or Standby mode. |
|                  |0: HSE oscillator OFF |
|                  |1: HSE oscillator ON |
|Bits 15:8         |HSICAL[7:0]: Internal high-speed clock calibration |
|                  |These bits are initialized automatically at startup.  |
|Bits 7:3          |HSITRIM[4:0]: Internal high-speed clock trimming |
|                  |These bits provide an additional user-programmable trimming value that is added to the |
|                  |HSICAL[7:0] bits. It can be programmed to adjust to variations in voltage and temperature  |
|                  |that influence the frequency of the internal HSI RC. |
|                  |The default value is 16, which, when added to the HSICAL value, should trim the HSI to 8 |
|                  |MHz ± 1%. The trimming step (Fhsitrim) is around 40 kHz between two consecutive HSICAL |
|                  |steps |
|Bit 2             |Reserved, always read as 0. |
|Bit 1             |HSIRDY: Internal high-speed clock ready flag |
|            |Set by hardware to indicate that internal 8 MHz RC oscillator is stable. After the HSION bit is  |
|                  |cleared, HSIRDY goes low after 6 internal 8 MHz RC oscillator clock cycles. |
|                  |0: internal 8 MHz RC oscillator not ready |
|                  |1: internal 8 MHz RC oscillator ready |
|Bit 0             |HSION: Internal high-speed clock enable|
|                  |Set and cleared by software. |
|                  |Set by hardware to force the internal 8 MHz RC oscillator ON when leaving Stop or Standby|
|                  |mode or in case of failure of the HSE oscillator used directly or indirectly as system clock.|
|              |This bit cannot be reset if the internal 8 MHz RC is used directly or indirectly as system clock |
|              |or is selected to become the system clock. |
|              |0: internal 8 MHz RC oscillator OFF |
|              |1: internal 8 MHz RC oscillator ON |

