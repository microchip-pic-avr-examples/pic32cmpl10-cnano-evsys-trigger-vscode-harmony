<!-- Please do not change this logo with link -->

<a target="_blank" href="https://www.microchip.com/" id="top-of-page">
   <picture>
      <source media="(prefers-color-scheme: light)" srcset="images/mchp_logo_light.png" width="350">
      <source media="(prefers-color-scheme: dark)" srcset="images/mchp_logo_dark.png" width="350">
      <img alt="Microchip Technologies Inc." src="https://www.microchip.com/content/experience-fragments/mchp/en_us/site/header/master/_jcr_content/root/responsivegrid/header/logo.coreimg.100.300.png/1605828081463/microchip.png">
   </picture>
</a>

# Using the Event System (EVSYS) Peripheral to Trigger Events in PIC32CM Devices

This example project uses the PIC32CM PL10 Curiosity Nano to demonstrate how to generate and trigger events using the EVSYS channels. In this example, EVSYS is set up with the SW0 pin as event generator and the LED0 pin as event user. An event is generated when SW0 is pressed, thus triggering a toggle of the LED0 pin.

## Related Documentation

- [PIC32CM PL10 Product Page](https://www.microchip.com/en-us/products/microcontrollers/32-bit-mcus/pic32-sam/pic32cm-pl10?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC32CM-PL10&utm_content=pic32cmpl10-cnano-evsys-trigger-vscode-harmony-github&utm_bu=MCU08)
- [PIC32CM PL10 Curiosity Nano Pinout](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/BoardDesignFiles/PIC32CM-PL10-Curiosity-Nano-Pinout.pdf)
- [Curiosity Nano Explorer Pinouts](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/BoardDesignFiles/Curiosity-Nano-Explorer-Pinouts.pdf)

## Software Used

- [MPLAB® Tools for VS Code® v1.2.3](https://www.microchip.com/en-us/tools-resources/develop/mplab-tools-vs-code?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC32CM-PL10&utm_content=pic32cmpl10-cnano-evsys-trigger-vscode-harmony-github&utm_bu=MCU08)
- [MPLAB® XC32 v5.00](https://www.microchip.com/en-us/tools-resources/develop/mplab-xc-compilers/xc32?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC32CM-PL10&utm_content=pic32cmpl10-cnano-evsys-trigger-vscode-harmony-github&utm_bu=MCU08)
- [Microchip PIC32CM-PL10 Series Device Support v1.2.329](https://packs.download.microchip.com/Microchip.PIC32CM-PL_DFP.1.2.329.atpack)

## Hardware Used

- [PIC32CM PL10 Curiosity Nano](https://www.microchip.com/en-us/development-tool/EV10P22A?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC32CM-PL10&utm_content=pic32cmpl10-cnano-evsys-trigger-vscode-harmony-github&utm_bu=MCU08)

![EV10P22A.png](images/EV10P22A.png)

- USB Type-C® to USB-A 2.0 cable

## Operation

The Event System (EVSYS) allows autonomous, low-latency and configurable communication between peripherals. Several peripherals can be configured to be event generators whose actions can trigger other peripherals (event users) to perform certain operations. The EVSYS consists of several channels which route the events from the event generators to users. Each event generator can be selected as source for multiple channels, but a channel cannot be set to use multiple event generators at the same time.

In this example, the event generator is the External Interrupt Controller (EIC) connected to the SW0 of the board. EIC is configured to generate an event when a rising edge is detected on the pin. The event user is the port pin connected to the LED0 of the board. The pin is configured to toggle the state of the pin when an event occurs. An EVSYS channel is then configured to connect the event generator to the event user so that when the event happens (i.e., the button is pressed) the event user can respond accordingly. When taken together, pressing SW0 will toggle the LED0.

## Opening projects in VS Code
1. Open VS Code. If not already in the system, download and install the latest version of VS Code and the MPLAB Tools for VS Code extension.
2. If not already on the system, download and install the XC32 C-Compiler v5.00 or newer.
3. Clone or download this project from GitHub to your local machine.
4. If downloaded as a `.zip` file, extract the files to a location preferably as close as possible to the root directory (e.g., C:/) before going to the next step.
5. In VS code, go to *File>Open Folder*. Navigate to the location where the project was extracted and select the `pic32cmpl10-cnano-evsys-trigger-vscode-harmony` folder. Click the **Select Folder** button to open the project. The MPLAB Tools for VS Code will automatically detect it as an MPLAB project.

#### Figure 1. Open Folder Window

![Open Folder Window](images/OpenProject.png)

## Running the Example Project

1. Connect the Debug USB port of the PIC32CM PL10 Curiosity Nano to a PC using the USB Type-C to USB-A 2.0 cable.

2. Click the **Run and Debug** button in the VS Code side bar and select the MPLAB Debugger in the command menu.

#### Figure 2. Run and Debug Button

![Run and Debug Button](images/RunAndDebug.png)

3. Verify that the program is running. The LED0 will toggle when SW0 is pressed.

#### Figure 3. Program Complete

![Program Complete](images/ProgramRunning.png)

## Project Configuration

This example project already comes preconfigured to work out of the box. To view or verify the configuration of the individual components of the application, the example project can be opened by launching MCC and opening the MCC configuration.

#### Figure 4. Project Components

![Project Components](images/ProjectGraph.png)

### EIC Configuration
In the **Project Graph** tab, click the **EIC** block to open the **EIC Configuration** window and verify that the EIC is configured as an event generator as follows.

#### Figure 5. EIC Configuration

![EIC Configuration](images/EICConfig.png)

### Port Configuration
In the **Project Graph** tab, click the **System** block to open the System Configuration window and verify that the **PORTB** is configured as an event user as follows.

#### Figure 6. Port Configuration

![Port Configuration](images/PORTConfig.png)

### EVSYS Configuration
Open the **Event Configurator** tool from the Plugins section in the Project Graph tab to verify that the **EVSYS Channel 0** is configured as follows.

#### Figure 7. EVSYS Configuration in Project Graph

![EVSYS Configuration in Project Graph](images/EVSYSConfig2.png)

#### Figure 8. Event Configurator Under Plugins

![Event Configurator Under Plugins](images/EventConfigurator.png)

#### Figure 9. EVSYS Configuration Under Event Configurator

![EEVSYS Configuration Under Event Configurator](images/EVSYSConfig.png)

### Pin Configuration
Open the Pin Configurator tool from the Plugins section in the **Project Graph** tab to verify that the following pins are configured as expected in the Pin Settings table.

#### Figure 10. Pin Configuration

![Pin Configuration](images/PinConfig.png)

## Application Source Code
The application source code is located in the `main.c` file.

### Include Headers
```c
#include <stddef.h>                     // Defines NULL
#include <stdbool.h>                    // Defines true
#include <stdlib.h>                     // Defines EXIT_FAILURE
#include "definitions.h"                // SYS function prototypes
```

### `Main()` Application Code

```c
int main ( void )
{
    /* Initialize all modules */
    SYS_Initialize ( NULL );

    while ( true )
    {
        /* Maintain state machines of all polled MPLAB Harmony modules. */
        SYS_Tasks ( );
    }

    /* Execution should not come here during normal operation */

    return ( EXIT_FAILURE );
}
```

## Conclusion
The Event System (EVSYS) Peripheral allows autonomous, low-latency and configurable communication between peripherals. Its channels facilitate the connections between the peripherals that generate events called event generators and the peripherals that respond to these events called event users. This peripheral helps to maximize the system efficiency by directly connecting the peripherals to each other and reducing the effort to manage states and events. MCC Harmony makes it so easy to set up and configure the EVSYS and other peripherals which simplifies the work to connect them in the software.
