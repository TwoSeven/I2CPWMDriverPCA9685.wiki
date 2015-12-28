# I2CPWMDriverPCA9685

Welcome to the I2CPWMDriverPCA9685 wiki!

A C# class library and example code for Windows 10 IoT Core or Windows Universal Apps to provide interaction with the NXP PCA9685 integrated circuit or expansion modules that use it such as the Adafruit 16-Channel 12-bit PWM/Servo Driver PCA9685 module.

## PCA9685 features

* 16 individually controlled channels.
* 12bit (4096 steps) registers both for on and off time.
* 1MHz fast I2C bus interface with 30mA high drive capability on SDA output for driving high capacitive buses.
* 40 KHz to ~1500+ KHz PWM frequency for all LEDs with internal 25MHz oscillator.
* Operating power supply voltage range of 2.3 V to 5.5 V.
* Six hardware address pins allow up to 62 devices on the same bus with 16 channels per device (total of 992 outputs).

## Helpful resources

* A breakout board for the PCA9685 - https://www.adafruit.com/product/815

## Useful info

* The default I2C address for the Adafruit breakout board is 0x40 (aka 64 in decimal).
* The outputs include resistors and can drive most smaller LEDs directly without burning them out.

### Servo tips

WARNING: The servo test examples in the code should be used with caution.  For the sake of code simplicity, there is minimal checking and validation for the servo tests.  

* Every servo has different requirements for timing limits, direction, frequency etc.
* The servo limit values provided in the examples may need to be adjusted to match the servo being tested.
* Make sure all tests have been stopped before connecting a servo to the outputs.
* Do NOT run any of the LED tests while a servo is connected to the outputs.
* Most servos are designed to run at a frequency (PWM update rate) of either 50 or 60 Hz.
* * Some modern high-end digital servos support higher speeds.

Servo position is controlled by pulse-on timing.  A typical servo timing and a good place to start when manufacturer info is not available is as follows.  

* Neutral 0 degrees = ~1.5ms, Clockwise 45 degrees = ~1.0ms, Counter Clockwise 45 degrees = ~2.0ms.

The example UI has some calibration sliders as well as text output that print the results of the output values.  It is a good idea to test these sliders and review the output text values before actually connecting a servo.  Once a servo is connected the sliders can be used to calibrate and test the servos movement.  Be careful not to push the servo beyond its intended range or damage to the gears may occur.  

## Quick Start 

The following is a minimal "quick start" guide to show how to use the class.  There are more complex examples, including some servo control related examples, in the project source code.

**Step 1**: Create a private field to store the object reference:

    /// <summary>
    /// The PWMDriver module #1 instance reference.
    /// </summary>
    private TwoSeven.IoT.ExpansionModule.I2CPWMDriverPCA9685 _PWMDriver1;

**Step 2**: Initialize the object and set the PWM frequency:

    try
    {
        // Initialize the I2C PWM driver module #1.
        _PWMDriver1 = new TwoSeven.IoT.ExpansionModule.I2CPWMDriverPCA9685();
        _PWMDriver1.Initialize(0x40, Windows.Devices.I2c.I2cBusSpeed.FastMode);

        // Set the PWM frequency.
        _PWMDriver1.SetPwmUpdateRate(60);

    }
    catch (Exception ex)
    {
        // LogStatus("ERROR: Failed to initialize the PWM Driver module 1: " + ex.Message);
    }

**Step 3**: Output a PWM signal to one or more channels:

    // Set PWM output to 20% on all channels.
    _PWMDriver1.SetDutyCycle(I2CPWMDriverPCA9685.PwmChannel.ALL, 20); 