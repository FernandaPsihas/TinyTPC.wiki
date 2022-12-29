* Make sure your device is ready for Kerberos and sshing
* Get a Kerberos ticket through MIT Kerberos Ticket Manager
* Activate ssh through putty
* In your putty terminal, `ssh <you>@wc.fnal.gov `
* Go to `/work1/dune/users/` and create a directory for yourself
* Type `module load condaforge/py39` to activate python 3.9
* Create a directory to store all the scripts
* Download all the necessary scripts from [github larpix scripts](https://github.com/FernandaPsihas/larpix-v2-testing-scripts) and [geometry](https://github.com/FernandaPsihas/larpix-geometry)
* To create event display: `python ../larpix-v2-testing-scripts/event-display/to_evd_file.py -i <file location/file name> -o <output file name> -g ../larpix-geometry/larpixgeometry/layouts/layout-2.1.0.yaml` 
* **Note: ** In order to create an event display, it is essential to ensure you are in the right directory
* To open event display: python ../larpix-v2-testing-scripts/event-display/quick_display.py -i <file name>