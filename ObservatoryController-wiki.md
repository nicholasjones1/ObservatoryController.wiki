Welcome to the ObservatoryController wiki!

# High level goals


# Scope and Requirements
* Will run on the imaging computer. (_the Mini PC, right?_)
* Will manage the observatory to ensure the equipment is safe.
* Will manage the power to the equipment to ensure availability when it is
* safe to image, but powered off during the day.
* Shall implement a control strategy that is friendly toward SGP, but covers
* holes in SGP's logic relating to equipment safety.
* Only 1 instance of the state machine can be running.
* Will be run at startup of imaging computer.
* Imaging computer may be automatically re-started daily.

## Logging
* Shall create a new log file when started.
* Shall create a new debug log when started.
* Shall log each State entered to the log file. [YYYY-MM-DD HH:MM:SS] Entering state STATENAME
* Shall log each transition trigger             [YYYY-MM-DD HH:MM:SS] Transition trigger TRIGGER
* Shall log each command generated              [YYYY-MM-DD HH:MM:SS] Issuing command COMMAND
* Debug information shall be date and time tagged in debug log [YYYY-MM-DD HH:MM:SS] DEBUG INFORMATION
* Debug information shall be written to debug log as required

## Inputs
* Configuration is be loaded from a configuration file unless otherwise stated
* Will retrieve DawnPowerDelay and DuskPowerAdvance from a config values DawnPowerDelay and DuskPowerAdvance respectively.
* Will retrieve ImagingTonight (true or false) and PoweredToday (true of false)
* Will re-read config file to determine ImagingTonight and PoweredToday at
least every 5 minutes.
* Will use data from CloudWatcher single line data file to determine when
Safe to Open and Safe to Image. Values SafeToOpen and SafeToImage will be derived from the CloudWatcher data line
* Will read the CloudWatcher single line data file at least twice per minute.
* Will communicate with Arduino Mount Monitor to determine if the Hydreon
* Rain Sensor or Pier Proximity sensor indicate Unsafe. Values SafeForRain and SafeAtPier are to be dervied from the Arduino input
* Will respond to Time based triggers
* Time based triggers may be relative to Astronomical Dawn and Astronomical
Dusk. AstroDawn and AstroDusk



