By default, power-options will generate 5 profiles: Powersave++, Powersave, Balanced, Performance and Performance++.

# CPUFreq options

## `intel_psate` and `amd_pstate` CPUFreq drivers

|  	| Powersave++ 	| Powersave 	| Balanced 	| Performance 	| Performance++ 	|
|---	|---	|---	|---	|---	|---	|
| Operation Mode 	| active 	| active 	| active 	| active 	| active 	|
| Governor 	| powersave 	| powersave 	| powersave 	| powersave 	| performance 	|
| EPP/EPB (if supported) 	| power 	| balance_power 	| default 	| balance_performance 	| performance 	|
| Min/Max frequencies 	| None 	| None 	| None 	| None 	| None 	|
| Min/Max perf% (if supported) 	| 0-70 	| 0-100 	| 0-100 	| 0-100 	| 30-100 	|
| Boost (if supported) 	| off 	| off 	| on 	| on 	| on 	|
| HWP boost (if supported) 	| off 	| off 	| off 	| on 	| on 	|

## `acpi_cpufreq` and other CPUFreq drivers


|  	| Powersave++ 	| Powersave 	| Balanced 	| Performance 	| Performance++ 	|
|---	|---	|---	|---	|---	|---	|
| Governor 	| power 	| conservative 	| ondemand 	| performance 	| performance 	|
| EPP/EPB (if supported) 	| power 	| balance_power 	| default 	| balance_performance 	| performance 	|
| Min/Max frequencies 	| None 	| None 	| None 	| None 	| None 	|