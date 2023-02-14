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


## Reading/Writing GPIO Pins
You use `__R30` (output) and `__R31` (input) to r/w the GPIO pins. Using `__R30` and `__R31` provides the fastest access but to a small subset of all the pins.<br/>
```
...
     uint32_t gpio = P9_31;	// Select which pin to toggle.;

	/* Clear SYSCFG[STANDBY_INIT] to enable OCP master port */
	CT_CFG.SYSCFG_bit.STANDBY_INIT = 0;

	while(1) {
		__R30 |= gpio;		// Set the GPIO pin to 1
		__delay_cycles(100000000);
		__R30 &= ~gpio;		// Clear the GPIO pin
		__delay_cycles(100000000);
	}
...
```
[source](https://github.com/MarkAYoder/PRUCookbook/blob/master/docs/05blocks/code/pwm1.pru0.c)
<br/>
You can access all the pins using OCP. See [PRU Cookbook](https://beagleboard.org/static/prucookbook/#_accessing_gpio)
```
...
    uint32_t *gpio0 = (uint32_t *)GPIO0;

    while(1) {
        gpio0[GPIO_SETDATAOUT] = P9_11;
        __delay_cycles(100000000);
        gpio0[GPIO_CLEARDATAOUT] = P9_11;
        __delay_cycles(100000000);
    }
...
```
[source](https://github.com/MarkAYoder/PRUCookbook/blob/master/docs/06io/code/gpio.pru0.c)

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



## RPMSG
* [pru_rpmsg_send](https://git.ti.com/cgit/pru-software-support-package/pru-software-support-package/tree/include/pru_rpmsg.h?h=master)
  ```
  /**
  * Summary	:	pru_rpmsg_send sends a message to the ARM host using the 
  *			virtqueues in the pru_rpmsg_transport structure. The
  *			source and destination address of the message are passed
  *			in as parameters to the function. The data to be sent and
  *			its length are passed in the data and len parameters.
  *
  * Parameters	:	transport: a pointer to the transport layer from which the
  *				   message should be sent
  *			src: the source address where this message will originate
  *			dst: the destination address where the message will be sent
  *			data: a pointer to a local data buffer containing the
  *			      message payload
  *			len: the length of the message payload
  *
  * Description	:	pru_rpmsg_send sends a message to the src parameter and
  *			from the dst parameter. The transport structure defines the
  *			underlying transport mechanism that will be used. The
  *			data parameter is a pointer to a local buffer that should
  *			be sent to the destination address and the len parameter is
  *			the length of that buffer.
  *
  * Return Value	:	Returns PRU_RPMSG_NO_BUF_AVAILABLE if there is currently no
  *			buffer available for send. Returns PRU_RPMSG_BUF_TOO_SMALL
  *			if the buffer from the vring is too small to hold the
  *			message payload being sent. Returns PRU_RPMSG_INVALID_HEAD
  *			if the head index returned for the send buffer is invalid.
  *			Returns PRU_RPMSG_SUCCESS if the message is successfully
  *			sent.
  */
  int16_t pru_rpmsg_send(
      struct pru_rpmsg_transport	*transport,
      uint32_t			src,
      uint32_t			dst,
      void			*data,
      uint16_t			len
  );
  ```
  **dst**: the destination address where the message will be sent. Until I find the docs on this there's a magic address `1024` where channel addressing starts? The first channel address is `1024`, the second is `1025`? This is what testing indecates.

```
/* Used to distinguish between bound and connected socket channels in the
 * radix tree index space.
 * Must match value as in drivers/rpmsg/virtio_rpmsg_bus.c:
 */
#define RPMSG_RESERVED_ADDRESSES     (1024)
```
https://git.ti.com/cgit/rpmsg/rpmsg/tree/net/rpmsg/rpmsg_proto.c?id=ace6f9cfeea0ac958b6b0a53059fd0a72635e695

## Pinmux
```
cat /sys/kernel/debug/pinctrl/44e10800.pinmux-pinctrl-single/pins
```
Outputs:
```
pin 14 (44e10838) 00000027 pinctrl-single
```
Format of bit flags (0x00000027):
```
 Bit Number       8 7 6 5 4 3 2 1 0 
                           c r s p m m m     m = 3 mode bits [0-7]     
                                             p = 0 pullups/pulldowns enabled, 1 pullups/pulldowns disabled
                                             s = 0 pulldown selected, 1 pullup selected     
                                             r = 0 pin is output, 1 pin is input
                                             c = 0 fast slew control, 1 = slow slew control
```
```
cat /sys/kernel/debug/pinctrl/44e10800.pinmux-pinctrl-single/pinmux-pins
```

## Glossary
* **eQEP**: Quadrature Encoder interface.
* **__R30 and __R31**: Are PRU output (__R30) and input (__R31) registers.
* **OCP**: One chip peripheral.
* **pru_rproc**: PRU Subsystem Remote Processor.


## References
* [Foundational Components PRU-ICSS_PRU_ICSSG](https://software-dl.ti.com/processor-sdk-linux/esd/docs/latest/linux/Foundational_Components_PRU-ICSS_PRU_ICSSG.html)
* [PRU Source](https://git.ti.com/cgit/pru-software-support-package/pru-software-support-package/tree/include?id=aa9606013059eb8728bcc1165c5032f0589469e0)
* [setcap](https://gist.github.com/donaldh/8ef47058c0d5a68be413) cap_sys_rawio
* [Python DevMem](https://github.com/kylemanna/pydevmem)
* [PRU Send Msg Example](https://forum.beagleboard.org/t/pru-rpmsg-send-triggers-interrupt/31051/3)
* [UsingDeviceTreesToConfigurePRUIOPins](https://ofitselfso.com/BeagleNotes/UsingDeviceTreesToConfigurePRUIOPins.php)