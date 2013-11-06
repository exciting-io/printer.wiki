This page should make it easier for you to get all the parts you need to [easily make a compatible printer](Making-your-own-printer). Note that there are many different ways to do this -- what is presented below is only one way.

If you know of a different supplier for anything, please do add them to this wiki page!

Thermal Printer ($50/£35)
---------------

If you want to do as little software development as possible, you'll want the "A2" thermal printer that has appeared in a bunch of electronics shops lately:

* [Sparkfun](http://www.sparkfun.com/products/10438)
* [Adafruit](https://www.adafruit.com/products/597) (Adafruit also sell [a starter pack](https://www.adafruit.com/products/600) which includes a US power supply and some paper)
* [Proto-PIC](http://proto-pic.co.uk/thermal-printer/)
* [Cool Components](http://www.coolcomponents.co.uk/catalog/thermal-printer-p-695.html)

You should expect to pay around $50 or £35 for this printer. You can also buy the [Adafruit IoT printer kit](https://www.adafruit.com/products/717), which comes with a printer, and adapt [the Arduino sketch][Sketch] to run quite happily on it.

### Other printers

If you already have a thermal printer of a different kind, and are happy write a [Print Processor][] class for the server (be sure to submit a pull request!), you can just use that.

Arduino ($65/£33)
-------

I have run [the sketch][Sketch] against an Arduino Uno + Ethernet Shield, and an Arduino Ethernet board. While the Arduino + Shield is more flexible, the single Arduino Ethernet is cheaper.

### Arduino Uno + Ethernet Shield ($75/£55)

* Sparkfun [Arduino](http://www.sparkfun.com/products/11021) + [Shield](http://www.sparkfun.com/products/9026)
* Adafruit [Arduino](http://www.adafruit.com/products/50) + [Shield](https://www.adafruit.com/products/201)
* Cool Components [Arduino](http://www.coolcomponents.co.uk/catalog/arduino-revision-p-583.html) + [Shield](http://www.coolcomponents.co.uk/catalog/ethernet-shield-without-p-577.html)
* Oomlout [Arduino](http://www.oomlout.co.uk/arduino-usb-uno-p-252.html) + [Shield](http://www.oomlout.co.uk/ethernet-shield-for-arduino-p-188.html)
* Proto-PIC [Arduino](http://proto-pic.co.uk/arduino-uno/) + [Shield](http://proto-pic.co.uk/arduino-ethernet-shield-rev3-without-poe-module/)
* RS Components [Arduino](http://uk.rs-online.com/web/p/microcontroller-processor/7154081/) + [Shield](http://uk.rs-online.com/web/p/processor-microcontroller-development-kits/7697415/)

This costs around $30 or £20 for the most recent Uno, and $45 or £35 for the ethernet shield. For both, thats $75 or £55 in total.

Make sure you get an Ethernet shield that has an SD card slot, as we'll need to use that as temporary storage. RS Components seem to have the best prices at the moment - £17 for the Arduino, and £25 for the shield.

### or... Arduino Ethernet ($65/£33-£42)

Arduino also make a combined Ardunio + Ethernet + SD card board, which is more compact than the Arduino + Shield open, and also slightly cheaper.

* [Adafruit](http://www.adafruit.com/products/418)
* [Cool Components](http://www.oomlout.co.uk/arduino-ethernet-board-p-259.html)
* [Proto-PIC](http://proto-pic.co.uk/arduino-ethernet-without-poe/)
* [RS Components](http://uk.rs-online.com/web/p/microcontroller-processor/7485313/)

This board should cost around $65 or £42 (though RS Components seem to have it for £33 at the moment).

### Other boards and controllers

There's no reason why you can't use a different controller board, such as the [Nanode](http://nanode.eu), a [Raspberry Pi](http://www.raspberrypi.org/), or whatever else you have to hand, as long as you're able to write some software that downloads a file from a server via HTTP, and then spits it out to your printer.


Peripheral components
------------------

### Power supply ($10/£8)

You can power an Arduino via USB, but that won't provide enough current for the printer when it's actually printing, so you will need an external power adapter. I've had success using 5v and 9v AD adapters that output 1500mA to 2500mA.

If you bought the Adafruit printer starter or IoT printer kits, you'll already have a suitable power supply, but if you need to get one, here are a few options:

* Amazon [5V 2A PSU](http://www.amazon.co.uk/Sunny-replacement-power-supply-adaptor/dp/B004MZMWL4/ref=sr_1_1?ie=UTF8&qid=1334832058&sr=8-1)
* RS Components [5V 2A](http://uk.rs-online.com/web/p/products/7210910/)

You shouldn't expect to pay more than $10 or £10 for this.

### The rest: LEDs, resistors, buttons, SD card ($15/£10)

We are investigating the possibilities of making an Arduino shield that will replace all of this, but in the meantime (or if you want to do it yourself), here's the other electronic miscellanea you'll need.

The building instructions requires a handful of LEDs, resistors and wires. If you've done some tinkering with Arduinos before, chances are that you already have these lying around, but if not you can pick them up very cheaply at almost every electronic store. Unfortunately you can't really buy just 3 LEDs or 1 button, so you may end up with a bunch of spares, unfortunately.

You'll need:

* 1 x Micro SD card (to fit in the Ethernet shield or Arduino Ethernet)
* 1 x Green LED
* 1 x Amber LED
* 1 x Red LED
* 4 x 560ohm resistors (or thereabouts; it depends on the current rating of your LEDs)
* 1 x push-button switch
* A breadboard
* Enough wires to hook it all up on the breadboard
* Headers for connecting the printer (although you can also use breadboard wires too).

Note that not every product is available from every supplier; below are really just pointers. Some of these stores have a huge selection, and I might not have found the perfect item to order!

* Adafruit [LEDS](https://www.adafruit.com/products/298), [Wires](https://www.adafruit.com/products/153), [Buttons](https://www.adafruit.com/products/367), [Breadboard](https://www.adafruit.com/products/64), [Headers](https://www.adafruit.com/products/392)
* Sparkfun [LEDS](http://www.sparkfun.com/products/9592), [Resistors](http://www.sparkfun.com/products/8980), [Wires](http://www.sparkfun.com/products/11026), [Buttons](http://www.sparkfun.com/products/97), [Breadboard](http://www.sparkfun.com/products/7916), [Headers](http://www.sparkfun.com/products/10095)
* RS Components [LEDS](http://uk.rs-online.com/web/p/products/228-6004/), [Resistors](http://uk.rs-online.com/web/p/products/707-7644/), [Wires](http://uk.rs-online.com/web/p/prototype-development-boards/2508570923/), [Breadboard](http://uk.rs-online.com/web/p/prototype-development-boards/1029147/), [Headers](http://uk.rs-online.com/web/p/headers-pcb-receptacles/0252153/)
* Oomlout  [LEDS and resistors](http://www.oomlout.co.uk/5mm-super-bright-leds-red-x10-green-x10-blue-x10-white-x10-p-220.html), [Wires](http://www.oomlout.co.uk/breadboard-jumper-wires-70-pieces-p-181.html), [Buttons](http://www.oomlout.co.uk/pushbuttons-x5-p-196.html), [Breadboard](http://www.oomlout.co.uk/breadboard-400-point-p-180.html), [Headers](http://www.oomlout.co.uk/male-header-36-pin-x4-p-254.html)
* Cool Components [LEDS](http://www.coolcomponents.co.uk/catalog/green-p-214.html), [Resistors](http://www.coolcomponents.co.uk/catalog/resistor-total-p-612.html), [Wires](http://www.coolcomponents.co.uk/catalog/jumper-wires-male-male-p-175.html), [Buttons](http://www.coolcomponents.co.uk/catalog/switch-mini-tactile-p-202.html), [Breadboard](http://www.coolcomponents.co.uk/catalog/breadboard-deluxe-p-720.html), [Headers](http://www.coolcomponents.co.uk/catalog/header-right-angle-pinmale-p-570.html)
* Proto-PIC [LEDS](http://proto-pic.co.uk/5mm-green-led-diffused/), [Resistors](http://proto-pic.co.uk/560-ohm-1-4-watt-pth/), [Wires](http://proto-pic.co.uk/jumper-wires-standard-7-m-m-pack-of-30/), [Buttons](http://proto-pic.co.uk/mini-push-button-switch/), [Breadboard](http://proto-pic.co.uk/half-size-breadboard/), [Headers](http://proto-pic.co.uk/break-away-headers-right-angle/)

Total - $145/£91
-----

So, to buy everything required, it will cost you:

* $50 (printer), $65 (Arduino Ethernet), $10 (power supply), $20 (other components) = $145
* £35 (printer), £33 (Arduino Ethernet), £10 (power supply), £13 (other components) = £91

We've looked at what discounts we might be able to achieve buying in bulk, but it only really affects the "other components" figure by a few dollars/pounds. We would also need to charge VAT (where applicable) on whatever we sell, potentially adding another 20% to the cost to you.

As mentioned above, we are investigating producing a self-contained Arduino shield which has all of the required components on it, which might be able to slightly reduce the overall cost for you, and hugely increase the convenience of plugging it together.

[Print Processor]: https://github.com/exciting-io/printer/blob/master/lib/printer/print_processor/a2_raw.rb
[Sketch]: https://github.com/exciting-io/printer/blob/master/printer.ino
