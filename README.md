# 1×3 Packet Router (Verilog)

Routes byte-wide packets from one input port to one of three output ports based on the 2-bit address in the header, with per-port FIFOs, parity checking and soft reset on timeout.

## Features
- 8-state controller FSM: DECODE_ADDRESS, WAIT_TILL_EMPTY, LOAD_FIRST_DATA, LOAD_DATA, LOAD_PARITY, CHECK_PARITY_ERROR, FIFO_FULL_STATE, LOAD_AFTER_FULL
- Three 16×9 FIFOs (data + header flag)
- Synchronizer: address decode, write enables, `vld_out_x`, 30-cycle soft-reset timeout
- Register block: header/parity latching and parity error detection

## Interface
| Signal | Dir | Width | Description |
|---|---|---|---|
| `clock` | in | 1 | Clock |
| `resetn` | in | 1 | Active-low reset |
| `data_in` | in | 8 | Packet byte (header: `[1:0]` = destination) |
| `pkt_valid` | in | 1 | Packet valid |
| `read_enb_0..2` | in | 1 | Read enable per output |
| `data_out_0..2` | out | 8 | Output data |
| `vld_out_0..2` | out | 1 | Output FIFO not empty |
| `busy` | out | 1 | Router busy |
| `error` | out | 1 | Parity error |

## Verification
Simulation and synthesis screenshots are included in the repo.

**Packet format:** header (`[7:2]` length, `[1:0]` address) → payload bytes → parity byte.

## How to run
```bash
iverilog -o router router_fifo.v router_fsm.v router_reg.v router_sync.v router_top.v
```

## Files
```
router_fifo.v
router_fsm.v
router_reg.v
router_sync.v
router_top.v
```

## Tools
Verilog / SystemVerilog · Verilator · Icarus Verilog · Yosys · GTKWave

---
Author: **Varun Prasad S** · [GitHub](https://github.com/VarunPrasad07) · [LinkedIn](https://www.linkedin.com/in/varunprasad07/)
