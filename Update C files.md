If the C-Code needs to be updated the following steps are needed.

Upload the C files to the PI with following command:

`scp /Users/danielkettnaker/Projekte/ChickenFarm/test.c pi@192.168.0.119:/home/pi/chickenfarm`

Kill the actual process. If you don't know the process look for it with the following command.

`ps -e`

now kill the process over his PID number

`kill PID`

now the compilation can be started over the make files

`make`

now the program can be restarted

`./home/pi/chickenfarm/chickenfarm #Start Chickenfarm`

`exit 0`
