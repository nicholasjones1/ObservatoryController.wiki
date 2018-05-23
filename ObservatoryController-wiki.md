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



