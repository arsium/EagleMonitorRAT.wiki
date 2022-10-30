What's about ETW ? 

Many ETW' functions seem to use EtwpEventWriteFull, that is not exported in any DLLs. If you look at pictures, even in EtwpEventWriteFull, the last call will be done through 'NtTraceEvent', 'NtTraceControl', 'ZwTraceEvent' or 'ZwTraceControl'. Those functions are the real syscalls behind all ETW' functions so we have to hook the four functions above (NT & ZW), not all 'ETW' prefixed.

![ETW1](https://github.com/arsium/EagleMonitorRAT/blob/main/IMG/ETW/EtwWrite.png?raw=true)

![ETW2](https://github.com/arsium/EagleMonitorRAT/blob/main/IMG/ETW/EtwWriteEndScen.png?raw=true)

![ETW3](https://github.com/arsium/EagleMonitorRAT/blob/main/IMG/ETW/EtwWriteEx.png?raw=true)

![ETW4](https://github.com/arsium/EagleMonitorRAT/blob/main/IMG/ETW/EtwWriteFull.png?raw=true)

![ETW5](https://github.com/arsium/EagleMonitorRAT/blob/main/IMG/ETW/EtwWriteNoReg.png?raw=true)

![ETW6](https://github.com/arsium/EagleMonitorRAT/blob/main/IMG/ETW/EtwWriteStartScen.png?raw=true)

![ETW7](https://github.com/arsium/EagleMonitorRAT/blob/main/IMG/ETW/EtwWriteString.png?raw=true)

![ETW8](https://github.com/arsium/EagleMonitorRAT/blob/main/IMG/ETW/EtwWriteTransfer.png?raw=true)

![ETW9](https://github.com/arsium/EagleMonitorRAT/blob/main/IMG/ETW/EtwpSetProvTraits.png?raw=true)