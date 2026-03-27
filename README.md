# my zynq7010 template

```
source ./ebaz4205.tcl
```

# vitis embedded test code

```
#include "xparameters.h"
#include "xgpio.h"
#include "xil_printf.h"

#define GPIO_BASEADDR XPAR_XGPIO_0_BASEADDR
#define LED_CHANNEL   1
#define LED_MASK      0x3   // 2-bit GPIO (both LEDs)

#define LED_DELAY     10000000

XGpio Gpio;

int main(void)
{
    int Status;
    volatile int Delay;
    XGpio_Config *ConfigPtr;

    // Lookup config using base address
    ConfigPtr = XGpio_LookupConfig(GPIO_BASEADDR);
    if (ConfigPtr == NULL) {
        xil_printf("Lookup failed\r\n");
        return XST_FAILURE;
    }

    // Initialize using config + base address
    Status = XGpio_CfgInitialize(&Gpio, ConfigPtr, ConfigPtr->BaseAddress);
    if (Status != XST_SUCCESS) {
        xil_printf("Init failed\r\n");
        return XST_FAILURE;
    }

    // Set all 2 bits as output (0 = output)
    XGpio_SetDataDirection(&Gpio, LED_CHANNEL, 0x0);

    while (1)
    {
        // Turn ON both LEDs
        XGpio_DiscreteWrite(&Gpio, LED_CHANNEL, LED_MASK);
        for (Delay = 0; Delay < LED_DELAY; Delay++);

        // Turn OFF both LEDs
        XGpio_DiscreteWrite(&Gpio, LED_CHANNEL, 0x0);
        for (Delay = 0; Delay < LED_DELAY; Delay++);
    }

    return 0;
}
```
