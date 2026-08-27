# SEGGER RTT logging

RTT logging is enabled by default through the CMake option
`ENABLE_RTT_LOG`. It uses J-Link's SWD connection and does not consume a UART
pin. Disable it for a production image with `-DENABLE_RTT_LOG=OFF`.

After flashing and resetting the board, collect RTT channel 0 with:

```powershell
& 'C:\Program Files\SEGGER\JLink_V948\JLinkRTTLogger.exe' `
  -Device STM32WB55CG -If SWD -Speed 4000 -RTTChannel 0 rtt.log
```

The logger writes to `rtt.log` until it is stopped with `Ctrl+C`. It will find
the RTT control block automatically after the CPU1 application starts.
