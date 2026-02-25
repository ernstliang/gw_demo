# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
This is `gw_demo` — a C-based IoT Gateway Demo (v1.2) that bridges Zigbee sub-devices (via UART) to the Tencent QQ IoT Cloud platform. It is built with GNU Make and compiled as a 32-bit Linux binary (`-m32`).

### External SDK dependencies (stubs)
The project depends on two proprietary Tencent shared libraries and headers that are **not included** in the repository:
- `libtxdevicesdk.so` + headers at `/txdevicesdk/` and `/txdevicesdk/include/`
- `libgwsdk.so` at `/GatewaySDK/`
- `TXGWSDK.h` header at `/include/`

The update script creates **stub** versions of these at the system level (outside `/workspace`). The stubs provide the correct type definitions and no-op function implementations so the project compiles and links. The stubs print `[stub]` messages when SDK functions are called at runtime.

### Build
```sh
make clean && make CC='gcc -m32'
```
The `CC='gcc -m32'` override is required because the `makefile` does not pass `CFLAGS` (which includes `-m32`) to the link step. Without it, linking fails on a 64-bit host with "skipping incompatible" errors for the 32-bit `.so` stubs.

### Run
```sh
export LD_LIBRARY_PATH=/txdevicesdk:/GatewaySDK:$LD_LIBRARY_PATH
cd bin && ./GatewayDemo /dev/ttyACM0
```
The binary requires a serial port path argument. Without a real Zigbee dongle attached, you can test startup with `/dev/null` (will fail at serial port configuration, which is expected).

### Lint
There is no dedicated lint target. The build uses `-Wall` which reports all warnings. Pre-existing warnings include a missing `#include <stdio.h>` in `gw_sdk_process.c` and a signedness mismatch in `utils.c`.

### Tests
There are no automated tests in this repository.

### Hardware limitation
Full end-to-end functionality requires a physical Zigbee USB dongle at `/dev/ttyACM0` and network access to Tencent IoT Cloud. These are not available in the cloud VM environment. The "hello world" for this project is: build successfully + binary starts and handles arguments correctly.
