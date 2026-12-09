# gdl39-breakout
Breakout PCB for the GDL-39 connector


## Connector
The drawing shows the complete recommended PCB pattern for the connector.


* 18 signal pads
* Pitch = 0.50 mm
* Pad width = 0.30 mm
* Pad length = 1.60 mm
* Total contact span = 8.5 mm
* Two NPTH locating holes:
** Slot width = 0.6 mm
** End radius = R0.85 (implies ~1.7 mm overall slot length)
** Center-to-center spacing = 6.6 mm
** Overall connector feature span = 14.1 mm
** Two hold-down SMT pads in the center
** Hold-down pad spacing = 1.0 mm between inner edges


## Breakout board
For a breakout board, my recommendation would be PCB dimensions approximately:
35 mm × 50 mm

### Connector placement
```
Board Edge
──────────────────────────

ST60-18P
[==================]
```

with the connector flush to the board edge exactly as shown in the Hirose drawing.

### Breakout strategy

Instead of routing directly to 0.1" headers from the 0.5 mm pads:

```
ST60 Connector
      ↓
18 large test pads
      ↓
2 × 10 0.1" header
```

This makes probing much easier while figuring out the GDL-39 wiring.

### Suggested pin breakout

* 1  +Power
* 2  +Power
* 6  Ground
* 8  Ground
* 9  Ground
* 10 RxA
* 11 TxA
* 12 Remote On/Off
* 13 RxB
* 14 TxB
* 18 Ground


### Silkscreen
I'd place dedicated silkscreen labels:

* PWR
* GND
* RXA
* TXA
* RXB
* TXB
* REMOTE


plus all pin numbers.

### Direct bridge jumpers

I'd include three solder jumper pairs:

* JP1  TXA → TXB
* JP2  TXA → RXB
* JP3  RXA → TXB


