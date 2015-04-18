Unit testing is done with a modified version of the [Unity unit testing framework](https://github.com/ThrowTheSwitch/Unity). You can find a Unity tutorial [here](http://throwtheswitch.squarespace.com/white-papers/unity-intro.html) and a printable list of all the options [here](https://github.com/ThrowTheSwitch/Unity/blob/master/docs/Unity%20Summary.pdf?raw=true).

In order to work more efficiently with libpropeller we've made some changes to the original Unity:

1. The execution time of the testing is timed and reported (up to ~53 seconds).
2. A `0xFF 0x00 0xNN` sequence where N is the number of failed tests is returned (this allows for `propeller-load` to quit with the `-q` option).
3. Unit tests are implemented as static functions in the `UnityTests` class in a `*.tests.h` file.

The change of unity to a C++ testing framework is the largest change. In addition to reducing the code size a bit it allows for tested classes to make `UnityTests` a `friend` which allows for testing of private functions.

All tests must run on the standard unit testing platform. This is defined with the pinout given in [Unit Tester pins](https://github.com/libpropeller/libpropeller/blob/master/libpropeller/board/board_unit_tester.h). For now, it's a Quickstart board built by SRLM:

![libpropeller unit testing board](https://github.com/libpropeller/libpropeller/raw/master/libpropeller/unity_tools/unit_tester.JPG)

You can run all the unit tests at once with the `./run_all_tests` command. Tests take about a minute and a half to run. With this command you get a nice output at the end that summarizes the results. Here is a run that doesn't pass:

```
**************************************
Folders ignored:
--- board
--- max8819
--- elum
--- c++allocate
--- fullduplexserial
--- quadrature_encoder
--- unity_tools
--- vnh2sp30
pcf8523:            13 Tests 0 Failures 2 Ignored
eeprom:             7 Tests 0 Failures 0 Ignored
gcc:                45 Tests 0 Failures 0 Ignored
pwm32:              12 Tests 0 Failures 0 Ignored
pin:                4 Tests 0 Failures 0 Ignored
mcp3208:            8 Tests 6 Failures 0 Ignored
stopwatch:          4 Tests 0 Failures 0 Ignored
numbers:            62 Tests 0 Failures 0 Ignored
scheduler:          10 Tests 0 Failures 0 Ignored
sd:                 43 Tests 0 Failures 0 Ignored
gpsparser:          error: load failed
serial:             48 Tests 0 Failures 0 Ignored
i2c:                error: load failed
pulsewidthreader:   7 Tests 1 Failures 0 Ignored
max17048:           error: load failed
pwm2:               3 Tests 0 Failures 0 Ignored
ms5611:             9 Tests 0 Failures 0 Ignored
**************************************
FAIL
```

The unit tester pins are assigned as follows:

|Pin|Function|
|---|-----|
|0|I2C SCL|
|1|I2C SDA|
|2|MCP3208 |
|3|MCP3208 |
|4|MCP3208 |
|5|SQW Wave|
|6||
|7||
|8||
|9||
|10|SD DO|
|11|SD CLK|
|12|SD DI|
|13|SD CS|
|14||
|15||
|16||
|17||
|18|Connected to P19 via a 10k resistor|
|19|Connected to P18 via a 10k resistor|
|20|Connected to P21 via a 10k resistor|
|21|Connected to P22 via a 10k resistor|
|22||
|23||
|24||
|25||
|26||
|27||
|28|EEPROM SCL|
|29|EEPROM SDA|
|30|USB (not for testing)|
|31|USB (not for testing)|

	

The MCP3208 is connected as follows:

| Channel | Voltage |
|---------|---------|
| 0 | |
| 1 | |
| 2 | |
| 3 | |
| 4 | 5v /2 |
| 5 | 3.3v / 2 |
| 6 | GND |
| 7 | 3.3v |
