If the C-Code needs to be updated the following steps are needed.

Upload the C files to the PI with following command:

`scp /Users/danielkettnaker/github/ChickenFarm/Code/chickenfarm.c pi@192.168.0.141:/home/pi/chickenfarm/chickenfarm.c`

Kill the actual process. If you don't know the process look for it with the following command.

`ps -e`

now kill the process over his PID number

`sudo kill PID`

now the compilation can be started over the make files

`make`

now the program can be started

`./chickenfarm &`
