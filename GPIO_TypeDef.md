#### 7.2.1 Port configuration register low(GPIOx_CRL)(x=A...G)

    typedef struct
    {
      __IO uint32_t CRL;
      __IO uint32_t CRH;
      __IO uint32_t IDR;
      __IO uint32_t ODR;
      __IO uint32_t BSRR;
      __IO uint32_t BRR;
      __IO uint32_t LCKR;
    } GPIO_TypeDef;

[[참고 자료]]  stm32F100XX reference_manual

### List of abbreviations for registers
####The following abbreviations are used in register descriptions:

read/write (rw) Software can read and write to these bits.

read-only (r) Software can only read these bits.

write-only (w) Software can only write to this bit. Reading the bit returns the reset
value.

read/clear (rc_w1) Software can read as well as clear this bit by writing 1. Writing ‘0’ has
no effect on the bit value.

read/clear (rc_w0) Software can read as well as clear this bit by writing 0. Writing ‘1’ has
no effect on the bit value.

read/clear by read
(rc_r)
Software can read this bit. Reading this bit automatically clears it to ‘0’.

Writing ‘0’ has no effect on the bit value.

read/set (rs) Software can read as well as set this bit. Writing ‘0’ has no effect on the
bit value.

read-only write
trigger (rt_w)
Software can read this bit. Writing ‘0’ or ‘1’ triggers an event but has no
effect on the bit value.

toggle (t) Software can only toggle this bit by writing ‘1’. Writing ‘0’ has no effect.
Reserved (Res.) Reserved bit, must be kept at reset value.

![GPIO register map and reset values](https://DL.dropbox.com/s/rse12riri5sgpws/GPIO%20register%20map%20and%20reset%20values.JPG?dl=0)

### 7.2 GPIO 레지스터 
   
#### 7.2.1 Port configuration register low(GPIOx_CRL)(x=A...G)
   * Address offset : 0x00
   * Reset value : 0x4444 4444(0100 0100 0100 0100 0100 0100 0100 0100) 모두 Floating input 모드로 셋팅

![Port configuration register low](https://DL.dropbox.com/s/3qjuhxx2dx95o71/Port%20configuretion%20register%20low.JPG?dl=0)

|  |  |
|------------------|------------------------------------------------------|
|bits 31:30,27:26, |CNFy[1:0]: Port x configuration bits (y= 0 .. 7) |
|22:23,19:18,15:14,|These bits are written by software to configure the corresponding I/O port|
|11:10,7:6,3:2     |Refer to Table 16: Port bit configuration table on page 101.|
|                  |In input mode (MODE[1:0]=00):|
|                  |00: Analog mode           |
|                  |01: Floating input (reset state)            |
|                  |10: Input with pull-up / pull-down            |
|                  |11: Reserved            |
|                  |In output mode (MODE[1:0] > 00):            |
|                  |00: General purpose output push-pull            |
|                  |01: General purpose output Open-drain            |
|                  |10: Alternate function output Push-pull|
|                  |11: Alternate function output Open-drain|
|Bits 29:28, 25:24,|MODEy[1:0]: Port x mode bits (y= 0 .. 7)|
|21:20, 17:16, 13:12,|These bits are written by software to configure the corresponding I/O port.|
|9:8, 5:4, 1:0,|Refer to Table 16: Port bit configuration table on page 101|
|                  |00: Input mode (reset state)|
|                  |01: Output mode, max speed 10 MHz|
|                  |10: Output mode, max speed 2 MHz.|
|                  |11: Output mode, max speed 50 MHz|


#### 7.2.2 Port configuration register high (GPIOx_CRH) (x=A..G)
   * Address offset: 0x04
   * Reset value: 0x4444 4444(0100 0100 0100 0100 0100 0100 0100 0100) 모두 Floating input 모드로 셋팅

![Port input data register high](https://DL.dropbox.com/s/97a97hla4e2qbdf/Port%20configuration%20register%20high.JPG?dl=0)

|  |  |
|------------------|------------------------------------------------------|
|bits 31:30,27:26, |CNFy[1:0]: Port x configuration bits (y= 8 .. 15) |
|22:23,19:18,15:14,|These bits are written by software to configure the corresponding I/O port|
|11:10,7:6,3:2     |Refer to Table 16: Port bit configuration table on page 101.|
|                  |In input mode (MODE[1:0]=00):|
|                  |00: Analog mode           |
|                  |01: Floating input (reset state)            |
|                  |10: Input with pull-up / pull-down            |
|                  |11: Reserved            |
|                  |In output mode (MODE[1:0] > 00):            |
|                  |00: General purpose output push-pull            |
|                  |01: General purpose output Open-drain            |
|                  |10: Alternate function output Push-pull|
|                  |11: Alternate function output Open-drain|
|Bits 29:28, 25:24,|MODEy[1:0]: Port x mode bits (y= 8 .. 15)|
|21:20, 17:16, 13:12,|These bits are written by software to configure the corresponding I/O port.|
|9:8, 5:4, 1:0,|Refer to Table 16: Port bit configuration table on page 101|
|                  |00: Input mode (reset state)|
|                  |01: Output mode, max speed 10 MHz|
|                  |10: Output mode, max speed 2 MHz.|
|                  |11: Output mode, max speed 50 MHz|

#### 7.2.3 Port input data register (GPIOx_IDR) (x=A..G)
   * Address offset: 0x08h
   * Reset value: 0x0000 XXXX

![Port input data register](https://DL.dropbox.com/s/jtf5ba1snok6b42/Port%20input%20data%20register.JPG?dl=0)

|  |  |
|------------------|------------------------------------------------------|
|bits 31:16        |Reserved, must be kept at reset value |
|Bits 15:0         |IDRy[15:0]: Port input data (y= 0 .. 15)|
|                  |These bits are read only and can be accessed in Word mode only. |
|                  |읽기 전용 레지스터 bit 별로 읽는건 불가능하고 통째로 읽어야 한다. |
|                  |They contain the input value of the corresponding I/O port.|
|                  |GPIO에 High(3.3V)가 들어요면 1로 Low(GND)가 들어오면 0이 들어있다. |

#### 7.2.4 Port output data register(GPIOx_ODR) (x=A..G)

   * Address offset: 0x0C
   * Reset value: 0x0000 0000(출력은 모두  LOW가 기본값)

![Port output data register](https://DL.dropbox.com/s/7qtfytetdi07d6z/Port%20output%20data%20register.JPG?dl=0)

|  |  |
|------------------|------------------------------------------------------|
|bits 31:16        |Reserved, must be kept at reset value |
|Bits 15:0         |ODRy[15:0]: Port input data (y= 0 .. 15)|
|                  |These bits can be read and written by software and can be accessed in Word mode only. |
|                  |읽기 쓰기 가능한 레지스터 bit 별로 읽는건 불가능하고 통째로 읽고 써야 한다. |
|                  |Note: For atomic bit set/reset, the ODR bits can be individually set and cleared by writing |
|                  |to the GPIOx_BSRR register (x = A .. E).|
|                  |??????????????????????????????????????????????????? |

#### 7.2.5 Port bit set/reset register(GPIOx_BSRR) (x=A..G)
   * Address offset: 0x10
   * Reset value: 0x0000 0000 (ODR의 값을 따른다)

![Port bit set_reset register](https://DL.dropbox.com/s/0zmuyarq6i6qi2h/Port%20bit%20set_reset%20register.JPG?dl=0)

|  |  |
|------------------|------------------------------------------------------|
|bits 31:16        |BRy: Port x Reset bit y (y= 0 .. 15)|
|                  |These bits are write-only and can be accessed in Word mode only|
|                  |쓰기만 가능한 레지스터 bit 별로 읽는건 불가능하고 통째로 읽고 써야 한다. |
|                  |0: No action on the corresponding ODRx bit|
|                  | ODRx bit을 따른다.| 
|                  |1: Reset the corresponding ODRx bit|
|                  | ODRx bit을 리셋한다. (low로 바꾼다) |
|                  |Note: If both BSx and BRx are set, BSx has priority.|
|Bits 15:0         |BSy: Port x Set bit y (y= 0 .. 15)|
|                  |These bits are write-only and can be accessed in Word mode only.  |
|                  |쓰기만 가능한 레지스터 bit 별로 읽는건 불가능하고 통째로 읽고 써야 한다. |
|                  |0: No action on the corresponding ODRx bit |
|                  | ODRx bit을 따른다. |
|                  |1: Set the corresponding ODRx bit|
|                  | ODRx bit을 셋한다. (High로 바꾼다) |

#### 7.2.6 Port bit reset register(GPIOx_BRR) (x=A..G)
   * Address offset: 0x14
   * Reset value: 0x0000 0000

[https://DL.dropbox.com/s/is7imknffye7osi/Port%20bit%20reset%20register.JPG?dl=0](Port bit reset register)

|  |  |
|------------------|------------------------------------------------------|
|bits 31:16        |Reserved|
|Bits 15:0         |BRy: Port x Reset bit y (y= 0 .. 15)|
|                  |These bits are write-only and can be accessed in Word mode only.  |
|                  |쓰기만 가능한 레지스터 bit 별로 읽는건 불가능하고 통째로 읽고 써야 한다. |
|                  |0: No action on the corresponding ODRx bit|
|                  |ODRx bit을 따른다.|
|                  |1: Reset the corresponding ODRx bit|
|                  |ODRx bit을 리셋한다. (low로 바꾼다)|

#### 7.2.7 Port configuration lock register (GPIOx_LCKR) (x=A..G)
   * This register is used to lock the configuration of the port bits when a correct write sequence
is applied to bit 16 (LCKK). The value of bits [15:0] is used to lock the configuration of the
GPIO. During the write sequence, the value of LCKR[15:0] must not change. When the
LOCK sequence has been applied on a port bit it is no longer possible to modify the value of
the port bit until the next reset.
   * Each lock bit freezes the corresponding 4 bits of the control register (CRL, CRH)

   * Address offset: 0x18
   * Reset value: 0x0000 0000

![Port configuration lock register ](https://DL.dropbox.com/s/rnnorag5d9yzop9/Port%20configuration%20lock%20register.JPG?dl=0)

|  |  |
|------------------|------------------------------------------------------|
|bits 31:17        |Reserved |
|bits 16           |LCKK[16]: Lock key |
|                  |This bit can be read anytime. It can only be modified using the Lock Key Writing Sequence. |
|                  |0: Port configuration lock key not active|
|                  |1: Port configuration lock key active. |
|                  |GPIOx_LCKR register is locked until an MCU reset occurs  |
|                  |LOCK key writing sequence: |
|                  |Write 1 |
|                  |Write 0 |
|                  |Write 1 |
|                  |Read 0|
|                  |Read 1 (this read is optional but confirms that the lock is active)|
|                  |Note: During the LOCK Key Writing sequence, the value of LCK[15:0] must not change|
|                  |       Any error in the lock sequence will abort the lock.|
|Bits 15:0         |0 LCKy: Port x Lock bit y (y= 0 .. 15)|
|                  |These bits are read write but can only be written when the LCKK bit is 0.  |
|                  |LCKK bit가 0일때만 읽고 쓸수 있다.  |
|                  |0: Port configuration not locked |
|                  |1: Port configuration locked.|