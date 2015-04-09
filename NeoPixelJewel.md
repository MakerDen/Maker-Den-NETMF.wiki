#Netduino Plus 2 and NeoPixel Jewel Wiring Instructions



Ideally you should solder the wires to the back of the Jewel otherwise ensure there is good electrical contact and use some sticky tape on the back of the Jewel to hold the wires in place.  **It's really important to ensure no wires poking out the front of the Jewel are touching and shorting out the circuit**.

### Wiring Diagram



![](https://github.com/MakerDen/IoT-Maker-Den-NETMF/wiki/NetduinoNeoPixelWiring.jpg)

##Maker Den Project

**Next ensure you have the latest version of the Maker Den project from Github.  Either resync your clone or Download ZIP**

If you have been following the Maker Den Lab Guide then ensure

1. StartNetworkServices("**your device id**", **true**, "**your email address**");
2. After the StartNetworkServices and before the first using statement add
	- **using (NeoPixelJewelRun jewel = new NeoPixelJewelRun("jewel"))**
3. When you've updated your code then it should look similar to the code below.
4. Ensure the Netduino is connected to the PC using the USB cable and the Ethernet cable is plugged in to the Netduino and there is an active Internet connection.
5. Deploy your code to the Netduino.
5. Give it 30 seconds for the Netduino to restart and connect to the Internet and then the NeoPixel Jewel should light up with a series of colour patterns.  Feel free to create your own patterns in the **NeoPixelJewelRun.cs** found in the Coatsy.MicroFramework project under \NeoPixel\Jewel.


<a href="https://www.youtube.com/embed/krNViqufGW4" target="_blank">Watch the Netudino Plus 2 and NeoPixel Jewel in action on YouTube</a>

### Program.cs

Your Program.cs file in the MakerDen project should look similar to this code.


        using Coatsy.Netduino.NeoPixel.Jewel;
        using Glovebox.Adafruit.Mini8x8Matrix;
        using Glovebox.MicroFramework.Sensors;
        using Glovebox.Netduino.Actuators;
        using Glovebox.Netduino.Sensors;
        using Microsoft.SPOT;
        using SecretLabs.NETMF.Hardware.NetduinoPlus;
        using System.Threading;

        namespace MakerDen {
            public class Program : MakerBaseIoT {

                public static void Main() {
                    // main code marker

                    StartNetworkServices("emul", true, "your email address");

                    using (NeoPixelJewelRun jewel = new NeoPixelJewelRun("jewel"))
                    using (SensorTemp temp = new SensorTemp(Pins.GPIO_PIN_D8, 10000, "temp01"))
                    using (SensorLight light = new SensorLight(AnalogChannels.ANALOG_PIN_A0, 1000, "light01"))
                    using (rgb = new RgbLed(Pins.GPIO_PIN_D3, Pins.GPIO_PIN_D5, Pins.GPIO_PIN_D6, "rgb01")) {

                        temp.OnBeforeMeasurement += OnBeforeMeasure;
                        temp.OnAfterMeasurement += OnMeasureCompleted;

                        light.OnBeforeMeasurement += OnBeforeMeasure;
                        light.OnAfterMeasurement += OnMeasureCompleted;

                        Thread.Sleep(Timeout.Infinite);
                    }
                }
            }
        }