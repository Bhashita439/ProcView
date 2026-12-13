# ProcView

Command-line tool for inspecting Windows processes, built in C++ with the Win32 API.

```
PID      PPID     NAME                                         THREADS
======   ======   ==========================================   ========
4        0        System                                       150
888      4        smss.exe                                     2
1234     888      notepad.exe                                  3

Modules (notepad.exe)
BASE               SIZE           PATH
================   ============   ============================================================
00007FF6482E0000   20.48MB        C:\Windows\System32\notepad.exe
00007FFB42B20000   1.82MB         C:\Windows\System32\ntdll.dll

Memory:
    Working Set:   18.40MB
    Private Bytes: 6.10MB
```

## Features

- Lists all running processes with PID, PPID, executable name, and thread count
- Filters inspection by process ID (`--pid`) or executable name (`--name`)
- Enumerates loaded modules with base address, size, and full binary path
- Displays process memory usage (`Working Set` and `Private Bytes`)

## Usage

```
procview                     List all running processes
procview --pid <PID>         Inspect a process by PID
procview --name <name>       Inspect a process by executable name
```

**Examples:**

```
procview --pid 1234
procview --name notepad.exe
```

## Building

Requires Visual Studio (or MSVC) with the Windows SDK.

1. Clone the repository:
   ```bash
   git clone https://github.com/Bhashita439/ProcView.git
   ```
2. Open the project in Visual Studio (or compile `ProcView.cpp` with MSVC `cl /EHsc ProcView.cpp`)
3. Build in Release or Debug (x64)

## Dependencies

- `tlhelp32.h` — process and module snapshots
- `psapi.h` — process memory metrics

## Concepts Covered

- `HANDLE` and the Windows object model
- `CreateToolhelp32Snapshot` for enumerating processes and modules
- `OpenProcess` and access control flags
- `PROCESS_MEMORY_COUNTERS_EX` and memory metrics
- Wide strings (`wchar_t`, `LPCWSTR`) and Unicode console output
- Bitwise OR for combining access rights flags
- Struct versioning via `cb` / `dwSize`
- Safe struct casting (`PROCESS_MEMORY_COUNTERS` ↔ `_EX`)

## License

Distributed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for details.

## Author

- **Bhashita Nalluri** — [GitHub](https://github.com/Bhashita439) | [bhashitanalluri1438@gmail.com](mailto:bhashitanalluri1438@gmail.com)
- **Repository:** [https://github.com/Bhashita439/ProcView](https://github.com/Bhashita439/ProcView)
