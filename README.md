# sensor-widget

A small always-on-top Windows widget that shows CPU, GPU and motherboard temperatures and fan
speeds, refreshed every second.

![The widget showing CPU, GPU and motherboard readings](aidlc/spaces/default/intents/261105-hardware-sensor-monitor/construction/build-and-test/widget-final.png)

- A reading turns red when it reaches its limit: 85 °C for the CPU, 90 °C for the GPU and 70 °C for
  the motherboard.
- The CPU and GPU temperatures show `N/A` when their sensor returns nothing.
- It only reads sensors and never changes fan speeds.

## Requirements

- Windows 11
- .NET 10 SDK
- The [PawnIO](https://pawnio.eu/) driver, for CPU and motherboard readings
- Administrator rights, which Windows asks for at launch

## Build and run

```
dotnet build SensorWidget.slnx -c Release
```

Then launch `src\SensorWidget\bin\Release\net10.0-windows\SensorWidget.exe`. `dotnet run` only works
from an administrator terminal.

Drag the widget anywhere to move it, and click ✕ to close it. Failures are logged to
`%LocalAppData%\SensorWidget\errors.log`.

## Tests

```
dotnet test SensorWidget.slnx
```

The tests need no administrator rights, driver or sensor hardware.

## Using it on another PC

Sensors are read through
[LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor), but the
motherboard labels are specific to the PC this was built for: an MSI MAG X570S TOMAHAWK MAX WIFI
with watercooling. On other hardware:

- Motherboard labels may be wrong. They are set in `src/SensorWidget.Core/ReadingBuilder.cs`.
- `Temperature #1`, and motherboard fans reading 0 RPM (other than the CPU fan), are hidden.
- GPU fan speed is never shown.

## About the `aidlc` folder

This was a test project for AI-DLC, an AI-driven development workflow. `aidlc/` holds the
requirements, plans and test records it produced. The workflow tooling itself is not included.

## Licence

[MIT](LICENSE)
