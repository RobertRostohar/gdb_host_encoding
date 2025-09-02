# GDB Host encoding warning

## Description

GDB issues a warning about not being able to convert a symbol from host encoding. Seems to be limited to Windows hosts.

## Version affected

Seen in the latest GDB versions running on Windows host for Arm targets (Arm GNU Toolchain 14.3.Rel1) but probably present in earlier versions as well and might not be limited to Arm targets.

## Steps to reproduce

1. Create a simple C program with main module.
2. Build the program.
3. Start GDB and load the symbols.
4. Check the source line information for the `main` function. This will trigger the warning about host encoding.

## Prebuilt reproducer

A simple test project for Cortex-M3 (Armv7-M) target is included to show the issue.

### Project structure

The project is described using the [CSolution Project Format](https://open-cmsis-pack.github.io/cmsis-toolbox/YML-Input-Format/).

Directory and files              | Description
-------------------------------- | ------------------------------------------------------------------
`README.md`                      | This file
`vcpkg-configuration.json`       | vcpkg configuration file for Arm Tools Environment
`test.csolution.yml`             | Solution configuration (CSolution Project Format)
`test`                           | Directory containing source files
`test/test.cproject.yml`         | Project configuration file (CSolution Project Format)
`test/main.c`                    | Main module with `main` function
`test/startup.S`                 | Startup module (CMSIS Startup file for Cortex-M Device)
`test/system.c`                  | System module (stripped down CMSIS System file)
`test/gcc_arm.ld`                | Linker script (GNU Linker Script for Cortex-M)
`out`                            | Directory containing build output files
`out/test/ARMCM3/Debug/test.elf` | Prebuilt ELF file for the test program
`out/test/ARMCM3/Debug/test.map` | Memory map file for the test program

### Building the project (optional)

The project is already prebuilt. It can be built using the [CMSIS-Toolbox](https://open-cmsis-pack.github.io/cmsis-toolbox/). Alternatively, it can be built manually using the Arm GNU Toolchain.

### Show the issue

- Start GDB and load the symbols.

```bash
$ arm-none-eabi-gdb out/test/ARMCM3/Debug/test.elf
```

- GDB should start (show version) and print a message about reading symbols:

  ```text
  GNU gdb (Arm GNU Toolchain 14.3.Rel1 (Build arm-14.174)) 15.2.90.20241229-git
  ...
  Reading symbols from out/test/ARMCM3/Debug/test.elf...
  ```

- Check the source line information for `main` function which will trigger the warning:

  ```gdb
  (gdb) info line main
  warning: could not convert 'main' from the host encoding (CP1252) to UTF-32.
  Line 2 of "./test/main.c" starts at address 0x1a4 <main> and ends at 0x1a6.
  ```
