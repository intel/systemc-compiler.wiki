Intel&reg; Compiler for SystemC* (ICSC) translates synthesizable cycle-accurate SystemC code to synthesizable SystemVerilog code.

## Pages

* [Getting started](https://github.com/intel/systemc-compiler/wiki/Getting-started)
* [Run tool options](https://github.com/intel/systemc-compiler/wiki/Run-tool-options)
* [SystemC/C++ supported](https://github.com/intel/systemc-compiler/wiki/SystemC--supported)
* [Assertions in SystemC](https://github.com/intel/systemc-compiler/wiki/Assertions-in-SystemC)

## Main features

ICSC is focused on productivity of design engineers with multiple features and advantages:

* SystemC synthesizable standard full support
* Arbitrary C++ at elaboration phase, including module constructors
* C++11/14/17 support
* Human-readable generated Verilog code
* CMake based project, no pragmas and other code pollution
* Fast translation procedure, seconds to a few minutes
* Common components and memory libraries

## Getting started

ICSC is based on Clang/LLVM frontend and can be installed at most Linux OS. 

An instruction how to build and run ISCS at Ubuntu 20.04 is given at [Getting started](https://github.com/intel/systemc-compiler/wiki/Getting-started). 

## SystemC resources

SystemC is C++ based language specified by IEEE 1666-2011.

SystemC is developed and supported by [Accellera Systems Initiative](https://www.accellera.org/) where OSCI SystemC distribution and documentation can be found. The last SystemC version 2.3.3 which is available.

## Presentations and papers 

* [SystemC-to-Verilog Compiler: a productivity-focused tool for hardware design in cycle-accurate SystemC](http://events.dvcon.org/Europe/2019/proceedings/slides/02_2.pptx) at DvCon'2019, [full paper pdf](http://events.dvcon.org/Europe/2019/proceedings/papers/02_2.pdf)
* Temporal assertions in SystemC at DvCon'2020 and SystemC evolution day'2020 TBD

## Contacts

Mikhail Moiseev _mikhail.moiseev at intel.com_
