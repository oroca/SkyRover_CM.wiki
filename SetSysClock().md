    void SetSysClock(void)
    {
        __IO uint32_t StartUpCounter = 0, status = 0, clocksrc = SRC_NONE;
        __IO uint32_t *RCC_CRH = &GPIOC->CRH;
        __IO uint32_t RCC_CFGR_PLLMUL = RCC_CFGR_PLLMULL9;
***
[[RCC 레지스터  ]]

***
        // First, try running off HSE
        RCC->CR |= ((uint32_t)RCC_CR_HSEON);
***
   _ #define  RCC_CR_HSEON                        ((uint32_t)0x00010000)_
***
        RCC->APB2ENR |= RCC_CFGR_HPRE_0;

        // Wait till HSE is ready
        do {
            status = RCC->CR & RCC_CR_HSERDY;
            StartUpCounter++;
        } while ((status == 0) && (StartUpCounter != HSE_STARTUP_TIMEOUT));

        if ((RCC->CR & RCC_CR_HSERDY) != RESET) {
            // external xtal started up, we're good to go
             clocksrc = SRC_HSE;
         } else {
             // If HSE fails to start-up, try to enable HSI and configure for 64MHz operation
             RCC->CR |= ((uint32_t)RCC_CR_HSION);
             StartUpCounter = 0;
             do {
                 status = RCC->CR & RCC_CR_HSIRDY;
                 StartUpCounter++;
             } while ((status == 0) && (StartUpCounter != HSE_STARTUP_TIMEOUT));
             if ((RCC->CR & RCC_CR_HSIRDY) != RESET) {
                 // we're on internal RC
                 clocksrc = SRC_HSI;
             } else {
                 // We're fucked
                 while(1);
             }
         }

         // Enable Prefetch Buffer
         FLASH->ACR |= FLASH_ACR_PRFTBE;
         // Flash 2 wait state
         FLASH->ACR &= (uint32_t)((uint32_t)~FLASH_ACR_LATENCY);
         FLASH->ACR |= (uint32_t)FLASH_ACR_LATENCY_2;
         // HCLK = SYSCLK
         RCC->CFGR |= (uint32_t)RCC_CFGR_HPRE_DIV1;
         // PCLK2 = HCLK
         RCC->CFGR |= (uint32_t)RCC_CFGR_PPRE2_DIV1;
         // PCLK1 = HCLK
         RCC->CFGR |= (uint32_t)RCC_CFGR_PPRE1_DIV2;
         *RCC_CRH &= (uint32_t)~((uint32_t)0xF << (RCC_CFGR_PLLMULL9 >> 16));

         // Configure PLL
         hse_value = 8000000;
         RCC->CFGR &= (uint32_t)((uint32_t)~(RCC_CFGR_PLLSRC | RCC_CFGR_PLLXTPRE | RCC_CFGR_PLLMULL));
         *RCC_CRH |= (uint32_t)0x8 << (RCC_CFGR_PLLMULL9 >> 16);
         GPIOC->ODR &= (uint32_t)~(CAN_MCR_RESET);
         RCC_CFGR_PLLMUL = GPIOC->IDR & CAN_MCR_RESET ? hse_value = 12000000, RCC_CFGR_PLLMULL6 :      RCC_CFGR_PLLMULL9;
         switch (clocksrc) {
             case SRC_HSE:
                 // PLL configuration: PLLCLK = HSE * 9 = 72 MHz
                 RCC->CFGR |= (uint32_t)(RCC_CFGR_PLLSRC_HSE | RCC_CFGR_PLLMUL);
                 break;
             case SRC_HSI:
                 // PLL configuration: PLLCLK = HSI / 2 * 16 = 64 MHz
                 RCC->CFGR |= (uint32_t)(RCC_CFGR_PLLSRC_HSI_Div2 | RCC_CFGR_PLLMULL16);
                 break;
         }

         // Enable PLL
         RCC->CR |= RCC_CR_PLLON;
         // Wait till PLL is ready
         while ((RCC->CR & RCC_CR_PLLRDY) == 0);
         // Select PLL as system clock source
         RCC->CFGR &= (uint32_t)((uint32_t)~(RCC_CFGR_SW));
         RCC->CFGR |= (uint32_t)RCC_CFGR_SW_PLL;
         // Wait till PLL is used as system clock source
         while ((RCC->CFGR & (uint32_t)RCC_CFGR_SWS) != (uint32_t)0x08);

         SystemCoreClockUpdate();
     }