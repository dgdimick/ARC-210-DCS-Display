# ARC-210 Radio Control Panel for DCS A-10C II using a 3.5" SPI TFT display and DCS-BIOS — November 21, 2026

**Last updated: November 21, 2026 at 7:07 PM MST (America/Denver)**

**November 14, 2026 — Main Board withdrawn.** I’ve withdrawn the ARC-210 Main Board v1.1 after finding that the PCB interferes with the body of the SQL On/Off switch during assembly. Please hold off on ordering this board. I’ll repost the files after I revise the layout and verify the fit. [Main Board status](PCBs/Master%20Board/)

## Project break and next steps

I’m taking a break from the radio projects because I’m feeling burned out. I plan to buy the **revised ARC-210 Main Board in December 2026**, then resume the ARC-210 assembly and testing. This is my plan, not a fixed restart date.

The ARC-164 remains on hold while I take this break and return to the ARC-210. I haven’t set a date to resume the ARC-164. [ARC-164 project](https://github.com/dgdimick/ARC-164-DCS-Display)

## Main Board and button backlighting update — November 16, 2026

The Main Board had some clearance issues, so I revised the layout and added the power and dimming circuitry for future LED button backlighting while I was in there. I’m still checking the fit of the SQL switch and all four USB tie-wrap slots before I post the new Gerbers.

I’m getting a little burned out on the project, so I’m leaving the Button Matrix Board as it is for now. If you’ve been waiting for backlit buttons before building your ARC-210, it’s going to be a while. Once I release the revised Main Board, my plan is for the backlighting upgrade to require swapping only the Button Matrix PCB and using buttons that let the light through.

**[Windows COM port tools](Tools/README.md)** — Download the scripts to rename a COM port in Device Manager or restore its previous display name.

I’m building a working ARC-210 radio panel for the DCS A-10C II using a Teensy 4.1, a 3.5-inch ILI9488 TFT display, custom PCBs, and 3D-printed parts, with DCS-BIOS for live radio data and cockpit control. I’m sharing the files and what I learn along the way so you can build your own.

When I’m actively working on my SIMPIT projects, I spend about **8 hours a day** on code, PCB design, assembly, and test fitting. I’m currently taking a break.

**Frequency controls:** I use **rotary encoders** for the frequency controls in this build, rather than the **ten-position rotary switches used in the real ARC-210**. **For Version 2, I plan to replace the five frequency encoders with rotary switches and mount the existing Main Board lower behind the panel.** See [Future thoughts and plans](Docs/Future-Thoughts.md) for the planned redesign; there is no release date yet.

## [Assembly Instructions](Docs/Build%20Guide/README.md)

Have all the parts and ready to build it?

## Current testing status

**The panel is now working connected to DCS.** [Watch the demonstration video](https://drive.google.com/file/d/1jLG8JLaTQ1RpAE6FKkDZAUxiwgUSQEKu/view?usp=drivesdk). The manufactured PCBs have arrived. The assembled Rotary Switch PCBs v2.0 passed both fit and functional testing. Assembly and testing continue on the rest of the panel.

**Assembly testing:** Use the [Final Hardware Test](Firmware/Test%20Code/ARC210_Button_Test/README.md). The individual TFT, button, encoder, and switch tests are optional troubleshooting tools; you don’t need to run them during normal assembly.

**What to expect before radio data arrives:**

- **v0.1.3 Diagnostic HEX:** The display stays on the splash screen while waiting for radio data. This is expected and does not mean the Teensy has frozen.
- **v0.1.2 Preview HEX:** The display stays blank until DCS-BIOS sends powered-radio data.

<p align="center">
  <img src="images/ARC-210-Face%20Plate.jpg" width="300" alt="ARC-210 Face Plate">
</p>

[See the official DCS website](https://www.digitalcombatsimulator.com/en/)

> **Note:** This repository is now included in the [A-10-Sim repository](https://github.com/dgdimick/A-10-Sim).

## Features

[View the features](Docs/Features.md) for the hardware capabilities and planned firmware support.

## Items that need to be completed

**Last updated: November 13, 2026 at 2:15 AM MST (America/Denver)**

[View the remaining work](Docs/Remaining-Work.md) for the testing, documentation, and design tasks still to complete.

The ARC-210 uses **five PCBs**: one Main Board, one Button Matrix, one Rotary Encoder board, and two Rotary Switch boards for MAIN and MOD. Mount the **C&K A12515RNZQ solder-lug SQL switch** at the Main Board and wire it directly to **J13**. Set the stop ring to two positions for 45° of travel. [Parts and mounting details](parts/README.md#component-selection-notes)

## Tools needed

[View the tools needed](Docs/Tools-Needed.md) to build and program the panel.

## Future thoughts and plans

**Future upgrades:** It may be as long as **two years** before I return to this project with upgrades or a new version. Please treat future-version ideas as long-term plans, with no promised release date.

[View Future thoughts and plans](Docs/Future-Thoughts.md) for possible redesigns, lighting, and support for other aircraft.

**The current Button Matrix PCB v3.2 does not support LED backlighting.** For a V2 upgrade I plan four boards total: the existing Main Board mounted lower, a new three-FREQ/CHANNEL board, a new two-FREQ board with SQL On/Off and 5 V lighting power, and a new backlit Button Matrix Board. I'll reuse the Teensy 4.1 and keep the existing TFT wiring. I plan to buy five new FREQ rotary switches and one new CHANNEL encoder, and reuse MODE and MASTER if they fit. The cost of either V2 path makes it a very low priority for me. I'll finish C-130J support before I even look at V2. **Version 2 is a long way off, so please don't wait for it if you want to build the ARC-210.** For a new V2 build, I plan three boards by combining the two-FREQ power board with a redesigned Main Board. See [both V2 board layouts](Docs/Future-Thoughts.md#version-2-board-layout).

## Project updates

**Last updated: November 13, 2026 at 1:54 AM MST (America/Denver)**

**November 13, 2026 at 1:54 AM MST — Windows COM port rename and restore scripts complete**

The optional Windows scripts let you give any connected device listed under Ports (COM & LPT) a display name of your choice in Device Manager. The rename script adds the existing COM number to your label, and the restore script puts the previous label back. The default example uses a Teensy on COM5 and labels it **ARC-210 (COM5)**. Enter the COM port Windows assigned to your device and the name you want it changed to. I tested both scripts on that Teensy and on a Bluetooth serial device on COM3. I still need to check live DCS-BIOS communication after renaming the port on the flight sim PC. [USB naming how-to](Tools/README.md)

[Read all project updates](Docs/Project-Updates.md) for the full dated development history.

<a id="buy-a-complete-set-of-bare-pcbs"></a>

## Bare PCB offer

I can provide **bare PCBs only**, not a kit of electronic components or an assembled panel. See my [ARC-210 bare PCB offer](Docs/ARC-210-Parts-Offers.md#bare-pcb-set) for the boards included, availability, shipping, and fees. My bare PCB offer covers the ARC-210. I’ll offer printing help for the ARC-164 and ARC-186 once their printed parts are finalized. I’m happy to provide a free printed set whether you get your PCBs from me or elsewhere. Just cover shipping.

## No access to a 3D printer?

I offer separate 3D-printing help for builders who can’t build the panel because they don’t have access to a 3D printer. This supplies printed plastic only, not electronic components or a complete kit; buy the other components separately. The complete set of 3D-printed parts is free on request. Just cover shipping. See [ARC-210 3D-printing help](Docs/ARC-210-Parts-Offers.md#printed-parts) for materials, colors, availability, shipping, VAT, and import charges.

## My SIMPIT and test computer

[View my SIMPIT and test computer](Docs/My-SIMPIT-and-Test-Computer.md) for my computer configuration, monitors, and current USB setup.

## USB connections and powered hubs

[Read about the USB connection plan and purchased powered hubs](Docs/USB-Connections-and-Powered-Hubs.md) for why I am using USB instead of RS-485.

I also own three other SIMPIT panels that use USB. I have used them for over **1,000 hours in the past year without any issues**.

I plan to use this [Veeloon Micro-USB male to USB-C female adapter cable](https://www.amazon.com/dp/B0G5YZJLVZ?th=1) with the Teensy 4.1 to provide an accessible USB-C connection. The listing specifies a **0.6 ft (about 183 mm)** cable and **480 Mbps data transfer**. **On my ARC-210, I used this adapter to control the panel through DCSBridge and successfully program the Teensy.** I still need to test it in live DCS and verify that it reconnects reliably after unplugging it.


### ARC-210 USB name in Windows

Use the [optional Windows USB display name utility](Tools/README.md) to rename the port in Device Manager or restore its previous label.

[Download the ARC-210 USB name test HEX v.1](Firmware/Master%20Hex%20Files/ARC210_A-10C2_USB-Name_Test_v.1.hex) and flash it with Teensy Loader. I verified the USB name on Windows. DCS-BIOS communication with this test build is still pending.

The v0.1.6 Control Test for Teensy 4.1 adds the **ARC-210** USB product name to the v0.1.5 control firmware. It compiled successfully and is available for panel testing. [Download the v0.1.6 Control Test HEX](Firmware/Master%20Hex%20Files/ARC210_A-10C2_v0.1.6_Control_Test_Teensy41.hex).

I verified that the ARC-210 USB name test HEX reports **ARC-210** as its USB product name. In Device Manager, open **Ports (COM & LPT)**, right-click the panel's COM port, and select **Properties → Details → Bus reported device description** to see it.

The registry change below is optional. Without it, Device Manager will typically list the panel as **USB Serial Device (COM5)** under **Ports (COM & LPT)**, using whichever COM number Windows assigns. With the v0.1.6 HEX loaded, **Properties → Details → Bus reported device description** will show **ARC-210**. The registry change makes the Ports list show **ARC-210 (COM5)**. Teensy programming and DCS-BIOS communication work with either display name.

If I move the panel to another computer, Windows may assign it a different COM number. Select the new port in TekConnect. With firmware that reports **ARC-210**, the USB product name stays on the Teensy, and its hardware serial number normally stays the same. The custom Device Manager label is saved on each Windows computer, so renaming the port again is **optional**. The panel can be programmed and used with DCS-BIOS using the default Windows label.

I set the Windows display name to **ARC-210 (COM5)** on my PC. To do the same, open **Windows PowerShell** with **Run as administrator** and run the commands below. If your panel is on a different port, change `COM5` in the first line. The commands check that the connected device reports **ARC-210** before renaming it.

```powershell
$port = 'COM5'
$devices = @(Get-PnpDevice -PresentOnly -Class Ports -ErrorAction Stop |
    Where-Object {
        $_.FriendlyName -like "*($port)" -and
        $_.InstanceId -like 'USB\VID_16C0*'
    })
if ($devices.Count -ne 1) { throw "Expected one Teensy on $port." }

$device = $devices[0]
$product = Get-PnpDeviceProperty -InstanceId $device.InstanceId `
    -KeyName DEVPKEY_Device_BusReportedDeviceDesc -ErrorAction Stop
if ($product.Data -ne 'ARC-210') { throw "$port does not report ARC-210." }

$key = 'HKLM:\SYSTEM\CurrentControlSet\Enum\' + $device.InstanceId
Set-ItemProperty -LiteralPath $key -Name FriendlyName -Value "ARC-210 ($port)" -ErrorAction Stop
Get-PnpDevice -InstanceId $device.InstanceId | Select-Object FriendlyName, Status
```

Reopen Device Manager if it still shows the old label. The display name applies to that device instance on the Windows PC where you ran the commands.

![Device Manager Ports list showing ARC-210 (COM5)](images/ARC-210-Device-Manager-COM5.png)

## DCS-BIOS

[My step-by-step setup guide](Docs/DCS-BIOS.md) covers installation, file changes, and TekConnect—the app I use to manage my connections.

- [Patched A-10C.lua](https://raw.githubusercontent.com/dgdimick/ARC-210-DCS-Display/master/Docs/DCS-BIOS/A-10C.lua) — ARC-210 changes included; for **DCS-BIOS v0.11.8**.
- [DCS-BIOS-only Export.lua](https://raw.githubusercontent.com/dgdimick/ARC-210-DCS-Display/master/Docs/DCS-BIOS/DCS-BIOS-only/Export.lua) — for setups without WWT or SRS.

Follow the guide before replacing files.

## [Estimated total build cost](parts/README.md#estimated-total-build-cost)

## [Why I used a Teensy](Docs/Why-Teensy.md)

## Firmware and hardware information

[Firmware and hardware information](Docs/Firmware-and-Hardware-Information.md) for wiring, power, PCB layout, parts, printable files, software, firmware loading, and testing guides.

## Project progress and beta testing

[View project progress and beta testing](Docs/Project-Progress-and-Beta-Testing.md) for the progress video and information on helping test the panel.

## [Sharing code and improvements](Firmware/README.md)

## Questions and community builds

If you’d like to build an ARC-210 but aren’t able to assemble it yourself, get in touch through [Discussions](https://github.com/dgdimick/ARC-210-DCS-Display/discussions). I’d be happy to talk about your situation and see how I can help.

**Planning a build, already working on one, or just looking around?** [Introduce yourself in the welcome discussion](https://github.com/dgdimick/ARC-210-DCS-Display/discussions/1) and tell me which panel interests you and what you fly. Questions, ideas, and progress photos are welcome—even if you haven’t started yet.

I’m sharing the files and build notes to help you make your own panel, with parts available from the linked suppliers. If you get stuck, ask in [GitHub Discussions](https://github.com/dgdimick/ARC-210-DCS-Display/discussions)—I’m happy to help where I can.

If you’re local to me in **New Mexico, USA**, I’d be happy to meet up and provide whatever help I can with your SIMPIT. Get in touch through [Discussions](https://github.com/dgdimick/ARC-210-DCS-Display/discussions) so we can talk about your build and arrange a time.

I welcome bug reports from anyone using the project—**even tiny bugs are worth reporting**. If something doesn’t work as expected, please let me know in the [Bugs discussion section](https://github.com/dgdimick/ARC-210-DCS-Display/discussions/categories/bugs). Tell me which firmware version and board revision you’re using, if applicable, what you did, what you expected, and what happened. Reports about the build instructions are welcome too. Your reports help me improve the project for everyone.

<a id="related-radio-project"></a>

## Related radio projects

I’m finishing the A-10C II ARC-210 first, then the ARC-164 and ARC-186, before returning to additional aircraft support. [My development priorities](Docs/Related-Radio-Projects.md) may change based on feedback and interest.

I’m developing [C-130J ARC-210 support](Docs/C-130J-Support.md) here in the main project. The same ARC-210 hardware should work with both the **A-10C II and C-130J**, through a shared code base with automatic aircraft selection and aircraft-specific DCS-BIOS mappings, without reflashing the Teensy when switching aircraft. This support, including C-130J operation, still needs to be implemented and tested.

[Explore the ARC-164 and ARC-186 projects and planned C-130J ARC-210 support](Docs/Related-Radio-Projects.md) for project updates and build plans.

## PC Flights affiliation

I am not affiliated with [PC Flights](https://pcflights.com/) in any way. I simply chose to use their panels for my own cockpit projects. PC Flights has supplied me with a drawing file to assist with the Button PCB layout.

## Disclaimer

This is a hobby flight-simulation project, not equipment intended for use in real aircraft. Software, firmware, PCB designs, wiring information, and printable parts are provided "as is," without warranty, subject to their respective licenses.

Users are responsible for verifying compatibility, wiring, supply voltages, assembly, and safe operation before use. To the maximum extent permitted by applicable law, the authors and contributors disclaim liability for injury, equipment damage, data loss, or other losses arising from use of this project.

## Licensing

- **PCBs:** CERN Open Hardware Licence Version 2 - Permissive (CERN-OHL-P-2.0)
- **Teensy firmware:** MIT License
- **STL files:** Creative Commons Attribution 4.0 International (CC BY 4.0)

See the `Docs` directory for copies of the applicable licenses.

---

[**My Mission Statement — Why I Build and Share These Projects**](https://github.com/dgdimick/A-10-Sim/blob/master/Mission-Statement.md)
