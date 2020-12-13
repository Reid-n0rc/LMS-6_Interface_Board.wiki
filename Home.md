# Hardware Versions
## Rev A
Never produced
## Rev B
First production board. Several issues with the PCB were found.
## Rev C
Revisions for Rev C are currently in work
# PCB Assembly
## Rev C PCB Assembly
### Minimal SMT Option
The LMS6 interface can be built with minimal SMT components if desired.
#### USB UART
SMT UART can avoid SMT assembly by using a [SparkFun FTDI Basic Breakout - 5V](https://www.sparkfun.com/products/9716) to replace the SMT components.  If going this route, the following components can be omitted: J3, J4, FB1-FB4, F3, F4, R1-R7, C1-C3, C6, C7, C10, D1, D4, D5, D6, U1, U3

Populate J1 and J8.  These headers have the same connections as the FTDI Basic Breakout - 5V
#### Power Indicator LEDs
Omitting the SMT indicator LEDs will not have any impact on the operation of the interface board.

LMS6 power LED D3 and R12 can be omitted with no impact.
5V power indicator can be omitted as well. This is D2 and R9.

### Required Modifications