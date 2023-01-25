# Notes


## The BBB Standard Makefile
Located at `/var/lib/cloud9/common/Makefile`. This is what should be used to compile PRU code. [RPU Cookbook](https://beagleboard.org/static/prucookbook/#details_makefile)


## Configuring PRU Pins

### Output
See [PRU Cookbook](https://beagleboard.org/static/prucookbook/#details_configure_servos)  
It seems that among the beagle boards, Blue has the common pins, which are already configured. There is an additional set of pins to configure for Black
```
pins="P8_27 P8_28 P8_29 P8_30 P8_39 P8_40 P8_41 P8_42"
for pin in $pins; do
    echo $pin
    config-pin $pin pruout
    config-pin -q $pin
done
```

### Input
See [PRU Cookbook](https://beagleboard.org/static/prucookbook/#details_configure_encoders)  
Similar to setting up outputs. Blue is already setup Black needs a couple setup.
```
pins="P8_16 P8_15"
for pin in $pins
do
    echo $pin
    config-pin $pin pruin
    config-pin -q $pin
done
```



## Debugging
See [Cookbook](https://beagleboard.org/static/prucookbook/#debug_prudebug)  
Simple [PRU debugger](https://github.com/RRvW/prudebug-rl)  
Simple [PRU debugger](https://github.com/MarkAYoder/BeagleBoard-exercises/tree/master/pru/prudebug) that has byte addressing  
Check error messages using
```
dmesg -Hw
```
`-H` human readable dates.  
`w` watch/wait for more messages.

### UART
Printing text over UART see [PRU Cookbook](https://beagleboard.org/static/prucookbook/#_uart)


## PRU Shared Memory with ARM processor
See [PRU Cookbook](https://beagleboard.org/static/prucookbook/#_controlling_the_pwm_frequency)


## Glossary
* **eQEP**: Quadrature Encoder interface.
* **__R30 and __R31**: Are PRU output (__R30) and input (__R31) registers.
* **OCP**: One chip peripheral.