## Dhanish · Electronics and communication engineering

I build FPGA debugging tools, simulate rover navigation and develop software for students. I like working on questions I can test, from the clock cycle that loses a sample to the route a rover should refuse.

### Three demos you can run in a browser

Download a demo and open the HTML file locally. All three use recorded or sample data. If the FPGA lab opens as source text, save it as `S4.html` first.

| Project | Try this | Look inside |
| --- | --- | --- |
| **[FaultScope Rewind](https://github.com/DhanishRam/faultscope-rewind)**<br>SystemVerilog · AXI · FPGA | [Download the failure lab](https://github.com/DhanishRam/faultscope-rewind/raw/refs/heads/main/S4.html). Advance write data by one clock and see why row 65 survives. | [AXI writer](https://github.com/DhanishRam/faultscope-rewind/blob/main/rtl/hp_overlap.sv) · [Verification](https://github.com/DhanishRam/faultscope-rewind/blob/main/docs/s4-verification.md) |
| **[SELENE 5.0](https://github.com/DhanishRam/selene-lunar-rover)**<br>MATLAB · Simulink · ROS 2 | [Download the rover replay](https://github.com/DhanishRam/selene-lunar-rover/releases/download/v5.0.0/SELENE-v5.0-replay.html). Follow a six-wheel rover through a turn from three camera angles. | [Why 58 of 100 routes were refused](https://github.com/DhanishRam/selene-lunar-rover/blob/main/documentation/NATIVE5.md) |
| **[Jarvis Study Desk](https://github.com/DhanishRam/Jarvis-Study-Desk)**<br>Tauri · Rust · JavaScript | [Download the study preview](https://github.com/DhanishRam/Jarvis-Study-Desk/releases/download/v0.5.0/Study-Desk-Preview.html). Try a quiz on a sample reading, then open Exam prep. | [Architecture](https://github.com/DhanishRam/Jarvis-Study-Desk/blob/main/docs/architecture.md) · [Upstream credits](https://github.com/DhanishRam/Jarvis-Study-Desk#credits-and-license) |

### From first circuits to larger systems

My early Verilog exercises cover [memory buses](https://github.com/DhanishRam/RAM-Design-in-Verilog), [registered reads](https://github.com/DhanishRam/Parameterized-RAM-Verilog), [Hamming codes](https://github.com/DhanishRam/Error-Detection-and-Correction-using-Hamming-Code) and [state machines](https://github.com/DhanishRam/FSM-Based-Elevator-Controller). Those same questions about timing, storage and fault handling come up in FaultScope.

For embedded systems, [MotorGuard X](https://github.com/DhanishRam/motorguard-x-f3) explores a practical measurement problem. Can a pump monitor distinguish a stopped motor from a failed sensor? The project includes three Altium board designs and a simulation lab.

If you try a demo, I’d welcome an issue with what you expected, what happened and how to reproduce it.
