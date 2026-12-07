# RTL, timing and demo

[Back to the project](../README.md)

![System RTL view, extracted from the project presentation](media/system-rtl.png)

| Visual | Original project figure |
| --- | --- |
| Overview | [Signal flow](media/block-diagram.jpg) · [System RTL](media/system-rtl.png) |
| Acquisition | [Serial ADC](media/adc.jpg) · [ADC writer](media/adc-writer.jpg) · [Time scaler](media/time-scaler.jpg) |
| Trigger | [Full capture module](media/trigger-full.jpg) · [Detail 1](media/trigger-1.jpg) · [Detail 2](media/trigger-2.jpg) · [Trigger detector](media/triggerer.jpg) |
| Memory and output | [Single-port RAM](media/single-port-ram.jpg) · [Seven-segment decoder](media/hex-decoder.jpg) · [VGA writer](media/vga-writer.jpg) |
| ModelSim | [VGA writer](media/modelsim-vga.png) · [ADC trace](media/modelsim-trace-upper.png) · [Trigger trace](media/modelsim-trace-lower.png) |
| Code as presented | [ADC](media/code-adc.png) · [ADC writer](media/code-adc-writer.png) · [Time scaler](media/code-time-scaler.png) · [Trigger](media/code-trigger.png) · [VGA writer](media/code-vga.png) |

[Watch the presentation excerpt (MP4)](media/presentation-excerpt.mp4). Three clips from the original screen recording show the trigger/time-scaler code, VGA writer trace and ADC/trigger traces. The excerpt is silent and cropped to the slides; it shows a simulation presentation rather than a physical board demonstration.
