<p align="center">
    <h3 align="center">SmmMem</h3>
    <p align="center"><i>Driverless Windows memory access through SMM with a user-mode API</i></p>
</p>

## About

This project allows a regular usermode application talk to System Management Mode (SMM) through ACPI WMI without a custom kernel driver. It supports physical and virtual reads and writes, VA to PA translation, process and module lookups, export resolution and memory dumps

https://github.com/user-attachments/assets/08513a12-0f89-47c3-982a-565fa84a9a5b

## API

```c
Init();
Close();
Ping();

FindProcessByPid( Pid, &Process );
FindProcessByName( "notepad.exe", &Process );

TranslateVirt( Pid, Va, &Pa );

ReadVirt( Pid, Va, Buffer, Size );
WriteVirt( Pid, Va, Buffer, Size );

ReadPhys( Pa, Buffer, Size );
WritePhys( Pa, Buffer, Size );

FindModule( &Process, "module.dll", &Module );
FindKernelModule( "ntoskrnl.exe", &Module );
FindExport( &Module, "PsInitialSystemProcess", &Address );

Dump( &Module, Callback, Context );
```

You can find the full documentation and build instructions in [API.md](API.md)

## Compatibility

* x64 UEFI firmware with AMI Aptio V-style PI SMM support
* Windows 10 or Windows 11 for the API
* Tested on AMD AM5 and Intel LGA1851 platforms with AMI Aptio V firmware

## Usage

The default build produces only `Dxe.efi` and `Smm.efi`

1. Open an [x64 Visual Studio developer command prompt](https://learn.microsoft.com/en-us/visualstudio/ide/reference/command-prompt-powershell?view=visualstudio) and run `build.cmd`
2. Add `Dxe.efi` and `Smm.efi` to your firmware and flash it onto your board. The easiest way is to replace existing DXE and SMM modules (check out the [general UEFITool guide](https://winraid.level1techs.com/t/guide-howto-extract-insert-replace-efi-bios-modules/32122))
3. Build your application with `src/api/api.h` and `src/api/api.c`
4. Boot Windows and call `Init()` followed by `Ping()` to check whether the firmware is reachable, then use the remaining API functions

If you are not sure how this project works or how to use it, just open an issue and I will help you out
