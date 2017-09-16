First have a look at what GPIOs are available with:

    $: ls /sys/class/gpio
    export   gpiochip878  gpiochip890  gpiochip906  
    unexport gpiochip874  gpiochip886  gpiochip902

The `export` and `unexport` are used to activate and deactivate GPIOs respectively. The `gpiochipXXX` are directories containing information about the different groups of GPIOs. You could for example check the label with:
 
    $: cat /sys/class/gpio/gpiochip902/label
    /amba_pl/buttons

This label comes from the device tree blob and can therefore vary. In some cases it is named with the physical base address of the GPIOs. 

You can also see the base address in linux with:

    $: cat /sys/class/gpio/gpiochip902/base
    902

or the number of GPIO pins in the group:

    $: cat /sys/class/gpio/gpiochip902/ngpio
    4

Given this information we can now start to use the GPIOs. First we must activate the pin with:

    $: echo 905 > /sys/class/gpio/export

Now a new directory called gpio905 is present in the gpio directory. It contains the handles to the pin. We can now set the data direction with:

    $: echo in > /sys/class/gpio/gpio905/direction

And finally we can read the current value with:

    $: cat /sys/class/gpio/gpio905/value

The following is an example of using the pin as an output instead:

    $: echo 886 > /sys/class/gpio/export
    $: echo out > /sys/class/gpio/gpio886/direction
    $: echo 1 > /sys/class/gpio/gpio886/value