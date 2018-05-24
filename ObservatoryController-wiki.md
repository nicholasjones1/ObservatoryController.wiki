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
* Time based triggers may be relative to Astronomical Dawn and Astronomical Dusk known as **AstroDawn ** and **AstroDusk **respectively.
* May use Noon and Midnight as Time based triggers
* Must support Delta Time based triggers (Timers)
* May query Power Status of Mount, Camera1, Camera2 from the Denkovi Relay Controller.

## Outputs
* Shall issue Park & UnPark Mount commands to the Mount through the ASCOM driver. ParkMount and UnParkMount
* Shall issue Stop Tracking & Resume Tracking commands to the Mount through the ASCOM driver. StopTracking and ResumeTracking.
* Shall use Denkovi Relay Controller to control power to Mount, Camera1, Camera2, Focuser/Rotator, Adaptive Optics & DewHeater

## Control Strategy
* Shall be able to be Started or Re-Started at any time.
* Shall be able to be Started or Re-Started with equipment power in any state.
* Shall be able to be Started or Re-Started when either SafeToOpen or UnsafeToOpen
* Shall be able to be Started or Re-Started wnen either SafeToImage or UnsafeToImage
* Shall not interruppt am imaging session because of state machine Start or Re-Start.

## Equipment Power Up/Down Strategy
* Equipment shall be powered up from DuskPowerAdvance before astronomical dusk until DawnPowerDelay after astronomical dawn while ImagingTonight.
* Equipment shall be powered down from DuskPowerAdvance before astronomical dusk until DawnPowerDelay after astronomical dawn while not ImagingTonight.
* Equipment shall be powered down from DawnDelay after astronomical dawn to DuskAdvance before astronomical dusk while not PoweredToday.
* Equipment shall be powered up from DawnDelay after astronomical dawn to DuskAdvance before astronomical dusk while PoweredToday.

## Powering off the mount
* The mount shall be parked before powering it off.
* Shall allow time for the mount to park before powering off.

## Powering up the Mount
* Shall connect to the Mount ASCOM driver after powering up the mount.
* Shall connect to the Mount Monitor Arduino after powering up the mount.

## Mount Park Status while Dome Closed/Open
* If the Mount is Powered Up and the Dome is Closed, the mount shall beParked.
* If the Mount is Powered Up and the Dome is Open the mount shall be UnParked.

## Mount Tracking status while SafeToImage
* If the Mount is Unparked and SafeToImage, the mount shall be tracking. This may be DANGEROUS unless SGP is in the house!
* If the Mount is Unparked and not SafeToImage, the mount shall not be tracking. This may trigger SGP recovery, but that is the mechanism to reestablish SGM imaging

## Mount Park Status while not SafeAtPier
The mount shall be Parked while not SafeAtPier. Parking will clear not SafeAtPier condition





