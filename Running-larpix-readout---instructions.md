


To monitor what the pacman is doing do: 

```
./pacman_util.py --rx -1
```

it will give you output like this 
```
connect to DATA_SERVER @ tcp://127.0.0.1:5556...
'DATA' | 1604103452 | 1
	'SYNC' | '72' | 0 | 1420130396
message count 1/-1
```

and in another window try running with different config scripts 

```bash
python3 base.py --controller_config tile-id-1-pacman-tile-1-hydra-network.json```

if the pacman is communicating to the tile and getting data packets you will get something like this 

```
'DATA' | 1604103595 | 1
	'DATA' | 2 | 2849566018L | '0x1880f8f7d87fffefL'
```

otherwise check the ribbon cable connection and/or the voltage settings and or the voltage on the tile itself. 

The output from the base.py script will be something like this 
```
tinytpc@mac-133675 larpix-10x10-scripts % python3 base.py --controller_config tile-id-1-pacman-tile-1-hydra-network.json
[START BASE]
loading 2 network...
Tile enabled?  0xff
VDDD:  1800  mV	 IDDD:  -15.0  mA
VDDA:  1800  mV	 IDDA:  45.0  mA
set base configuration: Vref DAC, Vcm DAC, ADC hold delay, MISO differential
enforcing configuration: True
Traceback (most recent call last):
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 340, in <module>
    c = main(**vars(args))
  File "/Users/tinytpc/GitCode/larpix-base/larpix-10x10-scripts/base.py", line 321, in main
    raise RuntimeError(diff,'\nconfig error on chips',list(diff.keys()))
RuntimeError: ({Key('1-1-11'): {82: (185, None), 83: (41, None), 125: (241, None), 129: (15, None)}}, '\nconfig error on chips', [Key('1-1-11')])
```
where the error means that the thing can't configure some of the chips ... TBC
