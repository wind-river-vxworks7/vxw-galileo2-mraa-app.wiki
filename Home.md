https://github.com/wind-river-vxworks7/vxw-galileo2-mraa-app/blob/master/images/intel-galileo-gen2-adc.png

# Galileo Gen2 MRAA Example

## Introduction

This document describes an example program that shows how to use the Intel MRAA library to access General Purpose IO (GPIO) and the Analog to Digital Converter (ADC) on an Intel Galileo Gen2 board.  It will blink the LED on the Galileo Gen2 board at a rate determined by the setting of a potentiometer.

## Required Hardware

In order to run this example you need:

* Intel Galileo Gen2 board connected to the Helix Application Cloud.
* A [Grove Base Shield](http://www.seeedstudio.com/depot/Grove-Base-Shield-p-754.html) plugged into the Galileo expansion connector
* A [Grove Rotary Angle Sensor](http://www.seeedstudio.com/depot/Grove-Rotary-Angle-Sensor-p-770.html) plugged into the A0 connector of the Grove Adapter
* A [Grove Button](http://www.seeedstudio.com/depot/Grove-Button-p-766.html) connected to input D3 of the Grove Base Shield (not shown)

Connect the supplied cable (not shown) between A0 and the potentiometer module.

## Create the Project

From the Helix App Cloud select __Create new project__. When the dialog box appears, enter a __Project name__, and select the _GalileoMRAA_ example from the drop-down of __Project templates__.

## Example Walk Through

### Step 1 - Setup the GPIO Pins

We need to set up IO13 as an output.  IO13 on the Galileo Gen2 board is connected to the LED  near the USB host port.  This is done using the `mraa_gpio_init()` and `mraa_gpio_dir()` functions. 

We will also setup a GPIO input to sense the state of a switch connected to D3 of the Grove Base Shield.  

```
    mraa_gpio_context gpio, gpio_in = NULL;

    /* Setup the output LED.  This varies by board */
    switch (platform) 
        {
        case MRAA_INTEL_GALILEO_GEN1:
            gpio = mraa_gpio_init_raw(3);
            break;
        case MRAA_INTEL_MINNOWBOARD_MAX:
            // there is no onboard LED that we can flash on the minnowboard max
            // but on the calamari lure pin 21 is an LED. If you don't have the
            // lure put an LED on pin 21
            gpio = mraa_gpio_init(21);
            break;
        default:
            gpio = mraa_gpio_init(13);
        }
        
        mraa_gpio_dir(gpio, MRAA_GPIO_OUT);
        
   /* Setup the GPIO input if we have it */
      switch (platform) {
        case MRAA_INTEL_MINNOWBOARD_MAX:
            ..........
            break;

        case MRAA_INTEL_GALILEO_GEN2:
            gpio_in = mraa_gpio_init(3);
            if (gpio_in != NULL) {
                mraa_gpio_dir(gpio_in, MRAA_GPIO_IN);
                fprintf(stdout, "Press and hold switch connected to D3 to shutdown!\n");
            }
            break;

        default:
            fprintf(stdout, "The program will run forever\n");
            break;
        }
        
```

### Step 2-Setup the  Analog to Digital Converter

The MRAA ADC interface is used to setup a Analog to Digital converter that will read the voltage of a potentiometer connected to A0 on the Grove Base Shield.  The code below will set this up:

``` cpp
    mraa_aio_context adc_a0;
    
    adc_a0 = mraa_aio_init(0);
    if (adc_a0 == NULL)
        {
        fprintf(stderr, "Failed to init ADC A0\n");
        return (1);
        }

```

### Step 3 - The blink loop

Finally we go into a loop which simply toggles the state of the IO13 GPIO output with a delay in between.  The delay is set by reading the potentiometer and scaling a 1 second delay to the value read.  The program checks the state of the switch connected to IO3. If it's pressed it will exit the loop. 

``` cpp
     while (1) 
        {
        if (gpio_in != NULL && mraa_gpio_read(gpio_in) == 1) 
            break;
        

        if (adc_a0 != NULL) 
            {
            adc_val = mraa_aio_read(adc_a0);
            if (adc_val != 0)
                delay = 1000000 * ((float)adc_val/1024);
            else
                delay = 1000000 * (1/1024);
            }

        ledstate = !ledstate;
        mraa_gpio_write(gpio, !ledstate);

        usleep((long)delay);
    }


```

## Further Reading

Most of the physical pins on the Galileo Gen2 Board can perform more than one function.  The GPIO device driver is used to "steer" signals through various multiplexers and level-shifters to accomplish this.  Here are some good references:


* [Emutex Labs Getting Started With Intel Galileo Gen 2](http://www.emutexlabs.com/component/content/article?id=203:getting-started-with-intel-galileo-gen-2) This is a great page that describes how to use the board from Arduino or Linux.  VxWorks-7 follows what it says about Linux.
* [Galileo Gen2 Schematics](http://download.intel.com/support/galileo/sb/galileo_fabh_schem_120514.pdf) for those like "Luke" that "use the source".   


