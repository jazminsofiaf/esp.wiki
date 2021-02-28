# clock control

### watchdog timers (perro guardian)
is an electronic or software timer that is used to detect and recover from computer malfunctions.
Microcontrollers often include an integrated, on-chip watchdog.

Watchdog timers are commonly found in embedded systems and other computer-controlled equipment where humans cannot easily access the equipment or would be unable to react to faults in a timely manner. In such systems, the computer cannot depend on a human to invoke a reboot if it hangs; it must be self-reliant.

The watchdog has four stages. Each of these stages can take a configurable action after expiry of the corresponding period. When this action is done, it will move to the next stage. The stage is reset to the first when the watchdog timer is fed.

### watchdog actions
 1. DISABLE,
 2. INTERRUPT,
 3. RESETCPU,
 4. RESETSYSTEM, (reset system but not RTC)
 5. RESETRTC, (reset system and RTC)
