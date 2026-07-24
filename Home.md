> [!caution]
> - Flywheel is experimental software.
> - Use it at your own risk.
> - I am not responsible for bricked headunits.

## About Flywheel

Flywheel is a free and open source alternative to Android Auto, primarily intended for de-Googled phones. It aims to be compatible with existing Android Auto compatible headunits.

## Getting started

Check out the [setup guide](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Setup-Guide) to get started using Flywheel.

## Features

### Connection

| connection method      | status       |
|------------------------|--------------|
| USB Accessory          | working      |
| TCP development server | working      |
| Wireless               | experimental |

### Video

| format                | status  |
|-----------------------|---------|
| H.264                 | working |
| H.265                 | TODO    |

| resolution | status  |
|------------|---------|
| 480p       | working |
| 720p       | working |
| 1080p      | working |
| 1440p      | partial |
| 2160p      | partial |

note: 1440p and 2160p may require H.265, which is not implemented yet.

| refresh rate | status  |
|--------------|---------|
| 30           | working |
| 60           | working |

### Audio

| format                | status  |
|-----------------------|---------|
| PCM                   | working |
| AAC                   | TODO    |

| channel setup         | status  |
|-----------------------|---------|
| mono                  | working |
| stereo                | working |

### Input

| input        | status  |
|--------------|---------|
| touch screen | working |
| buttons      | working |
| rotary       | partial |
| touchpad     | TODO    |

### Other

- Open and project nearly any app installed on your phone
- Split-screen multiple apps
- Workspace-like app switching through dock items
- Time, battery, and network indicators
- Pop-up notification showing first line of text
- Tap notifications to read aloud
- Phone keyboard input (somewhat)
- Minimal package size (<10 MB)
