Welcome to the I2CPWMDriverPCA9685 wiki!

## Helpful resources

* A breakout board for the PCA9685 - https://www.adafruit.com/product/815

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