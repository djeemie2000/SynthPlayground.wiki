## Alsa_in

alsa_in connect (alsa) hw inputs to jack

http://manpages.ubuntu.com/manpages/natty/man1/alsa_in.1.html 

    alsa_in -d hw:2,0 -p 2048 -n 3

* -d device hw:x,y x is device number (1, 2, ...), y is channel number (1, 2, ...)
 *  use aplay -l for a list of devices
* -p buffer period (number of samples?) , increase if glitches in audio / delay messages are printed to command line
* -n number of buffers, ususally 3 or above are needed
* -r sample rate , e.g. 44100 of 48000. adjust this if audio sound too low or high



