
### Internal clock
The ESP32 device has an internal clock that internally is made by cristal oscillator. A crystal oscillator is an electronic oscillator circuit that uses the mechanical resonance of a vibrating crystal of piezoelectric material to create an electrical signal with a constant frequency.
***

Existen ciertos materiales como el cristal o el cuarzo que acumulan carga eléctrica en respuesta a la aplicación de stress mecánico (presión o calor sobre las partículas de un elemento). Esto se llama piezoelectricidad. La piezoelectricidad es un fenómeno que ocurre cuando los estos materiales al ser sometidos a tensiones mecánicas adquieren una polarización eléctrica y aparece una diferencia de potencial en su superficie. El fenómeno también ocurre a la inversa, si el cristal se somete a un campo eléctrico se deforma bajo la acción de fuerzas internas. 


***
### RTC
RTC is the real time clock. It is an electronic device that measures the passage of time. It use a crystal oscillator.
### APB
APB is the Advanced Peripheral Bus that is part of the advanced microcontroller bus architecture and is the support for simple, low bandwidth peripherals.


We can set up clock control with
```Rust
    let mut clock_control = ClockControl::new(
        peripherals.RTCCNTL, 
        peripherals.APB_CTRL,
        dport_clock_control,
        esp32_hal::clock_control::XTAL_FREQUENCY_AUTO,
    ).unwrap();
```

In the esp32 HAL create we can configured the cpu frequencies with this method
```Rust
pub fn set_cpu_frequencies<T1, T2, T3>(
    &mut self,
    cpu_source_default: CPUSource,
    cpu_frequency_default: T1,
    cpu_source_locked: CPUSource,
    cpu_frequency_locked: T2,
    cpu_source_apb_locked: CPUSource,
    cpu_frequency_apb_locked: T3
) -> Result<&mut Self, Error>
```

This method Set CPU default, locked and apb frequencies for Dynamic Frequency Switching.
The default source and frequency are used when no locks are acquired (typically this would be the lowest frequency).
The cpu_locked source & frequency are used when the cpu frequency is locked, unless an apb lock is acquired and the apb_locked frequency is higher then the cpu_locked frequency.
The apb_locked source & frequency is used when peripherals request a locked apb frequency.
This function switches to the default source & frequency (locks can not have been acquired yet as this can only be done from ClockControlConfig).


for example we can use:
```Rust
 clock_control.set_cpu_frequencies(PLL, 240.MHz(), PLL, 240.MHz(), PLL, 240.MHz()).unwrap();
```
### PPL CPUSource
PPL is the acronym of Phase locked loop. It is a control system that generates an output signal whose phase is related to the phase of an input signal


### watchdog timers (perro guardian)
A watchDog is an electronic or software timer that is used to detect and recover from computer malfunctions.
Microcontrollers often include an integrated, on-chip watchdog.

Watchdog timers are commonly found in embedded systems and other computer-controlled equipment where humans cannot easily access the equipment or would be unable to react to faults in a timely manner. In such systems, the computer cannot depend on a human to invoke a reboot if it hangs; it must be self-reliant.

The watchdog has four stages. Each of these stages can take a configurable action after expiry of the corresponding period. When this action is done, it will move to the next stage. The stage is reset to the first when the watchdog timer is fed.

The ESP32-C3 family contains three watchdog timers: one in each of the two timer groups (called Main System
Watchdog Timers, or MWDT) and one in the RTC module (called the RTC Watchdog Timer, or RWDT).
During the flash boot process, RWDT and the MWDT in timer group 0 (TIMG0) are enabled automatically in order
to detect and recover from booting errors


### watchdog actions
 1. DISABLE
 2. INTERRUPT
 3. RESETCPU
 4. RESETSYSTEM (reset system but not RTC)
 5. RESETRTC (reset system and RTC)
