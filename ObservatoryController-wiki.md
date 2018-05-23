Welcome to the ObservatoryController wiki!

# High level goals


# Scope and Requirements
* Will run on the imaging computer.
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






