This is more a logbook than anything so I don't go crazy... better here than locally 


This is what I think the order of the [null,null,etc] lines in the hydra configs mean
[<,/\,>,\/]
Starting from the configs tested with Kevin and under that assumption, here goes some testing... 

tile-id-1-pacman-tile-1-hydra-network.json
```
   ____    ____    ____
  | 11 |  | 41 |  | 71 |
  |____|  |____|  |____|
    \/      \/
   ____    ____    ____
  | 12 |  | 42 |  | 72?|
  |____|  |____|  |____|
     .      \/
   ____    ____    ____
 .| 33 | <| 43 |  | 73?|
  |____|  |____|  |____|
```

```
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 340, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 321, in main
    raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-1-11'): {82: (185, None), 83: (41, None), 125: (241, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-1-11')])
```

network-3x3-tile-short_byhand_v1
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#    \/      \/      \/
#   ____    ____    ____
#  | 12 |  | 22 |  | 32 |
#  |____|  |____|  |____|
#    \/      \/      \/
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```

```
raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-1-12'): {82: (185, None), 83: (41, None), 125: (241, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-1-12')])
```
I suspect this might be attached to trying the other configuration... I will power cycle the tile
Ran power_down and power up but got the same error...

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v1.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1800  mV	 IDDD:  45.0  mA
VDDA:  1800  mV	 IDDA:  0.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 340, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 321, in main
    raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-1-12'): {82: (185, None), 83: (41, None), 125: (241, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-1-12')])
```

network-3x3-tile-short_byhand_v2
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#            \/      \/
#   ____    ____    ____
#  | 12 |  | 22 |  | 32 |
#  |____|  |____|  |____|
#    /\      \/      \/
#   ____    ____    ____
#  | 13 | <| 23 |  | 33 |
#  |____|  |____|  |____|
#
```
Running this one the error is weird and different...

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v2.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1800  mV	 IDDD:  45.0  mA
VDDA:  1804  mV	 IDDA:  5.0  mA
Traceback (most recent call last):
  File "/usr/local/lib/python3.10/site-packages/larpix/controller.py", line 186, in _get_chip
    return self.chips[key]
KeyError: Key('1-2-12')

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 340, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 274, in main
    c.init_network(io_group, io_channel, modify_mosi=False)
  File "/usr/local/lib/python3.10/site-packages/larpix/controller.py", line 777, in init_network
    self.init_network(io_group, io_channel, chip_id=chip_id, modify_mosi=modify_mosi, differential=differential)
  File "/usr/local/lib/python3.10/site-packages/larpix/controller.py", line 813, in init_network
    chip = self[chip_key]
  File "/usr/local/lib/python3.10/site-packages/larpix/controller.py", line 181, in __getitem__
    return self._get_chip(key)
  File "/usr/local/lib/python3.10/site-packages/larpix/controller.py", line 191, in _get_chip
    raise ValueError('Could not find chip using key <{}> '.format(key))
ValueError: Could not find chip using key <1-2-12>
```

network-3x3-tile-short_byhand_v3 (v2 but correct syntax on chain 2)
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#            \/      \/
#   ____    ____    ____
#  | 12 |  | 22 |  | 32 |
#  |____|  |____|  |____|
#    /\      \/      \/
#   ____    ____    ____
#  | 13 | <| 23 |  | 33 |
#  |____|  |____|  |____|
#
```

ok this error looks more sensible

```
r_config controller/network-3x3-tile-short_byhand_v3.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1800  mV	 IDDD:  35.0  mA
VDDA:  1800  mV	 IDDA:  0.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 340, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 321, in main
    raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-2-12'): {82: (185, None), 83: (41, None), 125: (244, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-2-12')])
```
 going back to basics:

network-3x3-tile-short
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#     x      x       x
#   ____    ____    ____
#  | 12 |  | 22 |  | 32 |
#  |____|  |____|  |____|
#
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```

 ok so that works

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  45.0  mA
VDDA:  1800  mV	 IDDA:  5.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
```

network-3x3-tile-short_byhand_v4
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#    \/      \/      \/
#   ____    ____    ____
#  | 12 |  | 22 |  | 32 |
#  |____|  |____|  |____|
#     x       x       x
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```

*womp womp*

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v4.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  40.0  mA
VDDA:  1804  mV	 IDDA:  10.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 340, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 321, in main
    raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-1-12'): {82: (185, None), 83: (41, None), 125: (241, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-1-12')])
```
network-3x3-tile-short_byhand_v5
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#    \/      \/      x
#   ____    ____    ____
#  | 12 |  | 22 |  | 32 |
#  |____|  |____|  |____|
#     x       x
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```

nope

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v5.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  40.0  mA
VDDA:  1804  mV	 IDDA:  5.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 340, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 321, in main
    raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-1-12'): {82: (185, None), 83: (41, None), 125: (241, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-1-12')])
```
#this makes no sense, though... because tile-id-1-pacman-tile-1-hydra-network.json (see L5 here) came from the script so that path should in principle work... confused...

network-3x3-tile-short_byhand_v6
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#    \/       x      x
#   ____    ____    ____
#  | 12 |  | 22 |  | 32 |
#  |____|  |____|  |____|
#     x
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```
everything is terrible...

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v6.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  50.0  mA
VDDA:  1804  mV	 IDDA:  0.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 340, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 321, in main
    raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-1-12'): {82: (185, None), 83: (41, None), 125: (241, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-1-12')])
tinytpc@mac-133675 larpix-10x10-scripts %
```
network-3x3-tile-short_byhand_v7
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#     x      \/      x
#   ____    ____    ____
#  | 12 |  | 22 |  | 32 |
#  |____|  |____|  |____|
#             x
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```

ok one more chip woot

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v7.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  45.0  mA
VDDA:  1800  mV	 IDDA:  10.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
```
network-3x3-tile-short_byhand_v8
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#     x      \/      \/
#   ____    ____    ____
#  | 12 |  | 22 |  | 32 |
#  |____|  |____|  |____|
#             x       x
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```

pppppppppfffff
```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v8.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1800  mV	 IDDD:  60.0  mA
VDDA:  1804  mV	 IDDA:  0.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 340, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 321, in main
    raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-3-32'): {82: (185, None), 83: (41, None), 125: (241, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-3-32')])
```
network-3x3-tile-short_byhand_v9
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#     x      \/      x
#   ____    ____    ____
#  | 12 | <| 22 |  | 32 |  I THINK!
#  |____|  |____|  |____|
#
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```

#alright this works :)
```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v9.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  50.0  mA
VDDA:  1804  mV	 IDDA:  10.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
```

network-3x3-tile-short_byhand_v10
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#     x      \/      x
#   ____    ____    ____
#  | 12 | <| 22 |  | 32 |  I THINK!
#  |____|  |____|  |____|
#    \/
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```
...too ambitious
```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v10.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1800  mV	 IDDD:  55.0  mA
VDDA:  1796  mV	 IDDA:  5.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 340, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 321, in main
    raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-2-13'): {82: (185, None), 83: (41, None), 125: (241, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-2-13')])
```

network-3x3-tile-short_byhand_v11
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#     x      \/      x
#   ____    ____    ____
#  | 12 |  | 22 |  | 32 |
#  |____|  |____|  |____|
#     x      \/
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```
:)
```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v11.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1800  mV	 IDDD:  45.0  mA
VDDA:  1804  mV	 IDDA:  5.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
```
network-3x3-tile-short_byhand_v12
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#     x      \/      x
#   ____    ____    ____
#  | 12 |  | 22 |> | 32 |
#  |____|  |____|  |____|
#     x      x
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```

:)
```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v12.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1800  mV	 IDDD:  45.0  mA
VDDA:  1804  mV	 IDDA:  0.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
```
network-3x3-tile-short_byhand_v13
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#     x      \/      x
#   ____    ____    ____
#  | 12 |  | 22 |> | 32 |
#  |____|  |____|  |____|
#     x      x       \/
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```
 nope
```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v13.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1800  mV	 IDDD:  50.0  mA
VDDA:  1800  mV	 IDDA:  5.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 340, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 321, in main
    raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-2-33'): {82: (185, None), 83: (41, None), 125: (241, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-2-33')])
```

network-3x3-tile-short_byhand_v14
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#     x      \/      x
#   ____    ____    ____
#  | 12 | <| 22 |> | 32 |
#  |____|  |____|  |____|
#     x      x       x
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v14.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  45.0  mA
VDDA:  1804  mV	 IDDA:  5.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
```
network-3x3-tile-short_byhand_v15
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#     x      \/      x
#   ____    ____    ____
#  | 12 | <| 22 |> | 32 |
#  |____|  |____|  |____|
#     x      \/       x
#   ____    ____    ____
#  | 13 |  | 23 |  | 33 |
#  |____|  |____|  |____|
#
```

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v15.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  55.0  mA
VDDA:  1804  mV	 IDDA:  0.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
```
network-3x3-tile-short_byhand_v16
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#     x      \/      x
#   ____    ____    ____
#  | 12 | <| 22 |> | 32 |
#  |____|  |____|  |____|
#     x      \/       x
#   ____    ____    ____
#  | 13 | <| 23 |  | 33 |
#  |____|  |____|  |____|
#
```
**Ha!**
```
 tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v16.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  45.0  mA
VDDA:  1804  mV	 IDDA:  -5.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
```
network-3x3-tile-short_byhand_v17
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#     x      \/      x
#   ____    ____    ____
#  | 12 | <| 22 |> | 32 |
#  |____|  |____|  |____|
#     x      \/       x
#   ____    ____    ____
#  | 13 |  | 23 |> | 33 |
#  |____|  |____|  |____|
#
```
### happy dance
```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v17.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1800  mV	 IDDD:  55.0  mA
VDDA:  1800  mV	 IDDA:  -5.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
```
network-3x3-tile-short_byhand_v18
```
#   ____    ____    ____
#  | 11 |  | 21 |  | 31 |
#  |____|  |____|  |____|
#     x      \/      x
#   ____    ____    ____
#  | 12 | <| 22 |> | 32 |
#  |____|  |____|  |____|
#     x      \/       x
#   ____    ____    ____
#  | 13 | <| 23 |> | 33 |
#  |____|  |____|  |____|
#
```
cross all the fingers say a prayer...

WOOO HOOO
```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v18.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1800  mV	 IDDD:  45.0  mA
VDDA:  1804  mV	 IDDA:  0.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
```
## Try to run w/successful config


oh my oh my ... ok I can try to power cycle it and see it I can reproduce it.... no I think I want to test taking pedestal data first since I supposedly have everyone working

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 pedestal_qc.py --controller_config controller/network-3x3-tile-short_byhand_v18.json
No disabled list applied. Using the default bad channels list.
initial disabled list:  {'All': [6, 7, 8, 9, 22, 23, 24, 25, 38, 39, 40, 54, 55, 56, 57]}
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  50.0  mA
VDDA:  1804  mV	 IDDA:  10.0  mA
logger enabled
filename: tile-id-tile-pedestal_2023_01_25_17_00_01_CST-default-disabled-channels.h5
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
setting triggers and resets configuration
writing triggers and resets configuration
enforcing correct configuration...
setting channel, trigger masks and CSAs
writing channel, trigger masks and CSAs configuration
enforcing correct configuration...
Wait 3 seconds for cooling the ASICs...
START PEDESTAL RUN
packets read 349222
END PEDESTAL RUN
1-1-11    0.0 	 disabled
1-1-11    1.0 	 disabled
1-1-11    2.0 	 disabled
1-1-11    3.0 	 disabled
1-1-11    4.0 	 disabled
1-1-11    5.0 	 disabled
1-1-11    10.0 	 disabled
1-1-11    11.0 	 disabled
1-1-11    12.0 	 disabled
1-1-11    13.0 	 disabled
1-1-11    16.0 	 disabled
1-1-11    49.0 	 disabled
1-1-11    60.0 	 disabled
1-1-11    61.0 	 disabled
1-1-11    62.0 	 disabled
1-1-11    63.0 	 disabled
1-2-12    14.0 	 disabled
1-2-12    41.0 	 disabled
1-2-12    42.0 	 disabled
1-2-12    43.0 	 disabled
1-2-12    44.0 	 disabled
1-2-12    45.0 	 disabled
1-2-12    46.0 	 disabled
1-2-12    47.0 	 disabled
1-2-12    49.0 	 disabled
1-2-12    50.0 	 disabled
1-2-12    62.0 	 disabled
1-2-14    42.0 	 disabled
1-2-21    0.0 	 disabled
1-2-21    1.0 	 disabled
1-2-21    2.0 	 disabled
1-2-21    3.0 	 disabled
1-2-21    4.0 	 disabled
1-2-21    5.0 	 disabled
1-2-21    10.0 	 disabled
1-2-21    11.0 	 disabled
1-2-21    14.0 	 disabled
1-2-21    18.0 	 disabled
1-2-21    26.0 	 disabled
1-2-21    30.0 	 disabled
1-2-21    34.0 	 disabled
1-2-21    42.0 	 disabled
1-2-21    44.0 	 disabled
1-2-21    45.0 	 disabled
1-2-21    46.0 	 disabled
1-2-21    47.0 	 disabled
1-2-21    48.0 	 disabled
1-2-21    49.0 	 disabled
1-2-21    50.0 	 disabled
1-2-21    52.0 	 disabled
1-2-21    58.0 	 disabled
1-2-21    59.0 	 disabled
1-2-21    60.0 	 disabled
1-2-21    61.0 	 disabled
1-2-21    62.0 	 disabled
1-2-21    63.0 	 disabled
1-2-22    2.0 	 disabled
1-2-22    10.0 	 disabled
1-2-22    14.0 	 disabled
1-2-22    18.0 	 disabled
1-2-22    26.0 	 disabled
1-2-22    30.0 	 disabled
1-2-22    34.0 	 disabled
1-2-22    42.0 	 disabled
1-2-22    46.0 	 disabled
1-2-22    50.0 	 disabled
1-2-22    58.0 	 disabled
1-2-22    62.0 	 disabled
1-2-32    52.0 	 disabled
1-2-33    14.0 	 disabled
1-2-33    15.0 	 disabled
1-2-33    18.0 	 disabled
1-2-33    27.0 	 disabled
1-2-33    28.0 	 disabled
1-2-33    29.0 	 disabled
1-2-33    30.0 	 disabled
1-2-33    31.0 	 disabled
1-2-33    32.0 	 disabled
1-2-33    33.0 	 disabled
1-2-33    34.0 	 disabled
1-2-33    35.0 	 disabled
1-2-33    36.0 	 disabled
1-2-33    37.0 	 disabled
1-2-33    41.0 	 disabled
1-2-33    42.0 	 disabled
1-2-33    43.0 	 disabled
1-2-33    44.0 	 disabled
1-2-33    45.0 	 disabled
1-2-33    46.0 	 disabled
1-2-33    47.0 	 disabled
1-2-33    48.0 	 disabled
1-2-33    49.0 	 disabled
1-2-33    53.0 	 disabled
1-3-31    35.0 	 disabled
1-3-31    36.0 	 disabled
1-3-31    37.0 	 disabled



===========	 96  bad channels	 ===========



[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1800  mV	 IDDD:  50.0  mA
VDDA:  1800  mV	 IDDA:  10.0  mA
logger enabled
filename: tile-id-tile-recursive-pedestal_2023_01_25_17_01_11_CST
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/pedestal_qc.py", line 253, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/pedestal_qc.py", line 218, in main
    c = base.main(controller_config=controller_config, logger=True, filename=ped_fname, vdda=0)
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 321, in main
    raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-2-32'): {82: (185, None), 83: (41, None), 125: (248, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-2-32')])
```

I'm not sure if that is expected... I'm gonna try starting a run even if it is crap just to see if the config loads etc.

alright not sure if this is anything but we shall see... 

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 start_run_log_raw.py --controller_config controller/network-3x3-tile-short_byhand_v18.json --runtime 60
START RUN
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  50.0  mA
VDDA:  1800  mV	 IDDA:  10.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
1.7489359378814697  seconds to load & enforce configuration
Wait 3 seconds for cooling the ASICs...
new run file at  tile-id-tile-raw_2023_01_25_17_09_05_CST.h5
END RUNe message rate [delta_t = 5.00 s]: 0.00 (0.00Hz)
```
running pedestal and run again but with box close >_<

**disaster...**

```
python3 pedestal_qc.py --controller_config controller/network-3x3-tile-short_byhand_v18.json
No disabled list applied. Using the default bad channels list.
initial disabled list:  {'All': [6, 7, 8, 9, 22, 23, 24, 25, 38, 39, 40, 54, 55, 56, 57]}
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1800  mV	 IDDD:  60.0  mA
VDDA:  1804  mV	 IDDA:  5.0  mA
logger enabled
filename: tile-id-tile-pedestal_2023_01_25_17_27_51_CST-default-disabled-channels.h5
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/pedestal_qc.py", line 253, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/pedestal_qc.py", line 200, in main
    c = base.main(controller_config=controller_config, logger=True, filename=ped_fname, vdda=0)
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 321, in main
    raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-2-12'): {82: (185, None), 83: (41, None), 125: (242, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-2-12')])
tinytpc@mac-133675 larpix-10x10-scripts %
```
I guess I'll try to run the base.py again see if the config fails there also? 

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config controller/network-3x3-tile-short_byhand_v18.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  50.0  mA
VDDA:  1804  mV	 IDDA:  5.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
```
alright try run pedestal 

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 pedestal_qc.py --controller_config controller/network-3x3-tile-short_byhand_v18.json
No disabled list applied. Using the default bad channels list.
initial disabled list:  {'All': [6, 7, 8, 9, 22, 23, 24, 25, 38, 39, 40, 54, 55, 56, 57]}
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  50.0  mA
VDDA:  1804  mV	 IDDA:  0.0  mA
logger enabled
filename: tile-id-tile-pedestal_2023_01_25_17_29_43_CST-default-disabled-channels.h5
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/pedestal_qc.py", line 253, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/pedestal_qc.py", line 200, in main
    c = base.main(controller_config=controller_config, logger=True, filename=ped_fname, vdda=0)
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 321, in main
    raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-2-12'): {82: (185, None), 83: (41, None), 125: (242, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-2-12')])
```

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 pedestal_qc.py --controller_config controller/network-3x3-tile-short_byhand_v18.json
No disabled list applied. Using the default bad channels list.
initial disabled list:  {'All': [6, 7, 8, 9, 22, 23, 24, 25, 38, 39, 40, 54, 55, 56, 57]}
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  50.0  mA
VDDA:  1800  mV	 IDDA:  0.0  mA
logger enabled
filename: tile-id-tile-pedestal_2023_01_25_17_31_34_CST-default-disabled-channels.h5
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
setting triggers and resets configuration
writing triggers and resets configuration
enforcing correct configuration...
setting channel, trigger masks and CSAs
writing channel, trigger masks and CSAs configuration
enforcing correct configuration...
Wait 3 seconds for cooling the ASICs...
START PEDESTAL RUN
packets read 304060
END PEDESTAL RUN
1-1-11    0.0 	 disabled
1-1-11    1.0 	 disabled
1-1-11    2.0 	 disabled
1-1-11    3.0 	 disabled
1-1-11    4.0 	 disabled
1-1-11    5.0 	 disabled
1-1-11    10.0 	 disabled
1-1-11    11.0 	 disabled
1-1-11    12.0 	 disabled
1-1-11    13.0 	 disabled
1-1-11    16.0 	 disabled
1-1-11    49.0 	 disabled
1-1-11    60.0 	 disabled
1-1-11    61.0 	 disabled
1-1-11    62.0 	 disabled
1-1-11    63.0 	 disabled
1-2-5    42.0 	 disabled
1-2-12    2.0 	 disabled
1-2-12    10.0 	 disabled
1-2-12    14.0 	 disabled
1-2-12    18.0 	 disabled
1-2-12    26.0 	 disabled
1-2-12    30.0 	 disabled
1-2-12    31.0 	 disabled
1-2-12    34.0 	 disabled
1-2-12    41.0 	 disabled
1-2-12    42.0 	 disabled
1-2-12    43.0 	 disabled
1-2-12    44.0 	 disabled
1-2-12    45.0 	 disabled
1-2-12    46.0 	 disabled
1-2-12    47.0 	 disabled
1-2-12    49.0 	 disabled
1-2-12    50.0 	 disabled
1-2-12    58.0 	 disabled
1-2-12    62.0 	 disabled
1-2-14    42.0 	 disabled
1-2-21    0.0 	 disabled
1-2-21    1.0 	 disabled
1-2-21    2.0 	 disabled
1-2-21    3.0 	 disabled
1-2-21    4.0 	 disabled
1-2-21    5.0 	 disabled
1-2-21    10.0 	 disabled
1-2-21    11.0 	 disabled
1-2-21    14.0 	 disabled
1-2-21    18.0 	 disabled
1-2-21    30.0 	 disabled
1-2-21    34.0 	 disabled
1-2-21    42.0 	 disabled
1-2-21    44.0 	 disabled
1-2-21    45.0 	 disabled
1-2-21    46.0 	 disabled
1-2-21    47.0 	 disabled
1-2-21    48.0 	 disabled
1-2-21    49.0 	 disabled
1-2-21    50.0 	 disabled
1-2-21    52.0 	 disabled
1-2-21    58.0 	 disabled
1-2-21    59.0 	 disabled
1-2-21    60.0 	 disabled
1-2-21    61.0 	 disabled
1-2-21    62.0 	 disabled
1-2-21    63.0 	 disabled
1-2-22    2.0 	 disabled
1-2-22    10.0 	 disabled
1-2-22    14.0 	 disabled
1-2-22    18.0 	 disabled
1-2-22    26.0 	 disabled
1-2-22    30.0 	 disabled
1-2-22    34.0 	 disabled
1-2-22    42.0 	 disabled
1-2-22    46.0 	 disabled
1-2-22    50.0 	 disabled
1-2-22    58.0 	 disabled
1-2-22    62.0 	 disabled
1-2-32    52.0 	 disabled
1-2-33    14.0 	 disabled
1-2-33    15.0 	 disabled
1-2-33    18.0 	 disabled
1-2-33    27.0 	 disabled
1-2-33    28.0 	 disabled
1-2-33    29.0 	 disabled
1-2-33    30.0 	 disabled
1-2-33    31.0 	 disabled
1-2-33    32.0 	 disabled
1-2-33    33.0 	 disabled
1-2-33    34.0 	 disabled
1-2-33    35.0 	 disabled
1-2-33    36.0 	 disabled
1-2-33    37.0 	 disabled
1-2-33    41.0 	 disabled
1-2-33    42.0 	 disabled
1-2-33    43.0 	 disabled
1-2-33    44.0 	 disabled
1-2-33    45.0 	 disabled
1-2-33    46.0 	 disabled
1-2-33    47.0 	 disabled
1-2-33    48.0 	 disabled
1-2-33    49.0 	 disabled
1-2-33    53.0 	 disabled
1-3-31    35.0 	 disabled
1-3-31    36.0 	 disabled
1-3-31    37.0 	 disabled



===========	 104  bad channels	 ===========



[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  50.0  mA
VDDA:  1800  mV	 IDDA:  10.0  mA
logger enabled
filename: tile-id-tile-recursive-pedestal_2023_01_25_17_32_43_CST
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
setting triggers and resets configuration
writing triggers and resets configuration
enforcing correct configuration...
setting channel, trigger masks and CSAs
writing channel, trigger masks and CSAs configuration
enforcing correct configuration...
Wait 3 seconds for cooling the ASICs...
START PEDESTAL RUN
packets read 312110
END PEDESTAL RUN
1-1-11    0.0 	 disabled
1-1-11    1.0 	 disabled
1-1-11    2.0 	 disabled
1-1-11    3.0 	 disabled
1-1-11    4.0 	 disabled
1-1-11    5.0 	 disabled
1-1-11    10.0 	 disabled
1-1-11    11.0 	 disabled
1-1-11    12.0 	 disabled
1-1-11    13.0 	 disabled
1-1-11    16.0 	 disabled
1-1-11    49.0 	 disabled
1-1-11    60.0 	 disabled
1-1-11    61.0 	 disabled
1-1-11    62.0 	 disabled
1-2-5    42.0 	 disabled
1-2-6    42.0 	 disabled
1-2-12    2.0 	 disabled
1-2-12    10.0 	 disabled
1-2-12    14.0 	 disabled
1-2-12    18.0 	 disabled
1-2-12    26.0 	 disabled
1-2-12    34.0 	 disabled
1-2-12    41.0 	 disabled
1-2-12    42.0 	 disabled
1-2-12    43.0 	 disabled
1-2-12    44.0 	 disabled
1-2-12    45.0 	 disabled
1-2-12    46.0 	 disabled
1-2-12    47.0 	 disabled
1-2-12    49.0 	 disabled
1-2-12    50.0 	 disabled
1-2-12    58.0 	 disabled
1-2-21    0.0 	 disabled
1-2-21    1.0 	 disabled
1-2-21    2.0 	 disabled
1-2-21    3.0 	 disabled
1-2-21    4.0 	 disabled
1-2-21    5.0 	 disabled
1-2-21    10.0 	 disabled
1-2-21    11.0 	 disabled
1-2-21    18.0 	 disabled
1-2-21    26.0 	 disabled
1-2-21    30.0 	 disabled
1-2-21    34.0 	 disabled
1-2-21    42.0 	 disabled
1-2-21    44.0 	 disabled
1-2-21    45.0 	 disabled
1-2-21    46.0 	 disabled
1-2-21    47.0 	 disabled
1-2-21    48.0 	 disabled
1-2-21    49.0 	 disabled
1-2-21    50.0 	 disabled
1-2-21    52.0 	 disabled
1-2-21    58.0 	 disabled
1-2-21    59.0 	 disabled
1-2-21    60.0 	 disabled
1-2-21    61.0 	 disabled
1-2-21    62.0 	 disabled
1-2-22    2.0 	 disabled
1-2-22    10.0 	 disabled
1-2-22    14.0 	 disabled
1-2-22    18.0 	 disabled
1-2-22    26.0 	 disabled
1-2-22    30.0 	 disabled
1-2-22    34.0 	 disabled
1-2-22    42.0 	 disabled
1-2-22    46.0 	 disabled
1-2-22    50.0 	 disabled
1-2-22    58.0 	 disabled
1-2-33    14.0 	 disabled
1-2-33    15.0 	 disabled
1-2-33    18.0 	 disabled
1-2-33    27.0 	 disabled
1-2-33    28.0 	 disabled
1-2-33    29.0 	 disabled
1-2-33    30.0 	 disabled
1-2-33    31.0 	 disabled
1-2-33    32.0 	 disabled
1-2-33    33.0 	 disabled
1-2-33    34.0 	 disabled
1-2-33    35.0 	 disabled
1-2-33    36.0 	 disabled
1-2-33    37.0 	 disabled
1-2-33    41.0 	 disabled
1-2-33    42.0 	 disabled
1-2-33    43.0 	 disabled
1-2-33    44.0 	 disabled
1-2-33    45.0 	 disabled
1-2-33    46.0 	 disabled
1-2-33    47.0 	 disabled
1-2-33    48.0 	 disabled
1-2-33    49.0 	 disabled



===========	 93  bad channels	 ===========



Soft reset issued
tinytpc@mac-133675 larpix-10x10-scripts %
```
### shrug time 
I literally tried the exact same script twice in a row with different results .... I guess I'll take a run? I know everything prob looks noisy but just want to see if it fails or what 

```
tinytpc@mac-133675 larpix-10x10-scripts % python3 start_run_log_raw.py --controller_config controller/network-3x3-tile-short_byhand_v18.json --runtime 60
START RUN
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1804  mV	 IDDD:  50.0  mA
VDDA:  1804  mV	 IDDA:  5.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
base configuration successfully enforced
[FINISH BASE]
1.7984271049499512  seconds to load & enforce configuration
Wait 3 seconds for cooling the ASICs...
new run file at  tile-id-tile-raw_2023_01_25_17_39_05_CST.h5
END RUNe message rate [delta_t = 5.00 s]: 1.00 (0.20Hz)
```
so much shrug lol 
moving data files to `/dune/data/users/psihas/TinyTPC` good evening, world... the mystery continues... 

### conclusions so far.. 
* v18 of the config seems to work most of the time and enables all chips 
* pedestal script works inconsistently so far 
* still need to look at these 2 mini runs to determine if any channels are enabled, learn how to change the thresholds for the pedestal run, edit the disabled channels list, and figure out why the hydra config only works sometimes hehe 


