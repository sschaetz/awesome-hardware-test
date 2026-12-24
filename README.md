# awesome-hardware-test :robot:
A curated list of awesome hardware test projects

### Test Execution Engines
- [crappy](https://github.com/LaboratoireMecaniqueLille/crappy) stands for Command and Real-time Acquisition in Parallelized PYthon - a framework to control hardware tests
- [exclave](https://github.com/exclave/exclave) - a factory test infrastructure, written in Rust
- [Flojoy Studio](https://github.com/flojoy-ai/studio) - Flojoy Studio is a desktop visual scripting IDE for running Python scripts - primarily for DAQ, test benches, robotics control, and no-code embedded systems
- [htf](https://docs.hilster.io/htf/latest/) - a hardware testing framework for automated tests, continuous integration, continuous delivery and end-of-line tests, written in Python and certified for ISO/TR 80002-2 (medical devices)
- [HardPy](https://github.com/everypinio/hardpy) - a python library for creating pytest based test benches for devices, running them through a browser, and storing the results in a database
- [Jumpstarter](https://github.com/jumpstarter-dev/jumpstarter) - a hardware-in-the-loop testing framework for cloud-native CI/CD pipelines with a Python client library and driver ecosystem
- [labgrid](https://github.com/labgrid-project/labgrid) - embedded board control library from Pengutronix, focused on testing/automation with a remote control layer and a pytest plugin, focussed on embedded Linux boards
- [mats](https://github.com/slightlynybbled/mats) - a hardware-oriented test environment intended for production testing in a manufacturing environment
- [octoprobe](https://github.com/octoprobe/octoprobe) allows to automatically test various micropython boards against various gadgets.
- [openhtf](https://github.com/google/openhtf) - the open-source hardware testing framework, Google affiliated
- [robotframework](https://github.com/robotframework/robotframework) - a generic open source automation framework for acceptance testing, acceptance test driven development (ATDD), and robotic process automation (RPA)
- [Semi-ATE](https://github.com/Semi-ATE/Semi-ATE) - tester- and instrument-agnostic framework for semiconductor ATE / ASIC testing projects
- [sopic](https://github.com/FeetMe/sopic/) - a helper library for a test station in a production line
- [TreeATE](https://github.com/WilliamYinwei/TreeATE) (chinese language) - An open source software tool platform dedicated to the automation of factory or semi-finished product testing
- [PyFixate](https://github.com/PyFixate/Fixate) - a framework for hardware test fixtures and automatic test environments 
- [pytest-embedded](https://github.com/espressif/pytest-embedded) - A pytest plugin that designed for embedded testing


### Test Database & Analytics (Commercial)
- [TofuPilot](https://www.tofupilot.com/) - A plug-and-play database and analytics for hardware tests, featuring native Pytest and OpenHTF integration, with an open-source client and API for custom implementations
- [StandCloud](https://standcloud.io/) - Platform that turns hardware test results into production insights: track yield over time, trace every device by serial number, analyze failures, monitor test-stand fleets, and export data via CSV/API.
- [yieldHUB](https://www.yieldhub.com) - Analytics platform for semiconductor test

### Instrument Interface
- [PyMeasure](https://github.com/pymeasure/pymeasure) - scientific measurement library wrapping SCPI/GPIB/USB instruments in Python classes, with experiment procedures and live plotting
- [pyvisa](https://github.com/pyvisa/pyvisa) - A Python package that enables you to control all kinds of measurement devices independently of the interface
- [QCoDeS](https://github.com/microsoft/Qcodes) - modular data acquisition framework from the Copenhagen/Delft/Sydney/Microsoft quantum consortium. Built for nanoelectronics but general-purpose for any computer-controlled multi-instrument setup
- [Test controller](https://lygte-info.dk/project/TestControllerIntro%20UK.html) - Software to control and log data from many different devices (Like: DMM, power supplies, electronic load)
 
### Wafer Maps
- [stdf2map](https://github.com/CozumelDiver/stdf2map) - A python-based command line application for generating bin wafermaps from STDF files
- [uia-wafermap](https://github.com/uia4w/uia-wafermap) - A JavaScript library to generate wafer maps
- [wafermap](https://github.com/guanghaofan/wafermap) - A kibana plugin to visualize the wafer map

### Hardware Devices and Tools
- [acroname BrainStem](https://acroname.com/reference/python/USB.html) - The python interface for a family of (pricey) programmable USB [hubs](https://acroname.com/programmable-and-software-controlled-usb-hubs-and-switches) and switches
- [Analog Discovery](https://digilent.com/shop/discovery-essentials/) - Digilent USB Oscilloscopes and Test & Measurement devices and other data acquisition [products](https://digilent.com/shop/products/).
- [cynthion](https://github.com/greatscottgadgets/cynthion) - An all-in-one tool for building, testing, monitoring, and experimenting with USB devices.
- [ic-test-socket-3d-step-library](https://github.com/uu0913199-dot/ic-test-socket-3d-step-library) - MIT-licensed 54-package JEDEC & power IC test socket 3D STEP (AP214) / 2D DXF keep-out library with a sanitized QFN-32 3-plate CNC assembly, [Zenodo archive DOI](https://doi.org/10.5281/zenodo.25455169), and zero-dependency [Python CLI calculators](https://pypi.org/project/ic-test-socket-engineering-tools/) for actuation force & FCBGA warpage.
- [LabJackPython](https://github.com/labjack/LabJackPython) - Python modules and examples for the LabJack U3, U6, UE9 and U12 measurement and automation tools
- [NanoVNA](https://nanovna.com/) - NanoVNA is a handheld Vector Network Analyzer (VNA) with small outline, there is also a next generation version [NanoVNA V2](https://nanorfe.com/nanovna-v2.html)
- [numato samples](https://github.com/numato/samplecode) - Samples for a number of the Numato Labs [GPIO](https://numato.com/product-category/automation/gpio-modules/) and [Relay](https://numato.com/product-category/automation/relay-modules/) hardware modules
- [octoprobe tentacle](https://github.com/octoprobe/tentacle) - Hardware in the loop instrumentation PCB, compatible with [octoprobe](https://github.com/octoprobe/octoprobe)
- [openfixture](https://github.com/tinylabs/openfixture) - A parametric fixturing system to create test fixtures from generated inputs from kicad with minimal effort
- [ppk2-api-python](https://github.com/IRNAS/ppk2-api-python) - A python library to inteface with the [Nordic Power Profile Kit II](https://www.nordicsemi.com/Products/Development-hardware/Power-Profiler-Kit-2)
- [qoitech](https://www.qoitech.com/hardware/) - The Otii Arc and Otii Ace are power analyzer, power supply, digital multimeter, source measure unit, power debugger, battery life calculator all in one box. They offer a subscription-based Automation Toolbox and a [switchboard](https://www.qoitech.com/blog/automatic-switch-between-debugger-power-measurements/).
- [Red Pitaya](https://redpitaya.com/) - s a versatile, plug-and-play data acquisition tool with an open-source design.
- [tinySA](https://www.tinysa.org/wiki/) - inexpensive small spectrum analyzers and signal generators with some nice capabilities like small screen (portable).
- [uhubctl](https://github.com/mvp/uhubctl) - A utility to control USB power per-port on smart USB hubs. Smart hub is defined as one that implements per-port power switching.
- [ykush](https://github.com/Yepkit/ykush) - A utility to control a set of USB switcher boards from [Yepkit](https://www.yepkit.com/home)
 
### Hardware Mocking
- [pyvisa-sim](https://github.com/pyvisa/pyvisa-sim) - A PyVISA backend that simulates a large part of the "Virtual Instrument Software Architecture"
- [umockdev](https://github.com/martinpitt/umockdev) - mocks Linux devices for creating integration tests for hardware related libraries and programs

### Test Suites for specific Hardware
- [HTX](https://github.com/open-power/HTX) - A suite of test tools for hardware validation of OpenPOWER system
- [hwtests](https://github.com/dolphin-emu/hwtests) - A test suite for GameCube/Wii hardware

### Videos, Presentations, Blogs, Articles
- [danafosmer.com](https://www.danafosmer.com/) - blog by a test engineer working in the medical device industry
- [Mass Production: Open-source Testing in Manufacturing (video)](https://www.youtube.com/watch?v=pcyuzB3qLVo) - A discussion of some common pitfalls experienced during manufacturing, common mistakes that are made, and explain just how hostile an environment factories can be to developing software. Also introduces [exclave](https://github.com/exclave/exclave), a factory test infrastructure, written in Rust
- [testview](https://testview.wordpress.com/) - Information and Best Practices on the Testing of Manufactured Electronics and Systems
- [Embedded platform testing with Bazel Remote Execution (video)](https://www.youtube.com/watch?v=31NbVHEdUWE) - An explanation of how to use Bazel Remote Execution for building and testin software for embedded platforms
- [Testing Hardware Using Rust Firmware and Rust Based CLI (2021)](https://www.jaredwolff.com/testing-hardware-using-rust/) - discusses testing hardware using Rust with a focus on building a CLI
- [RIM's LEGO Machines Test Blackberry](https://www.sentex.ca/~mwandel/legos/legos.html) - a showcase of how Matthias Wandel used Lego to test RIM's Blackberry
