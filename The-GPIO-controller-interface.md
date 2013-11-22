**[Home](Home) > [Documentation](Documentation) > [The GPIO controller interface](The GPIO controller interface)** [(Italiano)](L'interfaccia del controller GPIO)

The simplest interface to the GPIO connector is the singleton [**rpihw::gpio**](http://hackyourmind.org/rpi-hw/classrpihw_1_1gpio.htm). It is a structure that accurately reproduces the connector behavior, without any kind of abstraction. Once instantiated, you have several methods to manage the GPIOs of your Raspberry Pi.

- [Set the mode of a GPIO](#set-the-mode-of-a-gpio)
- [Set the state of an ouput pin](#set-the-state-of-an-ouput-pin)
- [Read the state of an input pin](#read-the-state-of-an-input-pin)
- [Enable pull-up/down resistor of a input pin](#enable-pull-up-down-resistor-of-a-input-pin)

## <a name="set-the-mode-of-a-gpio"/> Set the mode of a GPIO
The method [**setup**](http://www.hackyourmind.org/rpi-hw/classrpihw_1_1gpio.htm#a54dc3793f5580a0b1d30305092cac9f5) allows you to set the working mode of a GPIO, by deciding if it must be used as output or input pin. The needed arguments are the GPIO number and the new working mode to be set.
```cpp
// Use the Rpi-hw namespace
using namespace rpihw;

// Get the GPIO controller interface 
gpio &io = gpio::get();

// Set the GPIO #11 as output pin
io.setup( 11, gpio::OUTPUT );

// Set the GPIO #9 as input pin
io.setup( 9, gpio::INPUT );
```

## <a name="set-the-state-of-an-ouput-pin"/> Set the state of an ouput pin
You can change the logic state of a output pin with the method [**write**](http://www.hackyourmind.org/rpi-hw/classrpihw_1_1gpio.htm#a6606cdd185bcbc3364a1183bfb19fd98). It, in addition to the number of GPIO, takes an boolean parameter representing the new logic state.
```cpp
// Set the GPIO #11 to the high level
io.write( 11, gpio::HIGH );

// Set the GPIO #11 to the low level
io.write( 11, gpio::LOW );

// Set the GPIO #11 to the high level
io.write( 11, 1 );

// Set the GPIO #11 to the low level
io.write( 11, 0 );
```

## <a name="read-the-state-of-an-input-pin"/> Read the state of an input pin
With the method [**read**](http://www.hackyourmind.org/rpi-hw/classrpihw_1_1gpio.htm#a63e5e328af13db74a9205f64c9c94d51) you can read the logic state of an input pin.
```cpp
// Read the logic state of the GPIO #9
bool state = io.read(9);
```

## <a name="enable-pull-up-down-resistor-of-a-input-pin"/> Enable pull-up/down resistor of a input pin
Raspberry Pi's GPIOs have internal pull-up or pull-down resistor used to ensure the logic level of an input pin in case of open circuit or high-impedance. You can enable this resistor on an input pin using the method [**setPullUpDown**](http://www.hackyourmind.org/rpi-hw/classrpihw_1_1gpio.htm#a31c618f871d09036791f2bebe34940e8).
```cpp
// Use the pull-up resistor on the GPIO #9
io.setPullUpDown( 9, gpio::PULL_UP );

// Use the pull-down resistor on the GPIO #9
io.setPullUpDown( 9, gpio::PULL_DOWN );

// Disable the pull-up/down resistors on the GPIO #9
io.setPullUpDown( 9, gpio::PUD_OFF );
```