# Inside the capture pipeline

[Back to the project](../README.md)

## Acquisition and configuration

The top-level [board integration](../quartus/DE1_SoC_Computer.v) wires the active signal path as `adc → time_scaler → trigger → vga_writer`. The older Avalon [ADC writer](../quartus/adc_writer.v) and [valid/ready adapter](../quartus/adc_valrdy.v) are also supplied, but the top level shown uses the serial [ADC module](../quartus/adc.v). The FPGA control register bus uses the high byte of a 32-bit word to address a register and the low bits as its payload.

Packing the acquired data in [adc.v](../quartus/adc.v):

```verilog
assign miso_data_next = (state == S_SCK_L) ? {miso_data[10:0],miso} : miso_data;
assign data_out_next = (state == S_WRITE) ? {data_buf[3],data_buf[2],data_buf[1],data_buf[0]} : data_out;
```

## Time base and trigger

The [time scaler](../quartus/time_scaler.v) forwards an accepted sample at count zero. Other accepted input samples advance the count without occupying the output; it wraps at the configured maximum.

```verilog
assign out_msg = in_msg;
assign out_val = in_val & ~drop;
assign in_rdy  = drop | out_rdy;
```

The [trigger detector](../quartus/triggerer.v) chooses one of four 12-bit channels. IDs 5 through 9 specify mode, enable, threshold, pulse width and source channel. When triggering is disabled, the detector allows a free-running capture. The [capture controller](../quartus/trigger.v) maintains a rolling pre-trigger RAM and fills a second RAM after the event. Once both halves are available it writes 640 entries and asks the display to refresh.

The optional math channel is calculated from two configured inputs, each shifted down one bit; subtraction is centered at midscale.

```verilog
assign math_in0_data = {1'b0, channel_data[math_in0][11:1]};
assign math_in1_data = {1'b0, channel_data[math_in1][11:1]};

assign math_data = math_mode ? (12'h800 + math_in0_data - math_in1_data) : math_in0_data + math_in1_data;
```

## Drawing a column

The [VGA writer](../quartus/vga_writer.v) fetches a 64-bit entry, applies channel scale and offset settings, then steps through vertical positions and writes grid or trace colours. Four channels can represent analog inputs. The additional trace uses the calculated value above; it is not a fifth physical ADC input.

## Simulation material

The three historical ModelSim benches live next to the HDL: [serial ADC](../quartus/adc_testbench.v), [capture trigger](../quartus/trigger_testbench.v), and [legacy ADC writer](../quartus/testbench.v). Their purpose was waveform inspection. The ADC bench leaves the configuration port open; the trigger bench supplies a 12-bit ramp to a 48-bit port and leaves configuration and inhibit unconnected. Treat the archived screenshots as historical observations, not automated regression passes.

For the public copy, ten Verilog files, including the top level and main capture/display modules, were parsed with Pyverilog 1.3.0. Its parser did not accept the archived benches or the optional-colon default branch in the seven-segment decoder. No fresh ModelSim simulation or full Quartus build is claimed. The checked-in QSF, SDC, five Qsys files and fourteen Verilog files come from the same later tree. Generated IP, caches, backups and the older failed duplicate are excluded.

## Credits and source notes

Course project: Muhammad Umer Haroon and Muhammad Khizer Sheraz, NUST. The team report cites [SillyScope, Cornell ECE 5760](https://people.ece.cornell.edu/land/courses/ece5760/FinalProjects/s2017/ijt5_jgf82_jls633/ijt5_jgf82_jls633/sillyscope/index.html), by Ian Thompson, Joseph Featherston and Judy Stephen. The module layout, addressing scheme and scope architecture in this archive follow that reference. This repository presents the NUST course work and its simulation evidence; it does not assert that the baseline RTL was originally designed by the NUST team. The [upstream repository](https://github.com/judyls/sillyscope) documents the MIT notice for its code; [upstream notice](../THIRD_PARTY_NOTICES.md). The Quartus single-port memory template and vendor IP retain their own notices.
