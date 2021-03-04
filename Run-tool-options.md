To run SVC tool it needs to create general ```CMakeList.txt``` file for the project.
Veriog code generation is done with ```svc_target``` function. ```svc_target``` is CMake function defned in ```$SVC_HOME/lib64/cmake/cmake.target```.

There is simple ```CMakeList.txt``` example for target ```my_project```. The design contains ```dut.cpp``` and ```fifo.cpp``` source files and headers placed in ```include``` and ```include/fifo``` folders.

```cmake
add_executable(my_project dut.cpp fifo.cpp)
set(MY_INCLUDE_FOLDERS include include/fifo)
target_include_directories(my_project PUBLIC MY_INCLUDE_FOLDERS)

set(MY_COMPILE_DEFINES ...)             # User specified defines
set(MY_COMPILE_OPTION ...)              # User specified options
set(MY_PROJECT_LIBRARIES ...)           # User specified libraries w/o source code

target_compile_definitions(my_project PUBLIC MY_COMPILE_DEFINES)
target_compile_options(my_project PUBLIC MY_COMPILE_OPTIONS)
# Do not add SystemC library (it added in svc_target)
target_link_libraries(my_project PUBLIC MY_PROJECT_LIBRARIES)

svc_target(my_project ELAB_TOP tb.top)  # Top module instance name blocks
```

## Tool options and defines

SVC has several options, which can be specified as ```svc_target``` parameters:
* ```ELAB_TOP``` – design top module name, it needs to specify it if there are more than one modules instantiated/created in sc_main;
* ```MODULE_PREFIX``` - module prefix string, no prefix if not specified, prefix applied for every module excluding Verilog intrinsic (module with ```__SC_TOOL_VERILOG_MOD__```) and memory modules (modules with ```__SC_TOOL_MEMORY_NAME__```);
* ```REPLACE_CONST_VALUE``` – replace constant with its evaluated value if possible, by default constant variable is used;
* ```INIT_LOCAL_VARS``` – initialize non-initialized process local variables with zero to avoid latches, that related to CPP data types only, SC data types always initialized with 0;
* ```NO_SVA_GENERATE``` – do not generate SVA from immediate and temporal [SystemC 
assertions](https://gitlab.devtools.intel.com/sctools/svcr/wikis/Assertions-in-SystemC), normally SVA are generated;
* ```NO_REMOVE_EXTRA_CODE``` – do not remove unused variable and unused code, normally such code is removed to improve readability;

Deprecated options, will be removed soon:
* ```SINGLE_BLOCK_CTHREAD``` – generate monolithic always_ff block for clocked thread process which contains state transition and process logic, normally two always blocks are generated: always_comb with all process logic and always_ff with state update;
* ```ELAB_ONLY``` – do design elaboration only, no Verilog code generated.

SVC tool provides ```__SC_TOOL__``` define for input SystemC project translation. This define used in memory wrapper and other SVC library modules to have different behavior for simulation and code translation with SVC. ```__SC_TOOL__``` can also be used in project to hide code which is not targeted to translation.

To completely disable SystemC temporal assertion macros ```SCT_ASSERT``` and ```SCT_ASSERT_LOOP```, ```SCT_ASSERT_OFF``` can be defned. That allows to hide all assertion specific code to meet SystemC synthesizable standard requirements.