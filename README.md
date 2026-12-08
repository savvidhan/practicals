# Embedded Systems Lab (7IT06)

## Quick Practical Exam Revision -- Practicals 1 to 8

**Purpose:** Quick revision of viva questions and simple explanations of
the programs used in the practicals.

> **How to revise:** First read the "Program in simple words" section
> for each practical. Then revise the viva questions. Practical 1 has no
> source code in the supplied manual; its revision is focused on the
> Arduino board, IDE and connections. Practical 7 and 8 are based on the
> code/text supplied in the conversation.

------------------------------------------------------------------------

# PART A -- VIVA QUESTIONS AND ANSWERS

## Practical 1 -- Arduino Uno, Sensors and Arduino IDE

**Title:** Demonstration of Arduino Uno Development Board, Various
Sensors, and Installation of Arduino IDE Software.

1.  **What is Arduino Uno?**\
    Arduino Uno is a microcontroller development board based on the
    ATmega328P.

2.  **Which microcontroller is used in Arduino Uno?**\
    ATmega328P.

3.  **How many digital I/O pins are available on Arduino Uno?**\
    14 digital I/O pins, numbered 0 to 13.

4.  **How many analog input pins are available?**\
    Six analog input pins, A0 to A5.

5.  **What is Arduino IDE?**\
    Arduino IDE is software used to write, compile and upload programs
    to Arduino boards.

6.  **What is the function of the USB cable?**\
    It connects Arduino to the computer for programming and USB power.

7.  **What is an LED?**\
    LED stands for Light Emitting Diode. It is an output device that
    produces light when current flows through it in the correct
    direction.

8.  **Why is a 220-ohm resistor used with an LED?**\
    It limits current and helps protect the LED.

9.  **What is DHT11?**\
    DHT11 is a sensor used to measure temperature and humidity.

10. **What is an OLED display?**\
    OLED stands for Organic Light Emitting Diode. It is a display
    technology in which pixels produce their own light.

11. **What is I2C?**\
    I2C is a serial communication protocol that uses SDA and SCL lines.

12. **Which Arduino Uno pins are used for I2C?**\
    A4 is SDA and A5 is SCL.

13. **What is the function of the microcontroller?**\
    It executes the program and controls the connected input and output
    devices.

14. **What is the purpose of selecting Board and Port in Arduino IDE?**\
    The Board setting selects the target Arduino model, and the Port
    setting selects the connected device's communication port.

15. **What is the difference between an input and an output device?**\
    An input device provides information to the controller; an output
    device receives control signals from the controller.

## Practical 2 -- Display "Hello" on Serial Monitor

**Title:** Write and Upload a Simple Program Using C Language on Arduino
Uno Board to Display "Hello" over the Serial Monitor.

1.  **What is serial communication?**\
    It is a method of transferring data one bit at a time between
    devices.

2.  **What is the Serial Monitor?**\
    It is an Arduino IDE window used to send data to and receive data
    from the Arduino through serial communication.

3.  **Which function initializes serial communication?**\
    `Serial.begin()`.

4.  **What does `Serial.begin(9600)` mean?**\
    It starts serial communication at a baud rate of 9600.

5.  **What is baud rate?**\
    Baud rate is the signaling rate used for serial communication. In
    this practical, it is set to 9600.

6.  **What is the purpose of `Serial.println()`?**\
    It prints data on the Serial Monitor and moves the cursor to the
    next line.

7.  **What is the purpose of `delay(1000)`?**\
    It pauses program execution for 1000 milliseconds, or one second.

8.  **What is the `setup()` function?**\
    It runs once when the Arduino starts or resets.

9.  **What is the `loop()` function?**\
    It runs repeatedly after `setup()` finishes.

10. **How often is "Hello" displayed?**\
    Approximately once every second.

11. **What happens if the Serial Monitor baud rate does not match the
    program?**\
    The received text may appear as unreadable or incorrect characters.

12. **How do you open the Serial Monitor?**\
    Select Tools \> Serial Monitor or press Ctrl + Shift + M.

## Practical 3 -- LED Blinking

**Title:** Write and upload a basic LED blinking program using the C
language on an Arduino Uno board.

1.  **What is an LED?**\
    LED stands for Light Emitting Diode. It emits light when current
    flows through it in the correct direction.

2.  **Which pin is used for the LED in this practical?**\
    Digital pin 13.

3.  **What is GPIO?**\
    GPIO stands for General Purpose Input/Output. These pins can be
    configured as digital inputs or outputs.

4.  **What is the purpose of `pinMode()`?**\
    It configures a pin as INPUT or OUTPUT.

5.  **What does `pinMode(13, OUTPUT)` do?**\
    It configures digital pin 13 as an output pin.

6.  **What does `digitalWrite(13, HIGH)` do?**\
    It sets pin 13 HIGH, turning the connected LED ON.

7.  **What does `digitalWrite(13, LOW)` do?**\
    It sets pin 13 LOW, turning the connected LED OFF.

8.  **What is the purpose of `delay(1000)`?**\
    It pauses the program for one second.

9.  **Why is a 220-ohm resistor used?**\
    It limits current through the LED.

10. **What is the time period of one complete ON-OFF cycle in this
    program?**\
    Two seconds: one second ON and one second OFF.

11. **What happens if the delay is changed to 500 milliseconds?**\
    The LED changes state every half-second and blinks faster.

12. **Why is the `loop()` function used?**\
    It repeatedly executes the instructions, making the LED blink
    continuously.

## Practical 4 -- Push Button Interfacing with LED

**Title:** Write and upload a basic C language code on an Arduino Uno
board for interfacing Push Button with LED.

1.  **What is a push button?**\
    It is a digital input device used to provide a HIGH or LOW signal to
    the Arduino.

2.  **Which pin is connected to the push button?**\
    Digital pin 2.

3.  **Which pin is connected to the LED?**\
    Digital pin 13.

4.  **What is `buttonState`?**\
    It is a variable that stores the current state read from the push
    button.

5.  **What does `digitalRead()` do?**\
    It reads the digital state of an input pin.

6.  **What does `digitalRead(buttonPin)` return?**\
    It reads either HIGH or LOW from the specified digital pin.

7.  **What is the purpose of `if-else`?**\
    It allows the program to choose between two actions based on a
    condition.

8.  **What happens when the button is pressed in this circuit?**\
    The input reads HIGH and the LED turns ON.

9.  **What happens when the button is released?**\
    The input reads LOW and the LED turns OFF.

10. **What is a pull-down resistor?**\
    It keeps an input pin at a defined LOW level when the button is not
    pressed.

11. **Why is a 10k-ohm resistor connected between pin 2 and GND?**\
    It acts as a pull-down resistor and prevents the input from
    floating.

12. **Why is a 220-ohm resistor used with the LED?**\
    It limits current through the LED.

13. **What is the difference between `digitalRead()` and
    `digitalWrite()`?**\
    `digitalRead()` reads a digital input; `digitalWrite()` sets a
    digital output HIGH or LOW.

## Practical 5 -- OLED Display with Sensor Data

**Title:** Demonstrate OLED Display with Arduino Uno for Text and Sensor
Data Visualization.

1.  **What is OLED?**\
    OLED stands for Organic Light Emitting Diode. It is a self-lighting
    display technology.

2.  **Which OLED driver is used in this practical?**\
    SSD1306.

3.  **What is the display resolution?**\
    128 × 64 pixels.

4.  **What is I2C?**\
    I2C is a serial communication protocol using SDA and SCL lines.

5.  **Which Arduino Uno pins are used for I2C?**\
    SDA = A4 and SCL = A5.

6.  **Which libraries are used in the program?**\
    `Wire.h`, `Adafruit_GFX.h`, `Adafruit_SSD1306.h` and `DHT.h`.

7.  **What is the purpose of `Wire.h`?**\
    It provides I2C communication support.

8.  **What is the purpose of `Adafruit_GFX.h`?**\
    It provides graphics and text functions for displays.

9.  **What is the purpose of `Adafruit_SSD1306.h`?**\
    It provides functions to control an SSD1306 OLED display.

10. **What is the purpose of `DHT.h`?**\
    It provides functions to communicate with DHT-series sensors.

11. **Which pin is connected to the DHT11 data line?**\
    Digital pin 2.

12. **What does `dht.readTemperature()` do?**\
    It reads the temperature from the DHT11 sensor in Celsius by
    default.

13. **What does `dht.readHumidity()` do?**\
    It reads the relative humidity from the DHT11 sensor.

14. **What does `display.clearDisplay()` do?**\
    It clears the display buffer before new content is drawn.

15. **What does `display.display()` do?**\
    It sends the buffered content to the physical OLED screen.

16. **What is the I2C address used in this program?**\
    `0x3C`.

17. **How frequently are the readings refreshed in the code?**\
    Every two seconds.

18. **Can a potentiometer be used as an alternative sensor according to
    the manual?**\
    Yes, the manual lists a potentiometer as an alternative analog
    sensor. However, the supplied program specifically reads a DHT11
    sensor.

## Practical 6 -- NTC Thermistor and RG1602A LCD

**Title:** Temperature Measurement and Display Using 4-Pin NTC
Thermistor Temperature Sensor Module and Arduino UNO with RG1602A LCD
Display.

1.  **What is a thermistor?**\
    A thermistor is a resistor whose resistance changes with
    temperature.

2.  **What is NTC?**\
    NTC stands for Negative Temperature Coefficient.

3.  **How does an NTC thermistor behave when temperature increases?**\
    Its resistance decreases.

4.  **Which Arduino analog pin is used for the thermistor output?**\
    A0.

5.  **What is RG1602A?**\
    It is a 16-column by 2-row character LCD display.

6.  **Which library is used to control the LCD?**\
    `LiquidCrystal.h`.

7.  **What does `LiquidCrystal lcd(12, 11, 5, 4, 3, 2)` mean?**\
    It creates an LCD object and assigns the RS, EN, D4, D5, D6 and D7
    pins respectively.

8.  **What does `lcd.begin(16, 2)` do?**\
    It initializes the LCD as a 16-column, 2-row display.

9.  **What is the purpose of `analogRead(A0)`?**\
    It reads the analog value from pin A0.

10. **What is the range of Arduino Uno's 10-bit analog reading?**\
    0 to 1023.

11. **Why are multiple analog samples taken?**\
    To calculate an average reading and reduce the effect of small
    fluctuations.

12. **What is the purpose of `samples = 5`?**\
    It specifies that five analog readings are taken for averaging.

13. **What is the purpose of the series resistor?**\
    It forms a voltage divider with the thermistor so the analog voltage
    can be measured.

14. **What is the Beta coefficient?**\
    It is a thermistor parameter used in the resistance-temperature
    calculation.

15. **What does `log()` do in the calculation?**\
    It calculates the natural logarithm.

16. **What does `lcd.setCursor()` do?**\
    It sets the position where the next text will be printed.

17. **What does `lcd.print(steinhart, 1)` do?**\
    It displays the temperature value with one digit after the decimal
    point.

18. **What does `lcd.clear()` do?**\
    It clears the LCD display.

19. **What is the purpose of the potentiometer on the LCD?**\
    It adjusts the LCD contrast.

20. **How often does the program refresh the display?**\
    Approximately every one second.

## Practical 7 -- Semaphore for Serial Monitor Access Control

**Title:** Demonstration of Semaphore for Serial Monitor Access Control
using Arduino.

1.  **What is a semaphore?**\
    A semaphore is a synchronization mechanism used to control access to
    shared resources.

2.  **Why is a semaphore used?**\
    It helps coordinate tasks and prevent conflicting access to shared
    resources.

3.  **What is a binary semaphore?**\
    A semaphore that has two possible states or values: available (1)
    and unavailable (0).

4.  **What is a counting semaphore?**\
    A semaphore that can maintain a count of available resources.

5.  **What is FreeRTOS?**\
    FreeRTOS is a real-time operating system kernel used to run and
    manage tasks on microcontrollers.

6.  **What is a task?**\
    A task is an independently scheduled unit of execution managed by
    the operating system.

7.  **What is mutual exclusion?**\
    It means only one task at a time is allowed to access a shared
    resource.

8.  **What is a race condition?**\
    It is a situation where the result depends on the unpredictable
    timing or order of concurrent operations.

9.  **What is a critical section?**\
    It is a part of a program that accesses a shared resource and must
    be protected from conflicting access.

10. **What does `xSemaphoreCreateBinary()` do?**\
    It creates a binary semaphore.

11. **Why is `xSemaphoreGive()` used after creating the semaphore in
    this program?**\
    A newly created binary semaphore is initially empty, so
    `xSemaphoreGive()` makes it available to the first task.

12. **What does `xSemaphoreTake()` do?**\
    It attempts to take the semaphore. If it is unavailable, the task
    waits according to the specified timeout.

13. **What does `portMAX_DELAY` mean here?**\
    It means the task can wait indefinitely for the semaphore to become
    available.

14. **What does `xTaskCreate()` do?**\
    It creates a task and adds it to the FreeRTOS scheduler.

15. **What does `vTaskDelay()` do?**\
    It suspends the current task for a specified number of ticks.

16. **What is `portTICK_PERIOD_MS`?**\
    It represents the duration of one RTOS tick in milliseconds.

17. **Why do Task 1 and Task 2 use the same semaphore?**\
    To ensure that only one task at a time accesses the Serial Monitor.

18. **When should a task give the semaphore back?**\
    After it has finished using the shared resource.

19. **Does this practical use a binary or counting semaphore?**\
    It uses a binary semaphore.

20. **What is the role of `loop()` in this practical?**\
    The manual says it is not used for the main work because FreeRTOS
    tasks take over control.

21. **What does `for(;;)` mean?**\
    It creates an infinite loop.

22. **Will the exact order of Task 1 and Task 2 output always be
    identical?**\
    Not necessarily. The actual order depends on task scheduling and
    timing.

## Practical 8 -- IPC Simulation Using Arduino and Serial Monitor

**Title:** Demonstration of Inter-Process Communication (IPC) Simulation
Using Arduino and Serial Monitor.

1.  **What is the full form of IPC?**\
    Inter-Process Communication.

2.  **What is IPC?**\
    IPC is a mechanism that allows processes to communicate, exchange
    data and synchronize their actions.

3.  **Why is IPC required?**\
    It is required for data exchange, coordination and synchronization
    between processes.

4.  **Name some IPC mechanisms.**\
    Pipes, message queues, semaphores and shared memory.

5.  **Which communication method is used in this practical?**\
    Serial communication.

6.  **What is serial communication?**\
    It is a method of transferring data one bit at a time.

7.  **Who acts as the sender in this practical?**\
    The user sending messages through the Serial Monitor.

8.  **Who acts as the receiver?**\
    Arduino, which reads and responds to the received messages.

9.  **What is the baud rate used in this program?**\
    The supplied program does not set a baud rate explicitly; it calls
    `Serial.begin(9600)`, so the baud rate is 9600.

10. **What does `Serial.available()` do?**\
    It checks whether incoming serial data is available.

11. **What does `Serial.readStringUntil('\\n')` do?**\
    It reads incoming characters until a newline character is received.

12. **What is the purpose of `trim()`?**\
    It removes leading and trailing whitespace from a string.

13. **What is the purpose of `processData()`?**\
    It checks the received command and returns the appropriate response.

14. **What happens when the user enters `hello`?**\
    Arduino responds with `Hi there!`.

15. **What happens when the user enters `time`?**\
    Arduino responds with the elapsed milliseconds returned by
    `millis()`.

16. **What happens when the user enters `bye`?**\
    Arduino responds with `Goodbye!`.

17. **What happens when the user enters an unknown command?**\
    Arduino responds with `Unknown command!`.

18. **What does `equalsIgnoreCase()` do?**\
    It compares two strings without considering uppercase or lowercase
    differences.

19. **What does `millis()` return?**\
    It returns the number of milliseconds since the Arduino program
    started.

20. **Is this a real operating-system-level IPC implementation?**\
    No. It is a simplified simulation of message exchange using Arduino
    serial communication.

21. **Does the supplied Practical 8 code create FreeRTOS tasks?**\
    No. The code does not create FreeRTOS tasks, even though the manual
    lists the FreeRTOS library in its requirements.

------------------------------------------------------------------------

# PART B -- PROGRAM EXPLANATIONS IN SIMPLE WORDS

## Practical 1 -- Arduino Uno, Sensors and Arduino IDE

**Important:** The supplied Practical 1 manual does not contain a
source-code program. It is a hardware introduction and interfacing
practical.

### What happens in this practical?

1.  Install Arduino IDE on the computer.
2.  Connect Arduino Uno to the computer using the USB cable.
3.  Select **Tools \> Board \> Arduino Uno**.
4.  Select the correct COM port using **Tools \> Port**.
5.  Identify the main parts and pins of Arduino Uno.
6.  Connect the LED, DHT11 sensor and OLED display as described in the
    manual.

### Connections to remember

  Component     Arduino connection
  ------------- ---------------------------------
  LED anode     Pin 13 through 220-ohm resistor
  LED cathode   GND
  DHT11 VCC     5V
  DHT11 GND     GND
  DHT11 Data    Digital pin 2
  OLED VCC      5V
  OLED GND      GND
  OLED SDA      A4
  OLED SCL      A5

### Main idea

Arduino is the controller. It can receive information from sensors and
control output devices such as LEDs and displays.

## Practical 2 -- Display "Hello" on Serial Monitor

### Program

``` cpp
void setup()
{
    Serial.begin(9600);
}

void loop()
{
    Serial.println("Hello");
    delay(1000);
}
```

### Explanation in simple words

-   `void setup()` -- Runs only once when Arduino starts.
-   `Serial.begin(9600)` -- Starts serial communication at 9600 baud.
-   `void loop()` -- Runs repeatedly.
-   `Serial.println("Hello")` -- Prints Hello on the Serial Monitor.
-   `delay(1000)` -- Waits for one second.

### Program flow

1.  Arduino starts.
2.  Serial communication is initialized.
3.  Arduino prints `Hello`.
4.  It waits for one second.
5.  It prints `Hello` again.
6.  The process repeats continuously.

**Remember:** `setup()` runs once; `loop()` runs repeatedly.

## Practical 3 -- LED Blinking

### Program

``` cpp
void setup()
{
    pinMode(13, OUTPUT);
}

void loop()
{
    digitalWrite(13, HIGH);
    delay(1000);

    digitalWrite(13, LOW);
    delay(1000);
}
```

### Explanation in simple words

-   `pinMode(13, OUTPUT)` -- Makes pin 13 an output pin.
-   `digitalWrite(13, HIGH)` -- Turns the LED ON.
-   `delay(1000)` -- Keeps it ON for one second.
-   `digitalWrite(13, LOW)` -- Turns the LED OFF.
-   `delay(1000)` -- Keeps it OFF for one second.

### Program flow

1.  Configure pin 13 as OUTPUT.
2.  Turn LED ON.
3.  Wait one second.
4.  Turn LED OFF.
5.  Wait one second.
6.  Repeat.

**Remember:** HIGH = ON, LOW = OFF. One complete ON-OFF cycle takes
about two seconds.

## Practical 4 -- Push Button with LED

### Program

``` cpp
int buttonPin = 2;
int ledPin = 13;
int buttonState = 0;

void setup()
{
    pinMode(buttonPin, INPUT);
    pinMode(ledPin, OUTPUT);
}

void loop()
{
    buttonState = digitalRead(buttonPin);

    if (buttonState == HIGH)
    {
        digitalWrite(ledPin, HIGH);
    }
    else
    {
        digitalWrite(ledPin, LOW);
    }
}
```

### Explanation in simple words

-   `buttonPin = 2` -- The push button is connected to pin 2.
-   `ledPin = 13` -- The LED is connected to pin 13.
-   `buttonState = 0` -- Variable used to store the button state.
-   `pinMode(buttonPin, INPUT)` -- Sets pin 2 as an input.
-   `pinMode(ledPin, OUTPUT)` -- Sets pin 13 as an output.
-   `digitalRead(buttonPin)` -- Reads whether the button input is HIGH
    or LOW.
-   `if (buttonState == HIGH)` -- Checks whether the button is pressed.
-   `digitalWrite(ledPin, HIGH)` -- Turns the LED ON.
-   `else` -- Runs when the button input is not HIGH.
-   `digitalWrite(ledPin, LOW)` -- Turns the LED OFF.

### Program flow

1.  Arduino reads the push button.
2.  If the button is pressed, input becomes HIGH and LED turns ON.
3.  If the button is released, input becomes LOW and LED turns OFF.
4.  This check repeats continuously.

### Connections to remember

-   Button to 5V and digital pin 2.
-   10k-ohm pull-down resistor between pin 2 and GND.
-   LED anode to pin 13 through 220-ohm resistor.
-   LED cathode to GND.

**Remember:** `digitalRead()` reads an input; `digitalWrite()` controls
an output.

## Practical 5 -- OLED Display with DHT11 Sensor

### Main code sections

``` cpp
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <DHT.h>
```

These lines include the libraries required for I2C communication, OLED
graphics/display control and DHT sensor communication.

``` cpp
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1
```

These lines define the OLED screen dimensions and reset setting.

``` cpp
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);
```

Creates the OLED display object with a 128 × 64 resolution and I2C
communication.

``` cpp
#define DHTPIN 2
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);
```

Sets the DHT11 data pin to digital pin 2 and creates the sensor object.

### Setup function

-   `Serial.begin(9600)` -- Starts serial communication.
-   `display.begin(..., 0x3C)` -- Initializes the OLED at I2C address
    `0x3C`.
-   `display.clearDisplay()` -- Clears the display buffer.
-   `display.setTextSize(1)` -- Sets text size.
-   `display.setTextColor(SSD1306_WHITE)` -- Sets text color.
-   `display.setCursor(0, 0)` -- Sets the starting text position.
-   `display.println()` -- Adds text to the display buffer.
-   `display.display()` -- Shows the buffered content on the physical
    OLED.
-   `delay(2000)` -- Displays the welcome screen for two seconds.
-   `dht.begin()` -- Initializes the DHT11 sensor.

### Loop function

-   `dht.readTemperature()` -- Reads temperature.
-   `dht.readHumidity()` -- Reads humidity.
-   `display.clearDisplay()` -- Clears the old display content.
-   `display.setCursor(0, 0)` -- Sets the starting position.
-   `display.print()` / `display.println()` -- Adds sensor values and
    text.
-   `display.display()` -- Updates the physical OLED screen.
-   `delay(2000)` -- Waits two seconds before the next update.

### Program flow

1.  Initialize the OLED.
2.  Display a welcome message.
3.  Initialize DHT11.
4.  Read temperature and humidity.
5.  Clear the previous display.
6.  Display the latest readings.
7.  Wait two seconds and repeat.

**Remember:** SDA = A4, SCL = A5, DHT11 data = D2, OLED address =
`0x3C`.

## Practical 6 -- NTC Thermistor with 16×2 LCD

### Important code sections

``` cpp
#include <LiquidCrystal.h>
LiquidCrystal lcd(12, 11, 5, 4, 3, 2);
```

-   Includes the LCD library.
-   Creates an LCD object.
-   Pin order is RS, EN, D4, D5, D6 and D7.

``` cpp
const int thermistorPin = A0;
const int seriesResistor = 10000;
const int nominalResistance = 10000;
const int nominalTemperature = 25;
const int betaCoefficient = 3950;
const int samples = 5;
```

These variables store the thermistor input pin and the values used in
the temperature calculation. The program takes five analog samples.

### Setup function

``` cpp
lcd.begin(16, 2);
lcd.print("Temp: ");
delay(2000);
```

-   Initializes the LCD as 16 columns and 2 rows.
-   Prints the initial text.
-   Waits two seconds.

### Loop function explained

``` cpp
float average = 0;
```

Creates a variable to store the average analog reading.

``` cpp
for (int i = 0; i < samples; i++)
{
    average += analogRead(thermistorPin);
    delay(10);
}
average /= samples;
```

-   Reads the analog value five times.
-   Adds the readings.
-   Divides the total by five to get the average.

``` cpp
float resistance = seriesResistor / ((1023.0 / average) - 1);
```

Uses the averaged analog reading and series resistor value to calculate
thermistor resistance according to the voltage-divider formula used in
the program.

### Temperature calculation

``` cpp
float steinhart;
steinhart = resistance / nominalResistance;
steinhart = log(steinhart);
steinhart /= betaCoefficient;
steinhart += 1.0 / (nominalTemperature + 273.15);
steinhart = 1.0 / steinhart;
steinhart -= 273.15;
```

In simple words:

1.  Compare the calculated resistance with the nominal resistance.
2.  Calculate the natural logarithm using `log()`.
3.  Divide by the Beta coefficient.
4.  Add the reference-temperature term.
5.  Take the reciprocal.
6.  Subtract 273.15 to convert Kelvin to Celsius.

**Note for accuracy:** The manual calls this the Steinhart-Hart
equation, but the code shown uses the simplified Beta-coefficient
thermistor equation. For the practical exam, understand and explain the
calculation as written in the code.

### Display section

``` cpp
lcd.clear();
lcd.setCursor(0, 0);
lcd.print("Temp:");
lcd.setCursor(6, 0);
lcd.print(steinhart, 1);
lcd.print(" C");
delay(1000);
```

-   Clears the LCD.
-   Places the cursor at the first row.
-   Prints `Temp:`.
-   Moves the cursor to column 6.
-   Displays temperature with one decimal place.
-   Prints the Celsius symbol as `C`.
-   Waits one second before updating again.

### Connections to remember

  -----------------------------------------------------------------------
  LCD / Thermistor pin                Arduino connection
  ----------------------------------- -----------------------------------
  Thermistor VCC                      5V

  Thermistor GND                      GND

  Thermistor Analog Output            A0

  LCD VSS                             GND

  LCD VDD                             5V

  LCD RS                              12

  LCD EN                              11

  LCD D4                              5

  LCD D5                              4

  LCD D6                              3

  LCD D7                              2

  LCD RW                              GND

  LCD VO                              Contrast potentiometer wiper /
                                      specified contrast connection
  -----------------------------------------------------------------------

**Remember:** NTC resistance decreases when temperature increases. LCD =
16 columns × 2 rows.

## Practical 7 -- Semaphore for Serial Monitor Access Control

### Main code sections

``` cpp
#include <Arduino_FreeRTOS.h>
#include <semphr.h>
```

-   Includes the FreeRTOS library.
-   Includes semaphore functions.

``` cpp
SemaphoreHandle_t xSerialSemaphore;
```

Declares a handle used to refer to the semaphore.

``` cpp
void Task1(void *pvParameters);
void Task2(void *pvParameters);
```

Declares the two task functions before they are used.

### Setup function

``` cpp
Serial.begin(9600);
```

Starts serial communication at 9600 baud.

``` cpp
xSerialSemaphore = xSemaphoreCreateBinary();
```

Creates a binary semaphore.

``` cpp
xSemaphoreGive(xSerialSemaphore);
```

Makes the semaphore available so the first task can take it.

``` cpp
xTaskCreate(Task1, "Task 1", 128, NULL, 1, NULL);
xTaskCreate(Task2, "Task 2", 128, NULL, 1, NULL);
```

Creates two FreeRTOS tasks named Task 1 and Task 2.

### Loop function

``` cpp
void loop()
{
    // Not used with FreeRTOS, tasks take over control
}
```

The practical's main work is performed by FreeRTOS tasks rather than by
the normal Arduino loop.

### Task 1 and Task 2

Both tasks follow the same basic sequence:

1.  Enter an infinite loop using `for(;;)`.
2.  Try to take the semaphore using `xSemaphoreTake()`.
3.  If the semaphore is obtained, print a message to Serial Monitor.
4.  Wait for one second using `vTaskDelay()`.
5.  Print that the task is done.
6.  Give the semaphore back using `xSemaphoreGive()`.
7.  Wait before trying again.

### Important statements

-   `xSemaphoreTake(xSerialSemaphore, portMAX_DELAY)` -- Waits until the
    semaphore is available.
-   `pdTRUE` -- Indicates the semaphore was successfully taken.
-   `Serial.println()` -- Prints the task's message.
-   `vTaskDelay(1000 / portTICK_PERIOD_MS)` -- Delays the task for
    approximately one second.
-   `xSemaphoreGive()` -- Releases the semaphore so another task can use
    the shared resource.
-   `for(;;)` -- Runs the task continuously.

### Program flow

Task 1 and Task 2 both request the same semaphore. Only the task that
obtains it can print its protected messages. After it gives the
semaphore back, another task can obtain it.

**Remember:** Create = `xSemaphoreCreateBinary()`, take =
`xSemaphoreTake()`, release = `xSemaphoreGive()`, create task =
`xTaskCreate()`.

## Practical 8 -- IPC Simulation Using Arduino and Serial Monitor

### Setup function

``` cpp
void setup()
{
    Serial.begin(9600);
    Serial.println("IPC Simulation Started");
    Serial.println("Type a message and press Enter:");
}
```

-   Starts serial communication at 9600 baud.
-   Prints the IPC simulation start message.
-   Asks the user to enter a message.

### Loop function

``` cpp
if (Serial.available() > 0)
```

Checks whether the user has sent any data through the Serial Monitor.

``` cpp
String receivedData = Serial.readStringUntil('\n');
```

Reads the incoming message until the Enter/newline character.

``` cpp
receivedData.trim();
```

Removes unwanted spaces from the beginning and end of the received text.

``` cpp
Serial.print("Sender (Process 1) sent: ");
Serial.println(receivedData);
```

Displays the message received from the sender.

``` cpp
String response = processData(receivedData);
```

Sends the received message to the `processData()` function and stores
its response.

``` cpp
Serial.print("Receiver (Process 2) responded: ");
Serial.println(response);
```

Displays the receiver's response.

``` cpp
Serial.println("\nType next message:");
```

Asks the user to enter another message.

### `processData()` function

``` cpp
String processData(String input)
```

This function receives a string and returns a string response.

``` cpp
if (input.equalsIgnoreCase("hello"))
{
    return "Hi there!";
}
```

If the input is hello, it returns Hi there!.

``` cpp
else if (input.equalsIgnoreCase("time"))
{
    return String("Current millis: ") + millis();
}
```

If the input is time, it returns the elapsed time in milliseconds.

``` cpp
else if (input.equalsIgnoreCase("bye"))
{
    return "Goodbye!";
}
```

If the input is bye, it returns Goodbye!.

``` cpp
else
{
    return "Unknown command!";
}
```

For any other command, it returns Unknown command!.

### Program flow

1.  Arduino starts serial communication.
2.  User types a message in Serial Monitor.
3.  Arduino checks whether data is available.
4.  Arduino reads and trims the message.
5.  Arduino passes the message to `processData()`.
6.  The function checks the command and prepares a response.
7.  Arduino displays the response.
8.  The program waits for the next message.

### Commands to remember

  Sender input      Receiver response
  ----------------- -----------------------
  `hello`           `Hi there!`
  `time`            `Current millis: ...`
  `bye`             `Goodbye!`
  Any other input   `Unknown command!`

**Important distinction:** This practical is a simplified IPC
simulation. The user acts as the sender and Arduino acts as the
receiver. The supplied Practical 8 program does not create actual
operating-system processes or FreeRTOS tasks, even though FreeRTOS is
listed in the requirements.

------------------------------------------------------------------------

# PART C -- LAST-MINUTE QUICK REVISION

## Important pins and connections

  -----------------------------------------------------------------------
  Practical                           Important pin / connection
  ----------------------------------- -----------------------------------
  1                                   LED D13; DHT11 data D2; OLED SDA
                                      A4, SCL A5

  2                                   Serial Monitor at 9600 baud

  3                                   LED D13

  4                                   Button D2; LED D13; 10k-ohm
                                      pull-down

  5                                   OLED SDA A4, SCL A5; DHT11 data D2;
                                      I2C address 0x3C

  6                                   Thermistor analog output A0; LCD RS
                                      12, EN 11, D4 5, D5 4, D6 3, D7 2

  7                                   Serial at 9600; binary semaphore;
                                      Task 1 and Task 2

  8                                   Serial at 9600; sender = user;
                                      receiver = Arduino
  -----------------------------------------------------------------------

## Important Arduino functions

  Function                     Remember it as
  ---------------------------- -------------------------------------
  `setup()`                    Runs once
  `loop()`                     Repeats continuously
  `pinMode()`                  Sets pin direction
  `digitalWrite()`             Sets output HIGH or LOW
  `digitalRead()`              Reads digital input
  `analogRead()`               Reads analog input
  `delay()`                    Pauses program in milliseconds
  `Serial.begin()`             Starts serial communication
  `Serial.print()`             Prints without automatic new line
  `Serial.println()`           Prints and moves to next line
  `Serial.available()`         Checks incoming serial data
  `Serial.readStringUntil()`   Reads serial text until a character
  `millis()`                   Milliseconds since program started
  `lcd.begin()`                Initializes character LCD
  `lcd.setCursor()`            Sets LCD cursor position
  `lcd.clear()`                Clears LCD
  `display.display()`          Sends buffer to OLED
  `dht.readTemperature()`      Reads temperature
  `dht.readHumidity()`         Reads humidity

## One-line concepts to memorize

-   **Arduino Uno:** Microcontroller board based on ATmega328P.
-   **GPIO:** General Purpose Input/Output.
-   **Serial communication:** Transfers data one bit at a time.
-   **Baud rate:** Serial signaling rate; these serial practicals use
    9600.
-   **I2C:** Two-wire serial protocol using SDA and SCL.
-   **OLED:** Self-lighting display technology.
-   **DHT11:** Temperature and humidity sensor.
-   **NTC:** Resistance decreases when temperature increases.
-   **LCD RG1602A:** 16-column, 2-row character display.
-   **Semaphore:** Synchronization mechanism for controlling access to
    shared resources.
-   **FreeRTOS:** Real-time operating system kernel for
    microcontrollers.
-   **IPC:** Inter-Process Communication; enables processes to exchange
    data and coordinate.

## Before entering the practical exam

-   [ ] Remember the aim and working principle of each practical.
-   [ ] Revise the important code statements and their functions.
-   [ ] Remember the Arduino pin connections.
-   [ ] Remember the expected output.
-   [ ] Be able to explain what happens inside `setup()` and `loop()`.
-   [ ] For Practical 7, remember semaphore create, take and give.
-   [ ] For Practical 8, remember sender, receiver and the four
    commands.
-   [ ] Check the selected Arduino board, COM port and Serial Monitor
    baud rate when performing the practical.

------------------------------------------------------------------------

**End of revision notes -- Embedded System Lab (7IT06).**
