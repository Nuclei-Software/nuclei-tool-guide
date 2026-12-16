.. _projectrun:

Debugging and Running Projects in Nuclei Studio
===============================================

Before debugging a project, first verify that the current hardware setup is correct; see :ref:`Hardware check before debugging a project in Nuclei Studio <faq_27>`.

.. _ide_projectrun_1:

Debug Mode Management
---------------------

In Nuclei Studio, the Launch Bar manages different debuggers. By default, Nuclei Studio generates the corresponding ``*.launch`` debug files for OpenOCD, J-Link, and QEMU, and adds any detected ``*.launch`` file to the Launch Bar for management. You can switch between debug modes in the following three ways.

|image1|

Click a ``*.launch`` file in the project to switch debug modes. Nuclei Studio sets the clicked file as the selected file in the Launch Bar; you can then perform Run/Debug operations from the Launch Bar.

|image2|

Expand the project, right-click the ``*.launch`` file, select ``Debug As/Run As`` from the context menu, and then click the corresponding mode in the submenu to start the ``Run/Debug`` operation.

|image3|

You can also switch between debug modes through the drop-down box in the Launch Bar: click the expand button, select the corresponding debug mode, and perform the ``Run/Debug`` operation.

|image4|

.. _ide_debug_configuration_reference:

Debug Configuration Reference
-----------------------------

This chapter describes the configuration pages of each debug mode in turn: OpenOCD, J-Link, Nuclei-QEMU and Nuclei Model. Each mode has its own Main, Debugger, Startup, Source, Common and SVD Path pages; OpenOCD also has a Flash Programming page. The pages are opened with ``Run > Debug Configurations...``.

OpenOCD
~~~~~~~

Main Tab
^^^^^^^^

|image94|

.. list-table:: OpenOCD - Main tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Project``
     - The CDT project associated with this debug session. It resolves ``${workspace_loc}``, build output and source directories. Select the real project that contains the ELF.
   * - ``C/C++ Application``
     - The ELF to debug, usually ``Debug/app.elf``. GDB uses it for ``symbol-file`` and ``load``, and it provides function names, variables, line numbers and breakpoints. Use an ELF with debug symbols, not ``.hex`` or ``.bin``, and make sure it matches the program on the target and the core width.
   * - ``Search Project...`` / ``Browse...``
     - Search for an executable inside the project, or select an ELF from the workspace or file system. For an external ELF, configure source path mapping on the Source tab.
   * - ``Build (if required) before launching``
     - Build before launch so that you do not debug a stale ELF. Keep it enabled for local development; disable it when the ELF comes from an external build.

Debugger Tab
^^^^^^^^^^^^

|image95|

This page controls how OpenOCD is started, how GDB is started, and whether their ports match.

.. list-table:: OpenOCD - Debugger tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Start OpenOCD locally``
     - When checked, the IDE starts OpenOCD and shows its output in the Console. When unchecked, the debugger only connects to an OpenOCD instance you started manually. Keep it enabled for local development.
   * - ``Executable``
     - Path to ``openocd`` / ``openocd.exe``; variables such as ``${openocd_path}`` are supported. Confirm that this build supports your adapter and RISC-V target.
   * - ``Config options``
     - Options passed to OpenOCD, most importantly ``-f <interface.cfg> -f <target.cfg>``. Adapt the path to your project; Makefile-based projects may use ``-f "SoC/evalsoc/Board/nuclei_fpga_eval/openocd_evalsoc.cfg"``.
   * - ``GDB port`` / ``Telnet port`` / ``Tcl port``
     - OpenOCD GDB port (commonly ``3333``), command channel (``4444``) and Tcl / RPC port (``6666``). The GDB port must match ``Port number`` below.
   * - ``Allocate console``
     - Show ``Info`` / ``Error`` logs, adapter speed and target halt messages. Enable it when diagnosing connection problems.
   * - ``Launch Timeout``
     - Introduced in Nuclei Studio 2025.10. Increase it when OpenOCD starts slowly and the default 10 s timeout expires.
   * - ``Start GDB session``
     - Start the local GDB from the IDE. The executable name is a variable such as ``${cross_prefix}gdb${cross_suffix}``; ``Actual executable`` shows the resolved path. Its architecture must match the ELF.
   * - ``Executable name``
     - Start the local GDB from the IDE. The executable name is a variable such as ``${cross_prefix}gdb${cross_suffix}``; ``Actual executable`` shows the resolved path. Its architecture must match the ELF.
   * - ``Actual executable``
     - Start the local GDB from the IDE. The executable name is a variable such as ``${cross_prefix}gdb${cross_suffix}``; ``Actual executable`` shows the resolved path. Its architecture must match the ELF.
   * - ``Commands``
     - Use ``set arch riscv:rv32`` on 32-bit cores and ``set arch riscv:rv64`` on 64-bit cores.
   * - ``Other options``
     - Extra GDB startup options such as ``set remotetimeout``. Do not enter ``target remote ...`` here.
   * - ``Host name or IP address``
     - Use ``localhost`` for a local server, or the real IP for a remote one. ``GDB Port number`` must equal the OpenOCD GDB port (3333) and ``Telnet Port number`` the Telnet port (4444).
   * - ``GDB Port number``
     - Use ``localhost`` for a local server, or the real IP for a remote one. ``GDB Port number`` must equal the OpenOCD GDB port (3333) and ``Telnet Port number`` the Telnet port (4444).
   * - ``Telnet Port number``
     - Use ``localhost`` for a local server, or the real IP for a remote one. ``GDB Port number`` must equal the OpenOCD GDB port (3333) and ``Telnet Port number`` the Telnet port (4444).
   * - ``Connect to running target``
     - Attach without reset or download. When enabled, disable reset and load options on the Startup tab.

.. note::

   If OpenOCD fails to start or ``Connection refused :3333`` appears, check this page first: whether OpenOCD is running, the executable path, the ``-f`` scripts, and that the GDB port and ``Port number`` are the same.

Startup Tab
^^^^^^^^^^^

|image96|

.. list-table:: OpenOCD - Startup tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Initial Reset`` / ``Type:``
     - First reset of the target, with a reset type such as ``init``, ``halt`` or ``run`` and an optional delay. For bare-metal debugging, ``init`` or ``halt`` is normally used; add a delay of 0.5 to 2 seconds when the Flash controller or clock is not stable yet.
   * - ``Enable Arm Semihosting``
     - Enable semihosting during the session. Use it only for projects configured for semihosting; you can also add ``arm semihosting enable`` to the OpenOCD configuration file. See :ref:`How to build a project that supports Semihosting <faq_how_to_build_semihosting_project>` and :ref:`How to debug a Semihosting-enabled project with J-Link <faq_debug_semihosting_project_with_jlink>`.
   * - ``Load symbols``
     - Read debug information from the ELF with the GDB ``symbol-file`` command, which provides function names, variables and source line numbers. Keep it checked; even an attach-only session needs symbols.
   * - ``Load executable``
     - Download the program with the GDB ``load`` command and set the PC to the ELF entry point. Keep it checked for RAM debugging or when the Flash image must be updated; leave it unchecked for ROM code, Flash images that need no reprogramming, and attach-only sessions.
   * - ``Use project binary`` / ``Use file``
     - Reuse the ELF selected on the Main tab, or choose another file. Prefer the project binary so that all tabs use the same ELF.
   * - ``Symbols offset (hex)``
     - Load offsets for a raw binary or a non-standard ELF. Leave them empty or 0 for an ELF.
   * - ``Executable offset (hex)``
     - Load offsets for a raw binary or a non-standard ELF. Leave them empty or 0 for an ELF.
   * - ``Set program counter at (hex)``
     - Enter the start address for RAM debugging, a bootloader or a custom entry point. Leave it unchecked when starting from the reset vector.
   * - ``Set breakpoint at``
     - Set a temporary breakpoint with GDB ``tbreak`` at the first stop; the default is ``main``. Use ``_start``, ``Reset_Handler`` or an absolute address when debugging startup code.
   * - ``Resume`` / ``Continue``
     - Run to the first breakpoint after the startup steps. Check it to stop at ``main``; uncheck it to stop at the reset vector.
   * - ``Pre-run / Run / Restart commands``
     - Extra GDB commands such as ``monitor reset init``, ``monitor halt`` or ``set $pc=...``. Confirm that the target is OpenOCD before using ``monitor`` commands.
   * - ``Debug in RAM``
     - After a GDB reset the CPU may boot from a different address and RAM contents may be cleared, so the RAM image must be reloaded. Keep this checked when debugging a RAM image together with ``Pre-run/Restart reset``.
   * - ``Pre-run/Restart reset`` / ``Type:``
     - Send ``monitor reset`` to OpenOCD; the nRESET signal resets the core and usually the peripherals, and clears RAM. Keep ``Debug in RAM`` checked for RAM images.

Flash Programming Tab
^^^^^^^^^^^^^^^^^^^^^

This tab exists only for OpenOCD. It configures dedicated download and erase operations, described in :ref:`Flash Programming <ide_flash_programming>` and :ref:`Flash Erase <projectrun_flash_erase>`. A normal Debug launch uses Startup's ``Load executable``; the Flash Programming page is not executed on every Debug launch.

Source Tab
^^^^^^^^^^

|image97|

.. list-table:: OpenOCD - Source tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Source Lookup Path``
     - Define the source search containers and their order. By default the current project and the DWARF paths in the ELF are used; add more only when source files cannot be found.
   * - ``Add``
     - Define the source search containers and their order. By default the current project and the DWARF paths in the ELF are used; add more only when source files cannot be found.
   * - ``Remove``
     - Define the source search containers and their order. By default the current project and the DWARF paths in the ELF are used; add more only when source files cannot be found.
   * - ``Up``
     - Define the source search containers and their order. By default the current project and the DWARF paths in the ELF are used; add more only when source files cannot be found.
   * - ``Down``
     - Define the source search containers and their order. By default the current project and the DWARF paths in the ELF are used; add more only when source files cannot be found.
   * - ``Path Mapping`` / ``Compilation Directory``
     - Map paths of the build machine to local paths, for example ``/home/ci/build/app`` to ``D:/work/app``. Required when debugging an ELF built by CI, a Linux server or a container.
   * - ``Workspace`` / ``Project`` / ``Absolute Path``
     - Specify how relative source paths are resolved. Use Workspace / Project for local sources and Absolute Path for external SDKs.
   * - ``Search for duplicate source files``
     - Choose a strategy when several files have the same name. Watch the order when several ``main.c`` or ``startup.c`` copies exist.

If the debugger stops in assembly instead of source, first check that the ELF was built with ``-g``, then check path mapping.

Common Tab
^^^^^^^^^^

|image98|

.. list-table:: OpenOCD - Common tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Save as -> Local file`` / ``Shared file``
     - Store the ``.launch`` file in workspace metadata (local only) or in the project (shareable with the team). Prefer ``${workspace_loc}`` instead of hardcoded paths.
   * - ``Display in favorites menu``
     - Add the configuration to the Run / Debug drop-down menu.
   * - ``Allocate Console`` / ``Show Console``
     - Show OpenOCD, GDB and firmware UART output. Enable it when troubleshooting.
   * - ``Launch in background``
     - Do not block the UI during launch. Recommended; disable it temporarily when diagnosing startup errors.
   * - ``Encoding``
     - Console input / output encoding. Use ``UTF-8`` when Chinese logs appear garbled.
   * - ``Standard Input / Output``
     - Connect stdin or redirect output to a file when logs are very large.

SVD Path Tab
^^^^^^^^^^^^

|image99|

.. list-table:: OpenOCD - SVD Path tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``SVD file / Path``
     - CMSIS-SVD XML describing peripheral register addresses, bit fields, reset values and descriptions. Use ``${workspace_loc:/...}`` instead of a personal absolute path.
   * - ``Browse...`` / ``Variables...``
     - Select the file or insert an Eclipse variable; useful for configurations shared in a team.
   * - ``Enable / Use SVD``
     - Enable SVD parsing. Disable it for pure source-level debugging.
   * - ``Refresh / Reload``
     - Reload the SVD after editing bit-field definitions.

The SVD must match the exact chip: different members of a family may have different Flash / RAM bases or peripherals. It does not affect the connection, CPU registers, memory or breakpoints; an invalid path only shows up in the Peripherals view.

Recommended settings (OpenOCD)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

* Main: select the board project and ``Debug/app.elf``; enable build before launch.
* Debugger: start OpenOCD locally, point ``Config options`` to the board ``.cfg`` file, keep ``GDB port = 3333``, connect to ``localhost:3333``, and use a GDB matching the ELF architecture (``set arch riscv:rv32`` / ``set arch riscv:rv64``).
* Startup: use ``init`` or ``halt`` as the first reset with a short delay if needed; keep ``Load symbols`` on, keep ``Load executable`` on when the program must be updated, and use the project binary so that Startup and Main use the same ELF; set the breakpoint to ``main`` and enable ``Resume``. For RAM images enable ``Debug in RAM``; for attach-only sessions turn off reset and load.

Troubleshooting (OpenOCD)
^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table:: OpenOCD symptoms and first checks
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Symptom
     - First checks
   * - ``Connection refused :3333``
     - OpenOCD did not start, the GDB port and remote port differ, or ``Start OpenOCD locally`` is off with no external server running.
   * - ``unable to open ftdi device``
     - The OpenOCD interface script, driver, USB permissions and adapter serial number.
   * - ``no device found``
     - The OpenOCD interface script, driver, USB permissions and adapter serial number.
   * - ``Error: target not halted`` / ``timeout``
     - The Startup reset type and delay, ``reset_config`` in the target configuration and the SRST connection.
   * - ``Remote 'g' packet reply is too long``
     - The GDB client architecture does not match the ELF / target; use the matching RV32 or RV64 GDB.
   * - Stops in assembly, no source
     - The ELF has no ``-g``, Main points to the wrong ELF, or the Source tab lacks path mapping.
   * - Variables shown as ``<optimized out>``
     - Build with a low optimization level such as ``-O0 -g3``.
   * - Flash not updated
     - Whether Startup's ``Load executable`` is checked, whether the Flash page ran in download mode, and whether resets conflict.
   * - Peripherals view empty or wrong addresses
     - The SVD path is empty or invalid, or the SVD does not match the chip.

J-Link
~~~~~~

Main Tab
^^^^^^^^

|image100|

.. list-table:: J-Link - Main tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Project``
     - The CDT project associated with this debug session. It resolves ``${workspace_loc}``, build output and source directories. Select the real project that contains the ELF.
   * - ``C/C++ Application``
     - The ELF to debug, usually ``Debug/app.elf``. Use an ELF with debug symbols, not ``.hex`` or ``.bin``; for J-Link the ELF architecture must match the real chip (an RV32 board must not use an RV64 ELF, and vice versa).
   * - ``Search Project...`` / ``Browse...``
     - Search inside the project, or select an ELF from the workspace / file system. For an external ELF, configure path mapping on the Source tab.
   * - ``Build (if required) before launching``
     - Build before launch to avoid a stale ELF. Keep it on for local iteration.

Debugger Tab
^^^^^^^^^^^^

|image101|

This page configures the ``JLinkGDBServer`` / ``JLinkGDBServerCL`` process and then connects GDB to it.

.. list-table:: J-Link - Debugger tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Start the J-Link GDB server locally``
     - Start the J-Link GDB Server from the IDE. Keep it enabled for local USB debugging.
   * - ``Executable path`` / ``Actual executable``
     - Path to the J-Link GDB server, for example ``${jlink_path}/gdbserver``; ``Actual executable`` shows the resolved path such as ``JLinkGDBServerCL.exe``.
   * - ``Device name``
     - The target device known to J-Link, for example ``N307`` or ``GD32VF103VBT6``. It determines the flash algorithm, register description, reset strategy and memory map. Verify it with J-Link Commander if unsure.
   * - ``Interface``
     - ``SWD``, ``JTAG`` or ``CJTAG``. It must match the board wiring; a wrong choice gives ``Cannot connect to target``.
   * - ``Initial speed``
     - ``Auto``, ``Adaptive`` or ``Fixed`` kHz. Lower it to ``1000 kHz`` or ``400 kHz`` when cables are long or the board clock is unstable.
   * - ``Endian``
     - Target byte order. RISC-V targets are normally ``Little``.
   * - ``Connection: USB / IP``
     - Choose USB (with the probe serial number in the field) or IP (with the remote server address). Fill in the ID in multi-probe setups.
   * - ``IP`` / ``Host``
     - Leave empty or ``localhost`` for a local USB probe; enter the real IP for J-Link Remote Server and check the firewall.
   * - ``GDB port`` / ``SWO port`` / ``Telnet port``
     - Ports of the J-Link GDB Server, commonly ``2331``, ``2332`` and ``2333``. ``GDB port`` must match ``Port number`` below.
   * - ``SWO`` / ``RTT`` / ``Log`` / ``Silent``
     - SEGGER trace, RTT and logging options. Enable them only when the firmware also initializes the corresponding feature.
   * - ``Other options``
     - Extra J-Link GDB Server arguments. OpenOCD ``-f`` files do not apply here, and ``target remote`` must not be entered here.
   * - ``GDB Client Setup`` (``Executable name``
     - Start the local GDB with an executable whose architecture matches the ELF (for example ``riscv64-unknown-elf-gdb``); ``Actual executable`` shows the resolved path.
   * - ``Actual executable``)
     - Start the local GDB with an executable whose architecture matches the ELF (for example ``riscv64-unknown-elf-gdb``); ``Actual executable`` shows the resolved path.
   * - ``Host name or IP address`` / ``Port number``
     - ``localhost`` for a local server, or the real IP for a remote one. The port must equal the J-Link server port, commonly ``2331``.
   * - ``Connect to running target``
     - Attach without reset or download. When enabled, disable reset and load options on the Startup tab.

Startup Tab
^^^^^^^^^^^

|image102|

.. list-table:: J-Link - Startup tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Initial Reset and Halt`` / ``Low speed:``
     - Halt the CPU in a known state before downloading. ``Low speed`` (for example 1000 kHz) reduces the JTAG/SWD clock during reset. Keep only one first reset.
   * - ``Load symbols`` / ``Load executable``
     - Read the ELF symbol table, and optionally download the program. Keep ``Load symbols`` checked; use ``Load executable`` when the board program must be updated.
   * - ``Use project binary``
     - Reuse the Main tab's C/C++ Application so that Main, Debugger and Startup do not point to different ELFs.
   * - ``Symbols offset (hex)``
     - Load offsets for a raw binary. Leave them empty or 0 for an ELF.
   * - ``Executable offset (hex)``
     - Load offsets for a raw binary. Leave them empty or 0 for an ELF.
   * - ``Set program counter at (hex)``
     - Enter the start address for RAM debugging, a bootloader or a custom entry point. Leave it unchecked when starting from the reset vector.
   * - ``Set breakpoint at``
     - ``main`` for application debugging, ``Reset_Handler`` for startup assembly, or leave empty with Resume off to stop at the first reset instruction.
   * - ``Resume`` / ``Continue``
     - Run to the first breakpoint after the startup sequence. Uncheck it to stop at the reset vector.
   * - ``Pre-run / Run / Restart commands``
     - Extra GDB commands such as ``monitor halt`` or ``set remotetimeout 10``. Confirm the server supports the command.
   * - ``RAM application (reload after each reset/restart)``
     - Reload the program after every reset. Keep it checked for RAM applications.
   * - ``Enable flash breakpoints``
     - Optional SEGGER features. SWO is available only with the SWD interface and when the firmware initializes SWO.
   * - ``Enable semihosting``
     - Optional SEGGER features. SWO is available only with the SWD interface and when the firmware initializes SWO.
   * - ``Enable SWO``
     - Optional SEGGER features. SWO is available only with the SWD interface and when the firmware initializes SWO.

J-Link has no Flash Programming page. Programming and erase are normally done with Startup's ``Load executable``, J-Flash, J-Link Commander or custom ``monitor`` commands.

Source Tab
^^^^^^^^^^

|image103|

.. list-table:: J-Link - Source tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Source Lookup Path``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Add``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Remove``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Up``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Down``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Path Mapping`` / ``Compilation Directory``
     - Map build-machine paths to local paths, for example ``/home/ci/build/app`` to ``D:/work/app``. Required for CI / server / container builds.
   * - ``Workspace`` / ``Project`` / ``Absolute Path``
     - Use Workspace / Project for local sources and Absolute Path for external SDKs.
   * - ``Search for duplicate source files``
     - Watch the order when several files share the same name.

If the debugger stops in assembly instead of source, check the ELF's ``-g`` flag and path mapping.

Common Tab
^^^^^^^^^^

|image104|

.. list-table:: J-Link - Common tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Save as -> Local file`` / ``Shared file``
     - Store the ``.launch`` file locally or in the project for team reuse. Prefer ``${workspace_loc}``.
   * - ``Display in favorites menu``
     - Add the configuration to the Run / Debug drop-down menu.
   * - ``Allocate Console`` / ``Show Console``
     - Show server, GDB and firmware UART / RTT output. Enable it when troubleshooting.
   * - ``Launch in background``
     - Do not block the UI during launch.
   * - ``Encoding``
     - Console encoding; use ``UTF-8`` for garbled Chinese logs.
   * - ``Standard Input / Output``
     - Redirect output to a file when logs are too large.

SVD Path Tab
^^^^^^^^^^^^

|image105|

.. list-table:: J-Link - SVD Path tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``SVD file / Path``
     - CMSIS-SVD XML for the exact chip, used by the Peripherals and Memory views. Use variables instead of a personal absolute path.
   * - ``Browse...`` / ``Variables...``
     - Select the file or insert an Eclipse variable.
   * - ``Enable / Use SVD`` / ``Refresh / Reload``
     - Enable parsing, and reload after editing bit-field definitions.

SVD does not participate in the connection and cannot create peripherals the chip does not implement. Leave it empty for pure source-level debugging.

Recommended settings (J-Link)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

* Main: select the board project and ``Debug/app.elf``; keep Build before launch enabled.
* Debugger: start the J-Link GDB Server locally, set the actual RISC-V device and JTAG / SWD interface, use ``1000 kHz`` while troubleshooting, keep ``GDB port = 2331``, and connect to ``localhost:2331`` with a GDB matching the ELF architecture.
* Startup: set the reset to ``reset halt``, keep ``Load symbols`` on, use ``Load executable`` when updating the program, set the breakpoint to ``main`` and enable ``Resume``.

Troubleshooting (J-Link)
^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table:: J-Link symptoms and first checks
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Symptom
     - First checks
   * - ``Connection refused localhost:2331``
     - The server did not start, the port is not 2331, the probe is in use, or the driver / firewall blocks it.
   * - ``Cannot connect to target`` / ``Unknown device``
     - Device, Interface, Speed, serial number and probe firmware / driver. Verify with J-Link Commander first.
   * - ``Remote 'g' packet reply is too long``
     - The GDB architecture does not match the ELF / target.
   * - Stops in assembly, no source
     - ELF ``-g``, CI path mapping, and whether Main / Debugger / Startup use the same ELF.
   * - The ``main`` breakpoint is not hit
     - Resume is off, the symbol does not exist, the ELF differs from the loaded image, or a duplicate ``load`` overwrote memory.
   * - The board resets repeatedly / clock is unstable
     - Keep only one first reset and, if needed, one after-load reset.
   * - Flash Programming tab missing
     - Expected: use Startup's ``Load executable``, J-Flash, J-Link Commander or a script.

Nuclei-QEMU
~~~~~~~~~~~

Main Tab
^^^^^^^^

|image106|

.. list-table:: Nuclei-QEMU - Main tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Project``
     - The CDT project associated with this debug session. It resolves ``${workspace_loc}``, build output and source directories. Select the real project that contains the ELF.
   * - ``C/C++ Application``
     - The ELF to debug, usually ``Debug/app.elf``. Use an ELF with debug symbols whose architecture matches the QEMU binary.
   * - ``Search Project...`` / ``Browse...``
     - Search inside the project, or select an ELF from the workspace / file system.
   * - ``Build (if required) before launching``
     - Build before launch to avoid a stale ELF.

Make sure the Main tab, the Debugger tab's ``Download`` selection and Startup use the same ELF: otherwise symbols, breakpoints and the executed image differ.

Debugger Tab
^^^^^^^^^^^^

|image107|

This page builds the QEMU command line and makes QEMU expose a GDB stub.

.. list-table:: Nuclei-QEMU - Debugger tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Start QEMU locally``
     - Start QEMU from the IDE. Keep it enabled for normal use.
   * - ``Executable path``
     - Path to ``qemu-system-riscv32`` / ``qemu-system-riscv64``; ``Actual executable`` shows the resolved path. Enable the xpacks path option to use the bundled binary. The QEMU width must match the ELF.
   * - ``Prefer the xpacks/.bin path``
     - Path to ``qemu-system-riscv32`` / ``qemu-system-riscv64``; ``Actual executable`` shows the resolved path. Enable the xpacks path option to use the bundled binary. The QEMU width must match the ELF.
   * - ``Actual executable``
     - Path to ``qemu-system-riscv32`` / ``qemu-system-riscv64``; ``Actual executable`` shows the resolved path. Enable the xpacks path option to use the bundled binary. The QEMU width must match the ELF.
   * - ``Use Nuclei Property``
     - Reuse the Nuclei project properties for the core configuration. Disable it to enter the settings manually.
   * - ``Machine Bit``
     - The QEMU binary width and the virtual board, which define the memory map, UART, interrupt controller and Flash / RAM layout. They must match the linker script.
   * - ``Board name``
     - The QEMU binary width and the virtual board, which define the memory map, UART, interrupt controller and Flash / RAM layout. They must match the linker script.
   * - ``Extra Board Option(-M)``
     - The QEMU binary width and the virtual board, which define the memory map, UART, interrupt controller and Flash / RAM layout. They must match the linker script.
   * - ``Nuclei RISC-V Core``
     - Core model and CPU options. Align them with the project's ``-march`` / ``-mabi``; an unsupported extension raises an illegal instruction exception.
   * - ``Extra CPU Option(-cpu)``
     - Core model and CPU options. Align them with the project's ``-march`` / ``-mabi``; an unsupported extension raises an illegal instruction exception.
   * - ``Nuclei SMP Count``
     - Number of simulated cores; it must match the ELF and the model configuration.
   * - ``Download`` / ``R/W length``
     - Download target (for example ``ilm``) and read / write length, which must match the linker script.
   * - ``Other Extensions``
     - Additional ISA extensions. A missing extension causes an illegal instruction exception at the first instruction that uses it.
   * - ``GDB port``
     - Commonly ``1234``; it is passed to QEMU as ``-gdb tcp::<port>`` in the generated command line.
   * - ``More options``
     - Extra QEMU arguments. The example configuration uses ``-serial stdio -nodefaults -S -icount shift=0``: ``-S`` pauses QEMU until GDB connects and ``-serial stdio`` routes the virtual UART to the console.
   * - ``Enable semihosting`` / ``Command line``
     - Enable semihosting I/O and pass its command line. Use it only when both QEMU and the firmware support it.
   * - ``Delay (seconds)``
     - Wait before the debugger connects. Increase it when QEMU starts slowly.
   * - ``Allocate console for QEMU``
     - Show QEMU logs, errors and firmware UART output. Enable it when troubleshooting.
   * - ``Full qemu command line``
     - Read-only view of the final QEMU command; use it to verify the assembled options.
   * - ``GDB Client Setup`` (``Executable name``
     - Start the local GDB with an architecture matching the ELF; ``Actual executable`` shows the resolved path.
   * - ``Actual executable``
     - Start the local GDB with an architecture matching the ELF; ``Actual executable`` shows the resolved path.
   * - ``Other options``)
     - Start the local GDB with an architecture matching the ELF; ``Actual executable`` shows the resolved path.
   * - ``Remote Target`` (``Host name or IP address``
     - Use ``localhost`` and the GDB port above so GDB connects to the QEMU stub.
   * - ``Port number``)
     - Use ``localhost`` and the GDB port above so GDB connects to the QEMU stub.

QEMU has no JTAG speed, serial number or device name, and no real Flash sectors. Options with such names are reused controls and should be understood as QEMU command-line parameters.

Startup Tab
^^^^^^^^^^^

|image108|

.. list-table:: Nuclei-QEMU - Startup tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Initial Reset``
     - Usually none when QEMU is started with ``-S``. Do not combine a reset with a program load unless required.
   * - ``Load symbols``
     - Keep it checked so GDB can map addresses to functions and source lines.
   * - ``Load executable``
     - Disable it when QEMU already loaded the ELF; otherwise the image is written twice. Enable it only when QEMU did not load a program image.
   * - ``Use project binary``
     - Reuse the Main tab's C/C++ Application so that all tabs use the same ELF.
   * - ``Symbols offset (hex)``
     - Load offsets for a raw binary or a non-standard ELF. Leave them empty or 0 for an ELF.
   * - ``Executable offset (hex)``
     - Load offsets for a raw binary or a non-standard ELF. Leave them empty or 0 for an ELF.
   * - ``Set program counter at (hex)``
     - Enter the start address for RAM debugging or a custom entry point. Normally left unchecked; the virtual board determines the reset vector.
   * - ``Set breakpoint at``
     - ``main`` for application debugging, ``Reset_Handler`` for startup code, or empty with Resume off to stop at the first instruction.
   * - ``Resume`` / ``Continue``
     - Run to the first breakpoint. Uncheck it to stop at the entry point.
   * - ``Pre-run / Run / Restart commands``
     - Extra GDB commands. QEMU may not support hardware-debugger-style ``monitor ...`` commands; check the console output first.
   * - ``Debug in RAM``
     - QEMU uses a memory image, so this distinction is normally unnecessary.

Source Tab
^^^^^^^^^^

|image109|

.. list-table:: Nuclei-QEMU - Source tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Source Lookup Path``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Add``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Remove``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Up``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Down``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Path Mapping`` / ``Compilation Directory``
     - Map build-machine paths to local paths. Required when the ELF was built by CI on Linux and you debug on Windows.
   * - ``Workspace`` / ``Project`` / ``Absolute Path``
     - Use Workspace / Project for local sources and Absolute Path for external SDKs.
   * - ``Search for duplicate source files``
     - Watch the order when several files share the same name.

Common Tab
^^^^^^^^^^

|image110|

.. list-table:: Nuclei-QEMU - Common tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Save as -> Local file`` / ``Shared file``
     - Store the ``.launch`` file locally or in the project for team reuse. Prefer ``${workspace_loc}``.
   * - ``Display in favorites menu``
     - Add the configuration to the Run / Debug drop-down menu.
   * - ``Allocate Console`` / ``Show Console``
     - Show QEMU, GDB and firmware UART output, including ``printf``.
   * - ``Launch in background``
     - Do not block the UI during launch.
   * - ``Encoding``
     - Console encoding; use ``UTF-8`` for garbled Chinese logs.
   * - ``Standard Input / Output``
     - Redirect UART output to a file when it floods the console.

SVD Path Tab
^^^^^^^^^^^^

|image111|

.. list-table:: Nuclei-QEMU - SVD Path tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``SVD file / Path``
     - CMSIS-SVD XML for the virtual board, used by the Peripherals and Memory views. Leave it empty if none is available.
   * - ``Browse...`` / ``Variables...``
     - Select the file or insert an Eclipse variable.
   * - ``Enable / Use SVD`` / ``Refresh / Reload``
     - Enable parsing, and reload after editing bit-field definitions.

SVD does not participate in the connection and cannot create peripherals the virtual board does not emulate.

Recommended settings (Nuclei-QEMU)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

* Main: select ``Debug/app.elf``; keep Build before launch enabled.
* Debugger: start QEMU locally, select ``Machine Bit`` / ``Board name`` / ``Nuclei RISC-V Core`` and ``Download``; keep ``GDB port = 1234``, add ``-serial stdio -nodefaults -S -icount shift=0`` in ``More options``, and connect to ``localhost:1234`` with a GDB matching the ELF architecture.
* Startup: use no initial reset, keep ``Load symbols`` and ``Load executable`` on with the project binary, set the breakpoint to ``main`` and enable ``Continue``.

Troubleshooting (Nuclei-QEMU)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table:: Nuclei-QEMU symptoms and first checks
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Symptom
     - First checks
   * - ``Connection refused :1234``
     - QEMU exited, ``-gdb tcp::1234`` is missing, the port is in use, or ``-S`` is not configured.
   * - QEMU exits immediately
     - The board / CPU options, ELF paths and working directory.
   * - Program runs past ``main`` immediately
     - Enable ``-S`` / ``Pause at startup``.
   * - Duplicate ``load`` or strange breakpoints
     - Choose one loading path: QEMU ``Download`` plus GDB ``Load symbols``, or GDB ``load`` with Download unset.
   * - Stops in assembly, no source
     - ELF ``-g``, path mapping for CI builds, and whether Main, Download and Startup use the same ELF.
   * - Flash Programming tab missing
     - Expected: QEMU has no real Flash sectors. Use the ``Download`` setting on the Debugger tab or Startup's ``Load executable``.

Model
~~~~~

Main Tab
^^^^^^^^

|image112|

.. list-table:: Model - Main tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Project``
     - The CDT project associated with this debug session. It resolves ``${workspace_loc}``, build output and source directories. Select the real project that contains the ELF.
   * - ``C/C++ Application``
     - The ELF to debug, usually ``Debug/app.elf``. Its architecture and ISA extensions must match the model configuration.
   * - ``Search Project...`` / ``Browse...``
     - Search inside the project, or select an ELF from the workspace / file system.
   * - ``Build (if required) before launching``
     - Build before launch to avoid a stale ELF.

A common mistake is a model configured for RV64 + Vector with an RV32 ELF, or an ELF using an extension the model does not implement: even if GDB connects, an exception occurs at the first unsupported instruction.

Debugger Tab
^^^^^^^^^^^^

|image113|

This page builds the command line of the model runner and makes the model expose a GDB stub.

.. list-table:: Model - Debugger tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Start Nuclei Model locally``
     - Start the model runner from the IDE. Keep it enabled for normal use.
   * - ``Executable path``
     - Path to the model process (for example ``${nucleimodel_path}/${nucleimodel_executable}``); ``Actual executable`` shows the resolved path. Enable the xpacks path option to use the bundled binary.
   * - ``Prefer the xpacks/.bin path``
     - Path to the model process (for example ``${nucleimodel_path}/${nucleimodel_executable}``); ``Actual executable`` shows the resolved path. Enable the xpacks path option to use the bundled binary.
   * - ``Actual executable``
     - Path to the model process (for example ``${nucleimodel_path}/${nucleimodel_executable}``); ``Actual executable`` shows the resolved path. Enable the xpacks path option to use the bundled binary.
   * - ``Use Nuclei Property``
     - Reuse the Nuclei project properties for the core configuration. Disable it to enter the settings manually.
   * - ``Nuclei RISC-V Core``
     - Core model, extra extensions, core count and download mode from the Nuclei properties. The implemented ISA must cover the ELF's ``-march``.
   * - ``Other Extensions``
     - Core model, extra extensions, core count and download mode from the Nuclei properties. The implemented ISA must cover the ELF's ``-march``.
   * - ``Nuclei SMP Count``
     - Core model, extra extensions, core count and download mode from the Nuclei properties. The implemented ISA must cover the ELF's ``-march``.
   * - ``Download``
     - Core model, extra extensions, core count and download mode from the Nuclei properties. The implemented ISA must cover the ELF's ``-march``.
   * - ``R/W length``
     - Read / write length used by the model, which must match the linker script.
   * - ``Enable Nuclei Model RVTrace``
     - Enable RVTrace and set its trace file path. Disable it for normal debugging to avoid huge trace files.
   * - ``Time out``
     - Model runner timeout in seconds. Increase it when the model starts slowly.
   * - ``GDB port``
     - Commonly ``1234``; it is passed to the model as ``-gdb=<port>`` in ``Full Nuclei Model command line``.
   * - ``More options``
     - Extra runner arguments. The example configuration uses ``--gprof=1 --flame=1``; use only options supported by your runner.
   * - ``Do not open graphic windows``
     - Run the model headlessly and optionally wait before the debugger connects.
   * - ``Delay (seconds)``
     - Run the model headlessly and optionally wait before the debugger connects.
   * - ``Allocate console for Nuclei Model``
     - Show model logs and trace output. Enable verbose logging only while troubleshooting.
   * - ``Extra verbose``
     - Show model logs and trace output. Enable verbose logging only while troubleshooting.
   * - ``Full Nuclei Model command line``
     - Read-only view of the final model command; use it to verify the assembled options.
   * - ``GDB Client Setup`` (``Executable name``
     - Start the local GDB with an architecture matching the ELF.
   * - ``Actual executable``
     - Start the local GDB with an architecture matching the ELF.
   * - ``Other options``)
     - Start the local GDB with an architecture matching the ELF.
   * - ``Remote Target`` (``Host name or IP address``
     - Use ``localhost`` and the GDB port above so GDB connects to the model stub.
   * - ``Port number``)
     - Use ``localhost`` and the GDB port above so GDB connects to the model stub.

Model has no physical probe serial number and no standard QEMU-style ``-M`` / ``-cpu`` arguments; its options depend entirely on the runner. Check the final command line in the Console.

Startup Tab
^^^^^^^^^^^

|image114|

.. list-table:: Model - Startup tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Initial Reset``
     - Enable only if the runner implements a reset; otherwise leave it empty.
   * - ``Load symbols``
     - Keep it checked even when the runner already loaded the ELF.
   * - ``Load executable``
     - Disable it when the runner loaded the ELF through an image / ``--elf`` option; otherwise let GDB ``load`` the program.
   * - ``Use project binary``
     - Reuse the ELF selected on the Main tab.
   * - ``Symbols offset (hex)``
     - Load offsets for a raw binary. Leave them empty or 0 for an ELF.
   * - ``Executable offset (hex)``
     - Load offsets for a raw binary. Leave them empty or 0 for an ELF.
   * - ``Set program counter at (hex)``
     - Enter the start address for RAM debugging or a custom entry point. Normally left unchecked.
   * - ``Set breakpoint at``
     - ``main`` for application debugging, ``Reset_Handler`` for startup code, or empty with Resume off to stop at the first instruction.
   * - ``Resume`` / ``Continue``
     - Run to the first breakpoint. Uncheck it to stop at the entry point.
   * - ``Pre-run / Run / Restart commands``
     - Extra GDB commands. A model may not support hardware-debugger-style ``monitor ...`` commands; check the console output first.
   * - ``Debug in RAM``
     - A model is a memory image, so this distinction is normally unnecessary.

Source Tab
^^^^^^^^^^

|image115|

.. list-table:: Model - Source tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Source Lookup Path``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Add``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Remove``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Up``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Down``
     - Define the source search containers and their order. The current project and the DWARF paths in the ELF are used by default.
   * - ``Path Mapping`` / ``Compilation Directory``
     - Map build-machine paths to local paths. Required when the ELF was built by CI on Linux and you debug on Windows.
   * - ``Workspace`` / ``Project`` / ``Absolute Path``
     - Use Workspace / Project for local sources and Absolute Path for external SDKs.
   * - ``Search for duplicate source files``
     - Watch the order when several files share the same name.

Common Tab
^^^^^^^^^^

|image116|

.. list-table:: Model - Common tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``Save as -> Local file`` / ``Shared file``
     - Store the ``.launch`` file locally or in the project for team reuse. Prefer ``${workspace_loc}``.
   * - ``Display in favorites menu``
     - Add the configuration to the Run / Debug drop-down menu.
   * - ``Allocate Console`` / ``Show Console``
     - Show runner, GDB, model trace and firmware UART output. Enable it when troubleshooting.
   * - ``Launch in background``
     - Do not block the UI during launch.
   * - ``Encoding``
     - Console encoding; use ``UTF-8`` for garbled Chinese logs.
   * - ``Standard Input / Output``
     - Redirect trace / UART output to a file when it floods the console.

SVD Path Tab
^^^^^^^^^^^^

|image117|

.. list-table:: Model - SVD Path tab
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Option
     - Purpose and recommendation
   * - ``SVD file / Path``
     - CMSIS-SVD XML for the model's virtual peripherals, used by the Peripherals and Memory views. Leave it empty if none is available.
   * - ``Browse...`` / ``Variables...``
     - Select the file or insert an Eclipse variable.
   * - ``Enable / Use SVD`` / ``Refresh / Reload``
     - Enable parsing, and reload after editing bit-field definitions.

SVD does not participate in the connection and cannot create peripherals the model does not emulate.

Recommended settings (Model)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

* Main: select ``Debug/app.elf``; keep Build before launch enabled.
* Debugger: start the model locally, select ``Nuclei RISC-V Core`` / ``Download`` / ``R/W length``, keep ``GDB port = 1234``, and connect to ``localhost:1234`` with a GDB matching the ELF architecture. Enable ``RVTrace`` only when you need a trace file.
* Startup: use no initial reset, keep ``Load symbols`` and ``Load executable`` on with the project binary, set the breakpoint to ``main`` and enable ``Continue``.
* Source: configure path mapping when the ELF was built by CI.

Troubleshooting (Model)
^^^^^^^^^^^^^^^^^^^^^^^

.. list-table:: Model symptoms and first checks
   :class: config-table
   :header-rows: 1
   :widths: 40 60

   * - Symptom
     - First checks
   * - ``Connection refused :1234``
     - The runner exited, ``--gdb-port`` is missing, the port is in use, or Wait for GDB is not configured.
   * - Model exits immediately
     - Config and working directory paths, unrecognized runner options, and ISA / memory-map mismatches.
   * - Program runs past ``main`` immediately
     - Enable ``Start paused`` / ``Wait for GDB``.
   * - Duplicate ``load`` or strange breakpoints
     - Choose one loading path: runner image plus ``Load symbols``, or GDB ``load`` without the image option.
   * - Stops in assembly, no source
     - ELF ``-g``, path mapping for CI builds, and whether Main, the model image and Startup use the same ELF.
   * - Huge model logs / UI stalls
     - Turn off trace or lower the log level, and redirect standard output to a file on the Common tab.
   * - Flash Programming tab missing
     - Expected: use the runner image option, Startup's ``Load executable`` or a script.


.. _ide_projectrun_3:

Debugging and Running a Project with the HummingBird Debugger and OpenOCD
-------------------------------------------------------------------------

Installing the HummingBird Debugger Driver
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. note::
    Starting with version 2021.02, Nuclei Studio's OpenOCD is driver-free on Windows. Windows users on this version or later can skip this section; Linux users must still configure the driver. Users on earlier versions must install the driver as described below.

Installing the Driver on Windows
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Once the program builds successfully, it can be downloaded to the FPGA prototype board and run. First, connect the prototype board to the host PC as follows.

Plug one end of the HummingBird debugger into a USB port on the host PC and the other end into the prototype board. Because the HummingBird debugger also ``converts the UART output of the prototype board to USB``, once the debugger is recognized by the host PC (that is, once the driver is installed successfully), the host detects it as a COM serial port. You can find the COM port number (for example, COM11) under the ``Ports (COM & LPT)`` category in the host PC's Device Manager. This serial port serves as the printf output interface for the program running on the prototype board.

|image5|

.. note::
   If Windows on the host PC cannot recognize the HummingBird debugger's USB connection, you need to install the driver. Download the driver from https://www.nucleisys.com/developboard.php#debuggerkit and install it.
   
.. note::
   Before downloading through the ``HummingBird debugger``, make sure it is correctly recognized by Windows: the ``HBird-Driver.exe`` driver must be installed as described in this section, and the COM port number must appear in Device Manager.

Installing the Driver on Linux
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To install the driver on Linux:

-  1: Connect the development board to the Linux host and make sure the USB device is recognized. If you are using a virtual machine, make sure the board is connected to the virtual machine.

   |image6|

-  2: Run ``lsusb`` in the console to view the device information; for example:

.. code-block:: shell

   Bus 001 Device 010: ID 0403:6010 Future Technology Devices International, Ltd FT2232xxxx

-  3: In the console, run ``sudo vi /etc/udev/rules.d/99-openocd.rules`` to open the 99-openocd.rules file, enter the following content, then save and exit.

.. code-block:: shell

   SUBSYSTEM=="usb", ATTR{idVendor}=="0403",

   ATTR{idProduct}=="6010", MODE="664", GROUP="plugdev"

   SUBSYSTEM=="tty", ATTRS{idVendor}=="0403",

   ATTRS{idProduct}=="6010", MODE="664", GROUP="plugdev"

-  4: Disconnect the debugger and reconnect it.

-  5: Run ``ls /dev/ttyUSB*`` to view the ``ttyUSB`` information; for example:

   .. code-block:: shell
      
      /dev/ttyUSB0
      
      /dev/ttyUSB1

-  6: Run ``ls -l /dev/ttyUSB1`` to view the group information; for example: 

   .. code-block:: shell

       crw-rw-r-- 1 root plugdev 188, 1 Nov 28 12:53 /dev/ttyUSB1

..

   As shown, ``ttyUSB1`` now belongs to the ``plugdev`` group. Next, add your user to the ``plugdev`` group (the group name may differ between environments; adjust it to your actual situation). Run ``whoami`` to view the current user name, denoted below as ``<your_user_name>``.

-  7: Run ``sudo usermod -a -G plugdev <your_user_name>`` to add yourself to the plugdev group. You must reboot or log out for the change to take effect.

-  8: Run ``groups`` to confirm that the current user belongs to the ``plugdev`` group. If ``plugdev`` appears in the output, the user was added successfully; otherwise, try rebooting.

-  9: Check that all GCC dependencies are present. If any dependency is missing, run ``sudo apt install libncursesw5 libtinfo5`` to install it.

.. code-block:: shell

   cd NucleiStudio/toolchain/gcc/bin/

   # for gcc10, try the command below
   ldd ./riscv-nuclei-elf-gdb
   # for gcc13/gcc14 and later versions
   ldd ./riscv64-unknown-elf-gdb


|image7|

Debug Configuration
~~~~~~~~~~~~~~~~~~~

Using the Debug Configuration Generated by Nuclei Studio
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To simplify debugging, Nuclei Studio generates Debug Configuration launch files by default when a project is created, based on the Nuclei Package (NPK) configuration.

|image8|

Expand the project, select the corresponding ``test_debug_openocd.launch`` file, and choose ``Run as/Debug as->test_debug_openocd`` from the right-click menu to run or debug the project with the corresponding Debug Configuration.

|image9|

.. note::
   The screenshots may not always be up to date, so figures and text may differ. In that case, follow the text and the behavior of your actual version.

You can view the details of the Debug Configurations in the Launch Bar.

|image10|

|image11|


Creating and Configuring a Debug Configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To create and configure a Debug Configuration in Nuclei Studio:

In the Nuclei Studio main menu bar, select ``Run—>Debug Configurations``.

|image12|

In the dialog that opens, if there is no debug configuration for the current project, right-click ``GDB OpenOCD Debugging`` and select ``New`` to create a new debug configuration ``hello_world_demo Debug`` for the project.

|image13|

Make sure ``Project`` is the project you want to debug, and that ``C/C++ Application`` points to the correct ELF file to debug.

|image14|


Select the Debugger tab of the debug configuration ``hello_world_demo Debug``, and enter ``-f "nuclei_sdk/SoC/evalsoc/Board/nuclei_fpga_eval/openocd_evalsoc.cfg"`` in the Config options field so that OpenOCD uses the correct configuration file. The configuration file here (*nuclei_sdk/SoC/evalsoc/Board/nuclei_fpga_eval/openocd_evalsoc.cfg*) must match the actual OpenOCD configuration file path in your project. For example, if the project is imported using a Makefile, change the content here to ``-f "SoC/evalsoc/Board/nuclei_fpga_eval/openocd_evalsoc.cfg"``.

If the current core is a 32-bit RISC-V core, make sure the Commands field includes ``set arch riscv:rv32``.

If the current core is 64-bit, use ``set arch riscv:rv64`` instead.

.. _ide_projectrun_timeout:

.. note::

   Launch Timeout is a new configuration option introduced in Nuclei Studio 2025.10.
   In some scenarios OpenOCD starts very slowly, and if Nuclei Studio does not detect the OpenOCD startup within the default 10 s, the launch times out. Use Launch Timeout to adjust the timeout period.

|image15|




Select the Startup tab of the debug configuration ``hello_world_demo Debug``, and make sure ``Debug in RAM``, ``Pre-run/Restart reset``, ``Set Breakpoint at Main``, and ``Continue`` are checked.

|image16|

When the configuration is complete, click ``Apply`` at the bottom right to save the settings.

All these settings are implemented as GDB commands and are executed in the order listed. For a description of each option and its recommended value, see :ref:`OpenOCD Startup options <ide_debug_configuration_reference>`.

For Semihosting, enable ``Enable Arm Semihosting`` here or add ``arm semihosting enable`` directly to the OpenOCD configuration file. For more details, see:

- :ref:`How to build a project that supports Semihosting <faq_how_to_build_semihosting_project>`
- :ref:`How to debug a Semihosting-enabled project with J-Link <faq_debug_semihosting_project_with_jlink>`

The ``Pre-run/Restart reset`` option issues ``monitor reset``: OpenOCD drives the ``nReset`` signal, which resets the core and usually the peripherals and clears the RAM content. When debugging in RAM with this option enabled, also enable ``Debug in RAM``.

The following figure shows the description of ``nRESET`` in the RISC-V Debug Spec.

|image61|


Debugging the Program on the Prototype Board
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Before debugging on the development board, you need to open the serial port to observe the printf output.

To open the serial port on Windows:

Open the serial terminal built into Nuclei Studio: select ``Window>Show View>Terminal``, and, as shown in the figure, click the monitor icon to open the serial port settings.

|image17|

In the window, set Choose terminal to Serial Terminal, enter the ``serial port number`` (COM11 is used as an example here) and the ``baud rate (set to 115200)``, adjust the other parameters as needed, and then click the ``OK`` button.

|image18|

To open the serial port on Linux:

Open the Terminal built into Nuclei Studio: select ``Window>Show View>Terminal``, and click the monitor icon to open the terminal settings. Select ``Local Terminal`` for Choose terminal, and click OK to open the Terminal.

|image19|

Enter ``minicom /dev/ttyUSB1 115200`` in the window to open the serial port; you can then view the serial port output in Nuclei Studio.
   
|image20|


To debug a program running on the prototype board, use the Nuclei Studio IDE. Because the IDE runs on the host PC while the program runs on the prototype board, this kind of debugging is also called ``online debugging`` or ``remote debugging``.

The following steps use 1_helloworld as an example to perform online debugging on the evalsoc prototype board with the Nuclei Studio IDE:

.. note:: demosoc was removed in Nuclei SDK 5.0; use evalsoc instead.

Make sure the debug settings are correct. Right-click the 1_helloworld project and select ``Debug As –>Debug Configuration`` to open the debug settings page, then select the previously created configuration and check it.

|image21|

After confirming the settings are correct, select Debug in the drop-down box. The icon on the left changes to a bug icon; click it to enter debug mode and download the program to the development board.

|image22|

If the download succeeds, the debug perspective opens.

   -  At marker 1: step, run, and assembly-level debugging functions.

   -  At marker 2: the arrow indicates the current execution position of the program.

   -  At marker 3: double-click in the left margin of a code line to set a breakpoint on that line; double-click again to remove the breakpoint.

   -  At marker 4: switch between edit mode and debug mode here.

   -  At marker 5: in-function variables are displayed here.

   -  At marker 6: register values are viewed here. The figure shows the current value of the PC register.

   -  At marker 7: click the red button here to exit debug mode.

   -  Below marker 8: GDB console commands can be used here for debugging.

|image23|


Downloading and Running the Program
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

After debugging confirms there are no problems, the program can be downloaded to the development board. Click the drop-down box to switch to run mode; the icon on the left then changes to a green run button. Click it to download the program to the development board and run it. Because debugging and downloading use the same configuration file, no further setup is required.

|image24|

Once the program runs normally, the serial port correctly prints messages such as helloworld.

|image25|

To stop the program and disconnect, click the red button in the console view.

|image26|

.. _ide_nuclei_projectrun_jlink:

Debugging and Running a Project with J-Link
-------------------------------------------

.. note::

   If you are using J-Link GDB Server, read the corresponding J-Link documentation to learn about its usage; see https://kb.segger.com/J-Link_GDB_Server

Installing the J-Link Driver and Importing the RTT Files
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The HummingBird Evaluation Board also supports debugging with J-Link. Go to the J-Link page on the SEGGER website (https://www.segger.com/downloads/jlink/#J-LinkSoftwareAndDocumentationPack), download the latest J-Link driver for your operating system, and install it. Note that the J-Link version must be later than v6.62.

If you use the serial port for print output, you can skip the rest of this section. If you want to use J-Link RTT for print output, follow the steps below to configure it.

Open the settings page of the current project, and under the ``Resource`` option click the icon marked with the red box to quickly open the project directory.

|image27|

Create a new ``SEGGER`` folder under ``nuclei_sdk/SoC/evalsoc/Common/Source/Stubs`` to store the RTT-related files.

|image28|

After installation, open the root directory of the J-Link driver and extract ``SEGGER_RTT_V680d.zip`` under ``Samples -> RTT`` (the exact archive name may vary by version). From the extracted files, copy ``SEGGER_RTT.c``, ``SEGGER_RTT.h``, and ``SEGGER_RTT_Conf.h`` from the RTT folder, as well as ``SEGGER_RTT_Syscalls_GCC.c`` from the Syscalls folder, into the newly created SEGGER folder.

|image29|

|image30|

Finally, open ``SEGGER_RTT_Syscalls_GCC.c`` in the IDE and comment out the line containing ``#include <reent.h>``.

|image31|


Next, add the SEGGER folder to the include paths: open the settings page of the current project and add the SEGGER folder path to the includes.

|image32|


Then remove the original write function: right-click the ``write.c`` file under ``nuclei_sdk/SoC/evalsoc/Common/Source/Stubs`` and select ``Resource Configurations –> Exclude from Build``. As shown in the figure, select ``Select All`` and click ``OK``.

|image33|

To switch back to serial port printing later, remove the SEGGER folder in the same way and add the ``write.c`` file back to the build.

|image34|

.. _ide_debug_configuration:

Debug Configuration
~~~~~~~~~~~~~~~~~~~~


Using the Debug Configuration Generated by Nuclei Studio
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To simplify debugging, Nuclei Studio generates Debug Configuration launch files by default when a project is created, based on the NPK configuration.

|image35|

Expand the project, select the corresponding ``test_debug_jlink.launch`` file, and choose ``Run as/Debug as->test_debug_jlink`` from the right-click menu to run or debug the project with the corresponding Debug Configuration.

|image36|

You can view the details of the Debug Configurations in the Launch Bar.

|image37|

|image38|


.. _ide_create_debug_configuration:

Creating and Configuring a Debug Configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To create and configure a Debug Configuration for J-Link debugging and downloading:

Select ``Run—>Debug Configurations`` in the menu bar. In the dialog that opens, if there is no debug configuration for the current project, right-click ``GDB SEGGER J-Link Debugging`` and select ``New Configuration`` to create a new debug configuration ``1_helloworld Debug`` for the project.

|image39|

Make sure ``Project`` is the project you want to debug, and that ``C/C++ Application`` points to the correct ELF file to debug.

|image40|

Open the Debugger tab and make sure ``Start the J-Link GDB server locally`` at position 1 is selected.

Position 2 must point to the correct path of JLinkGDBServerCL.exe.

Position 3 is the core in use; N307 is used as an example here, so enter N307. If you use the RV-STAR development board, enter GD32VF103VBT6 here. For other development boards, see the J-Link Supported Devices page: https://www.segger.com/downloads/supported-devices.php

At position 4, select ``Interface`` as JTAG and ``initial speed`` as Auto.

At position 5, confirm that it matches the GDB settings in use.

If you modified anything, click ``Apply`` at position 6 to save.

|image41|


Open the ``Startup`` tab, make sure JTAG/SWD Speed is Auto, that ``set Breakpoint at main``, ``Continue``, ``Pre-run/Restart reset``, and ``RAM application`` are checked, and that the ``Initial Reset and Halt`` option is unchecked.

|image42|

If you changed any of the above settings, click ``Apply`` at the bottom right to save them; if nothing changed, click ``Close``.

.. _ide_debug_on_prototype_board:

Debugging the Program on the Prototype Board
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Debugging with J-Link on the HummingBird Evaluation Board requires jumper wires. Connect J-Link to the board at the position marked with the red box.

|image43|

Connect VTref to the ``V3.3`` connector on the board and the other pins to the JTAG interface. Each pin's silkscreen label is printed right next to it, so connect the pins one-to-one accordingly. The final physical connection is shown below.

|image431|


Before debugging on the board, if you use serial port printing, connect the UART pins on the JTAG header to your host, and then open the serial port to observe the printf output. If you use RTT printing, open ``J-Link RTT Viewer`` to view the printf output. Configure it as shown in the figure and select USB as the connection method. Set Specify Target Device according to the core in use; N307 is used as an example here. Set Target Interface & Speed to ``1000kHz``, which can be adjusted based on actual use. Select ``Auto Detection`` for RTT Control Block.

|image44|

Select Debug in the Launch Bar drop-down box. The icon on the left then changes to a bug icon; click it to enter debug mode and download the program to the development board.

|image45|

If the program downloads successfully, Nuclei Studio opens the debug perspective.

-  At marker 1: step, run, and assembly-level debugging functions.

-  At marker 2: the arrow indicates the current execution position of the program.

-  At marker 3: double-click in the left margin of a code line to set a breakpoint on that line; double-click again to remove the breakpoint.

-  At marker 4: switch between edit mode and debug mode here.

-  At marker 5: in-function variables are displayed here.

-  At marker 6: register values are viewed here.

-  At marker 7: click the red button here to exit debug mode.

-  Below marker 8: GDB console commands can be used here for debugging.

|image46|


Downloading and Running the Program
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

After debugging confirms there are no problems, the program can be downloaded to the development board. Click the drop-down box to switch to run mode; the icon on the left then changes to a green run button. Click it to download the program to the development board and run it.

|image47|

Because debugging and downloading use the same configuration file, no further setup is required. The RTT Viewer correctly prints messages such as helloworld.

|image48|

To disconnect, click the red button in the console view.

|image49|

.. _ide_projectrun_50:

Debugging and Running a Project with DLink
------------------------------------------

DLink is a RISC-V debugger developed by Nuclei System Technology based on RV Link, with iterative feature upgrades on top of RV Link that make it better suited to Nuclei Studio use cases. DLink currently supports debugging and running single-core RISC-V projects only, and is already in mass production. The actual device is shown below. For the DLink firmware download, see https://github.com/Nuclei-Software/nuclei-dlink/wiki/upload-dlink-firmware.

.. note::
   
   The **Nuclei WeChat video channel** has a video on **how to debug a program with DLink in Nuclei Studio**. Search for the **Nuclei video channel** in WeChat to view the related content.

|image50|

To debug with DLink, select ``Run -> Run Configurations`` in the Nuclei Studio menu to open the Run Configurations page, and configure a DLink Debug Configuration: double-click ``GDB Custom Debugging`` to create a new configuration, and configure the Main tab as follows:

|image51|

**To install the driver on Windows**:

   Open the GD website, search for GD32VF1, find GD32 Dfu Drivers in the list, and download and install it.

   Address: https://www.gd32mcu.com/en/download/7?kw=GD32VF1

   |image52|


**To install the driver on Linux**:

-  1: Connect the development board to the Linux host and make sure the USB device is recognized.

-  2: Run ``lsusb`` in the console to view the device information; for example:

.. code-block:: shell

   Bus 003 Device 057: ID 28e9:018a GDMicroelectronics Dlink Low Cost Scheme

-  3: In the console, run ``sudo vi /etc/udev/rules.d/50-dlink.rules`` to open the 50-dlink.rules file, enter the following content, save and exit, and then run ``sudo udevadm control --reload``.

.. code-block:: shell

   SUBSYSTEM=="usb", ATTR{idVendor}=="28e9",

   ATTR{idProduct}=="018a", MODE="664", GROUP="plugdev"

   SUBSYSTEM=="tty", ATTRS{idVendor}=="28e9",

   ATTRS{idProduct}=="018a", MODE="664", GROUP="plugdev"

-  4: Disconnect the debugger and reconnect it.

-  5: Run ``ls /dev/ttyACM*`` to view the ttyACM information; for example:

.. code-block:: shell
   
   /dev/ttyACM0 /dev/ttyACM1 

-  6: Run ``ls -l /dev/ttyACM0`` to view the group information; an example output is shown below. As shown, ``ttyACM0`` belongs to the ``dialout`` group. Next, add your user to the ``dialout`` group (the group name may differ between environments; adjust it to your actual situation). Run ``whoami`` to view the current user name, denoted below as ``<your_user_name>``.

.. code-block:: shell
   
   crw-rw-r-- 1 root dialout 166, 0 Jun 28 15:25 /dev/ttyACM0

-  7: Run ``sudo usermod -a -G dialout <your_user_name>`` to add yourself to the dialout group. You must reboot or log out for the change to take effect.

-  8: Run ``groups`` to confirm that the current user belongs to the ``dialout`` group. If ``dialout`` appears in the output, the user was added successfully; otherwise, try rebooting.

Then configure the Debugger tab as follows. Custom Debugging supports multiple modes; because DLink is used here, select DLink. Nuclei Studio uses ``Server check flag`` to confirm whether the server has started normally: when the Custom GDB Server starts normally, it outputs a string, and Nuclei Studio checks this string to confirm that the Custom GDB Server has started; with DLink, this field can be left empty. In Config options, configure the corresponding connection file ``dlink_gdbserver.cfg``; a reference configuration file is available in the ``<NucleiStudio>/toolchain/dlink`` directory.

|image53|

|image54|

On Windows, once the DLink connects the PC and the development board, a green LED and a blue LED light up, indicating that the DLink is working properly. If they do not, press the NRST button to reset it.

|image55|

After the DLink is connected, two COM ports appear in the serial port tool. One COM port is used for serial output — generally the COM port with the lower number is used for debugging — and the other is used for serial data exchange. Specify the COM port used for data exchange in ``dlink_gdbserver.cfg`` by configuring ``serial port`` and ``serial baud``, for example ``serial port COM1`` and ``serial baud 115200`` on Windows, or ``serial port ttyACM0`` and ``serial baud 115200`` on Linux. If they are not configured, DLink uses the COM port with the lower number and its corresponding baud rate as the defaults. The following is a reference configuration on Windows:

|image56|

Start debugging. If the configuration is correct, the Console shows the following output, and the DLink lights up green.

|image57|

Use a serial port tool to connect to the other serial port.

|image58|

If the serial port shows the correct output as expected, DLink debugging works properly. The remaining steps are largely the same as with OpenOCD.

|image59|


.. _ide_connect_to_target:

Connect to Running Target
---------------------------

To support connecting directly to a development board, Nuclei Studio provides the ``Connect to Running Target`` feature. This feature connects directly to a running hardware target board, allowing you to perform operations such as reading board-related information, which greatly improves development efficiency.

In Nuclei Studio, ``Connect to Running Target`` supports only OpenOCD and J-Link. The following example demonstrates its usage with OpenOCD.

Using the ``Connect to Running Target`` feature is very simple. Connect the development board and create a demo project. After the project is built, select the project and click ``Connect to Running Target`` from either the right-click menu or the IDE tool menu.

|image75|

In the console window, you can see GDB trying to connect to the development board.

|image76|

Once the IDE is connected to the development board, you can use the IDE's ``Debugger Console`` tool to send GDB commands to view the board's current information.

|image77|

.. _projectrun_cpu_information:
.. _ide_cpu_information:

CPU Information
----------------

CPU Information View
~~~~~~~~~~~~~~~~~~~~~

CPU Information targets Nuclei-series RISC-V cores and provides two tabs:

1. CPU Information: shows ``MARCHID / MHARTID / MIMPID / ISA / Version`` per hart in single-core/multi-core, and decodes the ``MISA`` extension bits and Nuclei configuration CSRs (``mcfg_info`` / ``micfg_info`` / ``mdcfg_info``) bit by bit in the details panel;
2. CPU Fault Analysis: for each detected hart, categorically shows the current mode, trap source (``mcause`` / ``scause``), trap vector (``mtvec`` / ``stvec``), M/S-mode CSRs, delegation status, page faults, etc.

The PC / CSR / page-fault virtual address in the view provide clickable links that jump to the source code, :ref:`RISC-V Reference <ide_riscv_reference>`, and :ref:`MMU View <ide_mmu_view>` respectively, forming a linked debugging chain.

.. note::

   When an older Nuclei Studio does not have this view built in, you can still use the command way to view CPU Information: send ``info reg misa`` or ``monitor nuclei cpuinfo`` in the ``Debugger Console``; the latter output must be viewed in the ``gdb trace`` view. See :ref:`View CPU Information via GDB Commands <ide_cpu_information_legacy>` for the complete steps.



Open it via the menu ``Window -> Show View -> Other...``, search for ``CPU Information``, and click ``CPU Information`` to open the view. The view has two pages: CPU Information and CPU Fault Analysis.

|image91|

Prerequisite: the target must be connected and halted (values are read-only and no register is written).

1. Open the view.
2. Start debugging and let the target halt (Suspend or hit a breakpoint).
3. Click ``Get/Refresh CPU Info`` → the table lists each hart's ``MARCHID / MHARTID / MIMPID / ISA / Version``.
4. Select a row → the lower "CPU Info:" panel shows that hart's raw output, MISA decode, and Nuclei configuration CSR decode.
5. When fault analysis is needed, switch to the CPU Fault Analysis tab, click ``Analyze Fault``, then click a Hart tab to view.

CPU Information
^^^^^^^^^^^^^^^^^^^^^

Example output from UX900 + OpenOCD:

.. code-block:: text

   Hart ID = 1   MARCHID = 0x900   MHARTID = 0x0   ISA = RV64ABCDFIMSU   Version = 4.2.0

|image92|

**Meaning of table columns**

.. list-table::
   :class: config-table
   :header-rows: 1

   * - Column
     - Meaning
     - Remarks
   * - Hart ID
     - hart index
     - In multicore, the tab also shows the corresponding GDB thread number
   * - MARCHID
     - Architecture ID (marchid)
     - Measured 0x900 on UX900
   * - MHARTID
     - hart ID (mhartid)
     - Usually 0x0 for single core
   * - MIMPID
     - Implementation ID (mimpid)
     - May be 0x0; shows N/A when unavailable
   * - ISA
     - Instruction set string
     - Contains S means supervisor mode is present
   * - Version
     - CPU version
     - e.g. 4.2.0

**CPU Info detail panel**


The panel content is in three segments:

1. The first segment: cleaned raw output, such as ``Nuclei CPU Detected: ...``, ``Feature: ...``;
2. After ``=== RISC-V Info ===``: key-value pairs parsed from ``monitor riscv info``;
3. Further on: MISA bit decode + Nuclei configuration CSR expansion — ``mcfg_info`` (TEE / ECC / ECLIC / PLIC / ILM / DLM / Cache / SMP features), ``micfg_info`` / ``mdcfg_info`` (ILM / DLM sizes and Cache geometry parameters).

**Determining whether the core supports MMU**

You can use this view to judge, but be cautious: check whether the ISA string contains S; more reliably check bit18 of ``misa``; but neither is a sufficient condition (in real tests there have been cases where the ISA contains S and misa bit18 is also 1, yet ``csrw satp`` still triggers an illegal instruction exception). Ultimately the criterion is whether ``satp`` can be successfully read and written; see :ref:`MMU View <ide_mmu_view>`.

**Troubleshooting**

- Symptom: ``MARCHID / MHARTID / MIMPID`` are all N/A, but ISA / Version have values. Usually caused by the OpenOCD version or the level of monitor command support. Confirm whether OpenOCD supports the ``monitor nuclei cpuinfo`` command; the GDB commands and responses sent by the view are echoed to the "Nuclei CPU Info" console, which can be used for comparison.
- Symptom: ``MIMPID`` is still N/A. Some cores/versions do not provide a valid mimpid value, which is normal and does not affect the use of other fields.

**Known limitations**

- Values must be taken while the target is halted; no refresh during running.
- Depends on OpenOCD's monitor command support; different versions may return different content, and the view has done fault-tolerant format parsing.
- Values are read-only and no register is modified.

**From opening the view to analyzing a fault**


1. The target is connected and halted (CPU Information also only takes values while the target is halted).
2. Open the view: menu ``Window -> Show View -> Other... -> CPU Information``.
3. Click ``Get/Refresh CPU Info``; the table lists each hart's MARCHID / MHARTID / MIMPID / ISA / Version.
4. Select a row; the lower "CPU Info:" panel shows the raw output, MISA bit-field decode, and Nuclei configuration CSR expansion.
5. Fault analysis: switch to the CPU Fault Analysis tab, click ``Analyze Fault``, then click a Hart tab to view the current mode, trap source, trap vector, M/S-mode CSRs, etc. by category tree.
6. Linked debugging: the PC / CSR / page-fault virtual address in the panel are blue clickable links, jumping to the source code, the RISC-V Reference view, and the MMU view respectively.

CPU Fault Analysis
^^^^^^^^^^^^^^^^^^

The CPU Fault Analysis tree organizes the analysis results by category nodes: General / Architecture / Current Mode / Trap Analysis / Trap Vector / M-mode Registers / S-mode Registers / Delegation Status / Read Errors.

Key points:

- The trap type is given as a text description rather than just an ``mcause`` number, e.g. ``Load access fault``, ``External interrupt (ECLIC ID n)``, ``NMI Exception``;
- In CLIC/ECLIC mode, ``mpp`` / ``mpie`` / ``minhv`` / ``mpil`` are additionally attached;
- The blue links can be double-clicked: PC → jump to the source line; CSR → open the RISC-V Reference view to inspect that CSR; the page-fault Trap Value → open the MMU view to translate that address.

|image93|


.. _ide_cpu_information_legacy:

View CPU Information via GDB Commands
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. note::

   The newer Nuclei Studio has the **CPU Information** feature built in; it is recommended to view and decode each hart's information directly through the view. See :ref:`CPU Information <ide_cpu_information>`. The command approach recorded in this section applies to older versions that do not have this feature built in.

After connecting to the running target, you can send the command ``info reg misa`` through the IDE's ``Debugger Console`` tool to view the ``misa`` information of the current CPU. The ``misa`` value is displayed directly in the ``Debugger Console``.

|image78|


You can also send the command ``monitor nuclei cpuinfo`` through the IDE's ``Debugger Console`` tool to view the current Nuclei CPU information. Due to an Eclipse limitation, the Nuclei CPU information may not be displayed in the ``Debugger Console``, but it can be viewed in the ``gdb trace``.

First, enable the ``gdb trace`` feature. In Nuclei Studio, open the menu ``Window -> Preferences``.

|image79|

Search for ``gdb``, and in the GDB configuration page, find and check ``Show the GDB trace console with character limit``.

|image80|

Send the command ``monitor nuclei cpuinfo`` through the IDE's ``Debugger Console`` tool.

|image81|

Then find the ``gdb trace`` view in the ``Console`` window and open it.

|image82|

The Nuclei CPU information can be viewed in the ``gdb trace`` view.

|image83|

.. _ide_flash_programming:

Flash Programming
------------------

To support downloading compiled binary files directly to a hardware development board, Nuclei Studio provides the Flash Programming feature. This feature lets you download a compiled binary file to a hardware development board quickly and conveniently, greatly improving development and debugging efficiency; it also simplifies the workflow, so that a single click downloads the binary file. After the project is built, find Flash Programming and click it to download the binary file.

|image64|

You can also modify its related configuration: click the configuration button in the Launch Bar to open the configuration page, and then select the Flash Programming tab.

|image65|

**Load Program Image**

The file to load. ELF format is used by default, and various other formats are supported, such as ``*.bin, *.hex, *.s19, *.srec, *.symbolsrec``.

|image66|

**Flash Programming Options**

Three Flash Programming options are available:

    - Verify Image: After programming completes, verifies that the programmed image matches the file on the currently connected target device, to ensure that programming succeeded.

    - Reset and Run: After programming completes, resets the CPU and runs it. Note that if Load in RAM is checked, the CPU only runs without a reset (a reset would erase a program loaded into RAM).

    - Load in Ram: When checked, the firmware is downloaded to memory instead of non-volatile storage such as Flash. When selected, the Program Address must be specified.

    .. note::
       
       The firmware download method and the OpenOCD commands used differ depending on whether ``Load in Ram`` is checked. This is described in detail later in this document; read it carefully and choose correctly according to your actual situation.

These parameters correspond to the project's Download mode. Nuclei Studio supports ``DDR/ILM/SRAM/FLASH/FLASHXIP`` by default.

When the project's Download mode is ``DDR/ILM/SRAM``, ``Load in Ram`` must be checked, and the ``Program Address`` must not be empty. The ``Program Address`` here is the first address where the program is loaded into RAM.

In general, the ``Program Address`` can be found in the ``*.map`` file, or by running ``riscv64-unknown-elf-readelf -h /path/to/your.elf`` and checking the Entry point address. This document only describes how to find the ``Program Address`` from the ``*.map`` file.

Open the ``*.map`` file, search for ``Linker script and memory map``, and find the address after ``.init``; that address is the ``Program Address``.

|image72|

When ``Load in Ram`` is selected together with ``Verify Image``, an extra command ``-c "verify_image Debug/test.elf"`` appears in the command line; in this case, the image check is implemented through the ``verify_image`` command.

When ``Load in Ram`` is selected together with ``Reset and Run``, an extra command ``-c "resume 0x80000000; shutdown"`` appears in the command line; in this case, the system may be forcibly reset after loading through the ``resume`` command.

.. code-block:: console

    -c "set BOOT_HARTID 0;" 
    -f "nuclei_sdk/SoC/evalsoc/Board/nuclei_fpga_eval/openocd_evalsoc.cfg" 
    -c 'echo "Start to program Debug/test.elf to 0x80000000"' 
    -c "load_image Debug/test.elf" 
    -c "verify_image Debug/test.elf" 
    -c "resume 0x80000000; shutdown"

|image73|

When the project's Download mode is ``FLASH/FLASHXIP``, ``Load in Ram`` is not checked, and the ``Program Address`` must be empty.

When ``Verify Image`` is selected, an extra command ``verify`` appears in the command line; in this case, the image check is implemented through the ``verify`` command.

When ``Reset and Run`` is selected, an extra command ``reset`` appears in the command line; in this case, the system may be forcibly reset after loading through the ``reset`` command.

.. code-block:: console

    -c "set BOOT_HARTID 0;" 
    -f "nuclei_sdk/SoC/evalsoc/Board/nuclei_fpga_eval/openocd_evalsoc.cfg" 
    -c 'echo "Start to program Debug/test.elf"' 
    -c "program Debug/test.elf verify reset exit"

|image74|

**OpenOCD Flash Programming Command line**

The Flash Programming parameters are ultimately executed through OpenOCD. By default, the ``Customize openocd flash programming command line`` option is unchecked. When you check ``Customize openocd flash programming command line``, all other related options are disabled, and you can directly enter a custom command in the input box below.

If you are familiar with OpenOCD commands, you can customize the command to meet specific needs. However, if you are not familiar with OpenOCD command-line operations, leave this option unchecked to avoid configuration errors.

|image70|

After configuring the parameters as needed, click Flash Programming to download the binary code to the hardware. A successful download result is shown below.

|image71|

.. _projectrun_flash_erase:

Flash Erase
------------

In real development there is often a need to erase Flash independently **without starting a full debug or download session**: for example, to let the chip restart from a blank state to rule out interference from old firmware/residual data, to clear a write-protected region so it can be programmed again, or to erase only a certain sector / address range while keeping the rest. If every erase required first establishing a GDB debug connection and then exiting, it would be cumbersome and could introduce unnecessary side effects, so it is provided as an independent entry point that can be triggered from the toolbar or the right-click menu.

Flash Erase provides an entry point independent of the debug session, driving OpenOCD directly to erase the target chip's Flash, and exiting immediately after the erase completes (no GDB start, no program download).

It shares the same set of launch configuration attributes as Erase Before Programming in the debug/download flow, but they are triggered differently: Flash Erase is triggered independently via the toolbar or right-click menu, while Erase Before Programming is executed as a pre-download step when debug/download starts. Three erase modes are supported:


.. note::

   Checking **Erase before programming** on the Flash Programming page is what assembles the erase command into the download flow; the independent Flash Erase is not affected by that switch and executes immediately on click.

* **Full Chip Erase (entire chip erase)**
* **Erase by Sectors (erase by sector range)**
* **Erase by Address Range (erase by address range, optional pad / unlock)**

Full Chip Erase
~~~~~~~~~~~~~~~~~

|image85|

**Parameters**

You only need to specify the Flash Bank Number (the Flash bank index, which can be checked with ``flash list``; it is usually ``0`` for Nuclei/RISC-V), and all sectors on that bank will be erased.

**Generated OpenOCD command**

::

   flash erase_sector <bank> 0 last

Example: ``openocd -c "flash erase_sector 0 0 last" -c exit``

Erase by Sectors
~~~~~~~~~~~~~~~~~~

|image86|

**Parameters**

* Flash Bank Number (Spinner, range 0–10, default 0)
* First Sector (Spinner, 0–255): starting sector number; ``last`` is a keyword indicating the last sector of that bank
* Last Sector (Spinner, 0–255): ending sector number

``First Sector ≤ Last Sector`` is required; otherwise ``Invalid Sector Range`` pops up.

**Generated OpenOCD command**

::

   flash erase_sector <bank> <first> <last>

Example: ``openocd -c "flash erase_sector 0 2 5" -c exit``

Erase by Address Range
~~~~~~~~~~~~~~~~~~~~~~~~

|image87|

**Parameters**

* Start Address (hex) (default 0x20000000): erase start address; supports ``0x``-prefixed hexadecimal, decimal, and also TCL expressions
* Length (bytes, hex) (default 0x10000): erase length in bytes, same format as the address
* Pad to full sectors (checkbox): expand the range to complete sectors (the part less than one sector is erased as well)
* Unlock before erase (checkbox): unlock the Flash before erasing (needed when write protection is present)

The address / length must be a valid numeric value (hexadecimal ``0x...`` or decimal), otherwise ``Invalid Format`` pops up.

**Generated OpenOCD command**

::

   flash erase_address [pad] [unlock] <addr> <len>

Example: ``openocd -c "flash erase_address unlock 0x20000000 0x10000" -c exit``



Usage
~~~~~~

Use the toolbar button **Flash Erase** or the project's **right-click menu → Flash Erase** (shown only for CDT Managed Build projects). After clicking, the **Flash Erase Configuration** dialog pops up. This dialog is the same as the "Flash Erase Configuration" on the Flash Programming page of the debug configuration.

|image84|

**Full chip erase**:

#. Select the OpenOCD debug configuration in the Launch Bar and make sure the target is connected;
#. Click the toolbar **Flash Erase** or the project's right-click **Flash Erase**;
#. Keep **Full Chip Erase** in the dialog, and fill in the target bank for Bank Number (usually 0);
#. Click **OK**; when ``flash erase_sector 0 0 last`` appears in the Console, the erase starts, and OpenOCD exits automatically after it completes.

|image88|

**Erase by sector**:

#. Open the dialog as above and select **Erase by Sectors**;
#. Fill in Bank / First Sector / Last Sector (ensure First ≤ Last);
#. Click OK to execute.

|image89|

**Erase by address range**:

#. Select **Erase by Address Range**;
#. Fill in Start Address and Length (e.g. ``0x20000000`` / ``0x10000``);
#. If the Flash is write-protected, check **Unlock before erase**; if you want to erase the trailing part that is less than one sector as well, check **Pad to full sectors**;
#. Click OK to execute.

|image90|

Flash Erase starts OpenOCD and executes the above commands through its TCL interpreter; after execution, OpenOCD receives ``-c exit`` and exits automatically. The three modes correspond respectively to OpenOCD's native full-chip erase, sector erase, and address erase capabilities, and all parameters come from the currently selected launch configuration.

**Notes**


* This entry point is independent of the debug session; it does not download or start the program, and only exits after completing the Flash erase;
* If there is no active OpenOCD configuration in the Launch Bar, the toolbar/right-click menu prompts you to switch the configuration first;
* Erasing is a destructive operation; before executing, confirm that the address range matches the actual Flash layout of the target;
* Independent erase cannot show variables / registers; the Console shows OpenOCD TCL output;
* The Bank / Sector upper limits are currently hardcoded to 10 / 255; if the number of target banks or sectors exceeds this range, the code needs to be changed;
* Failure detection relies on OpenOCD (**English**) output; if OpenOCD output is localized, detection may fail;
* Erasing is irreversible; confirm that the address / sector range is correct before executing.



.. |image1| image:: /asserts/nucleistudio/projectrun/image2.png

.. |image2| image:: /asserts/nucleistudio/projectrun/image3.png

.. |image3| image:: /asserts/nucleistudio/projectrun/image4.png

.. |image4| image:: /asserts/nucleistudio/projectrun/image5.png

.. |image5| image:: /asserts/nucleistudio/projectrun/image6.png

.. |image6| image:: /asserts/nucleistudio/projectrun/image7.png

.. |image7| image:: /asserts/nucleistudio/projectrun/image8.png

.. |image8| image:: /asserts/nucleistudio/projectrun/image9.png

.. |image9| image:: /asserts/nucleistudio/projectrun/image10.png

.. |image10| image:: /asserts/nucleistudio/projectrun/image11.png

.. |image11| image:: /asserts/nucleistudio/projectrun/image12.png

.. |image12| image:: /asserts/nucleistudio/projectrun/image13.png

.. |image13| image:: /asserts/nucleistudio/projectrun/image14.png

.. |image14| image:: /asserts/nucleistudio/projectrun/image15.png

.. |image15| image:: /asserts/nucleistudio/projectrun/image16.png

.. |image16| image:: /asserts/nucleistudio/projectrun/image17.png

.. |image17| image:: /asserts/nucleistudio/projectrun/image18.png

.. |image18| image:: /asserts/nucleistudio/projectrun/image19.png

.. |image19| image:: /asserts/nucleistudio/projectrun/image20.png

.. |image20| image:: /asserts/nucleistudio/projectrun/image21.png

.. |image21| image:: /asserts/nucleistudio/projectrun/image22.png

.. |image22| image:: /asserts/nucleistudio/projectrun/image23.png

.. |image23| image:: /asserts/nucleistudio/projectrun/image24.png

.. |image24| image:: /asserts/nucleistudio/projectrun/image25.png

.. |image25| image:: /asserts/nucleistudio/projectrun/image26.png

.. |image26| image:: /asserts/nucleistudio/projectrun/image27.png

.. |image27| image:: /asserts/nucleistudio/projectrun/image28.png

.. |image28| image:: /asserts/nucleistudio/projectrun/image29.png

.. |image29| image:: /asserts/nucleistudio/projectrun/image30.png

.. |image30| image:: /asserts/nucleistudio/projectrun/image31.png

.. |image31| image:: /asserts/nucleistudio/projectrun/image32.png

.. |image32| image:: /asserts/nucleistudio/projectrun/image33.png

.. |image33| image:: /asserts/nucleistudio/projectrun/image34.png

.. |image34| image:: /asserts/nucleistudio/projectrun/image35.png

.. |image35| image:: /asserts/nucleistudio/projectrun/image36.png

.. |image36| image:: /asserts/nucleistudio/projectrun/image37.png

.. |image37| image:: /asserts/nucleistudio/projectrun/image38.png

.. |image38| image:: /asserts/nucleistudio/projectrun/image39.png

.. |image39| image:: /asserts/nucleistudio/projectrun/image40.png

.. |image40| image:: /asserts/nucleistudio/projectrun/image41.png

.. |image41| image:: /asserts/nucleistudio/projectrun/image42.png

.. |image42| image:: /asserts/nucleistudio/projectrun/image43.png

.. |image43| image:: /asserts/nucleistudio/projectrun/image44.png

.. |image431| image:: /asserts/nucleistudio/projectrun/image45.png

.. |image44| image:: /asserts/nucleistudio/projectrun/image46.png

.. |image45| image:: /asserts/nucleistudio/projectrun/image47.png

.. |image46| image:: /asserts/nucleistudio/projectrun/image24.png

.. |image47| image:: /asserts/nucleistudio/projectrun/image48.png

.. |image48| image:: /asserts/nucleistudio/projectrun/image49.png

.. |image49| image:: /asserts/nucleistudio/projectrun/image50.png

.. |image50| image:: /asserts/nucleistudio/projectrun/image51.png

.. |image51| image:: /asserts/nucleistudio/projectrun/image52.png

.. |image52| image:: /asserts/nucleistudio/projectrun/image53.png

.. |image53| image:: /asserts/nucleistudio/projectrun/image54.png

.. |image54| image:: /asserts/nucleistudio/projectrun/image55.png

.. |image55| image:: /asserts/nucleistudio/projectrun/image56.png

.. |image56| image:: /asserts/nucleistudio/projectrun/image57.png

.. |image57| image:: /asserts/nucleistudio/projectrun/image58.png

.. |image58| image:: /asserts/nucleistudio/projectrun/image59.png

.. |image59| image:: /asserts/nucleistudio/projectrun/image60.png

.. |image61| image:: /asserts/nucleistudio/projectrun/image61.png

.. |image62| image:: /asserts/nucleistudio/projectrun/image62.png

.. |image63| image:: /asserts/nucleistudio/projectrun/image63.png

.. |image64| image:: /asserts/nucleistudio/projectrun/image64.png

.. |image65| image:: /asserts/nucleistudio/projectrun/image65.png

.. |image66| image:: /asserts/nucleistudio/projectrun/image66.png

.. |image67| image:: /asserts/nucleistudio/projectrun/image67.png

.. |image68| image:: /asserts/nucleistudio/projectrun/image68.png

.. |image69| image:: /asserts/nucleistudio/projectrun/image69.png

.. |image70| image:: /asserts/nucleistudio/projectrun/image70.png

.. |image71| image:: /asserts/nucleistudio/projectrun/image71.png

.. |image72| image:: /asserts/nucleistudio/projectrun/image72.png

.. |image73| image:: /asserts/nucleistudio/projectrun/image73.png

.. |image74| image:: /asserts/nucleistudio/projectrun/image74.png

.. |image75| image:: /asserts/nucleistudio/projectrun/image75.png

.. |image76| image:: /asserts/nucleistudio/projectrun/image76.png

.. |image77| image:: /asserts/nucleistudio/projectrun/image77.png

.. |image78| image:: /asserts/nucleistudio/projectrun/image78.png

.. |image79| image:: /asserts/nucleistudio/projectrun/image79.png

.. |image80| image:: /asserts/nucleistudio/projectrun/image80.png

.. |image81| image:: /asserts/nucleistudio/projectrun/image81.png

.. |image82| image:: /asserts/nucleistudio/projectrun/image82.png

.. |image83| image:: /asserts/nucleistudio/projectrun/image83.png

.. |image84| image:: /asserts/nucleistudio/projectrun/image84.png

.. |image85| image:: /asserts/nucleistudio/projectrun/image85.png

.. |image86| image:: /asserts/nucleistudio/projectrun/image86.png

.. |image87| image:: /asserts/nucleistudio/projectrun/image87.png

.. |image88| image:: /asserts/nucleistudio/projectrun/image88.png

.. |image89| image:: /asserts/nucleistudio/projectrun/image89.png

.. |image90| image:: /asserts/nucleistudio/projectrun/image90.png

.. |image91| image:: /asserts/nucleistudio/projectrun/image91.png

.. |image92| image:: /asserts/nucleistudio/projectrun/image92.png

.. |image93| image:: /asserts/nucleistudio/projectrun/image93.png

.. |image94| image:: /asserts/nucleistudio/projectrun/image94.png

.. |image95| image:: /asserts/nucleistudio/projectrun/image95.png

.. |image96| image:: /asserts/nucleistudio/projectrun/image96.png

.. |image97| image:: /asserts/nucleistudio/projectrun/image97.png

.. |image98| image:: /asserts/nucleistudio/projectrun/image98.png

.. |image99| image:: /asserts/nucleistudio/projectrun/image99.png

.. |image100| image:: /asserts/nucleistudio/projectrun/image100.png

.. |image101| image:: /asserts/nucleistudio/projectrun/image101.png

.. |image102| image:: /asserts/nucleistudio/projectrun/image102.png

.. |image103| image:: /asserts/nucleistudio/projectrun/image103.png

.. |image104| image:: /asserts/nucleistudio/projectrun/image104.png

.. |image105| image:: /asserts/nucleistudio/projectrun/image105.png

.. |image106| image:: /asserts/nucleistudio/projectrun/image106.png

.. |image107| image:: /asserts/nucleistudio/projectrun/image107.png

.. |image108| image:: /asserts/nucleistudio/projectrun/image108.png

.. |image109| image:: /asserts/nucleistudio/projectrun/image109.png

.. |image110| image:: /asserts/nucleistudio/projectrun/image110.png

.. |image111| image:: /asserts/nucleistudio/projectrun/image111.png

.. |image112| image:: /asserts/nucleistudio/projectrun/image112.png

.. |image113| image:: /asserts/nucleistudio/projectrun/image113.png

.. |image114| image:: /asserts/nucleistudio/projectrun/image114.png

.. |image115| image:: /asserts/nucleistudio/projectrun/image115.png

.. |image116| image:: /asserts/nucleistudio/projectrun/image116.png

.. |image117| image:: /asserts/nucleistudio/projectrun/image117.png
