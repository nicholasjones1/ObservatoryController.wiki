```
# State
#	Transition Condition
#		NextState
#			Transition Action

Start_State				# State machine always starts here,
	Always				# always transitions immediately ...
		Initialised_State	# to Initialised_State, performing the following actions ...
			Parse configuration file and initialise
			Create Log File
			Create DebugLog if required

Initialised_State
	Day?
		PrepareForDay_State
			no action
	!Day?
		PrepareForNight_State
			no action
			
PrepareForDay_State			# Makes no assumptions about power status or power requirements.
	PoweredToday?
		HotIdle_State
			run PowerEqptUp&ParkMount script
	
	!PoweredToday?
		ColdIdle_State
			wait for ParkMount&PowerEqptDown script to terminate
	
PrepareForNight_State			# Makes no assumptions about power status or power requirements.
	ImagingTonight?
		HotStandby_State
			run PowerEqptUp&ParkMount script
	
	!ImagingTonight?
		ColdStandby_State
			wait for ParkMount&PowerEqptDown script to terminate

HotIdle_State				# Daytime state with equipment powered up, mount parked.
	!PoweredToday?
		ColdIdle_State
			wait for ParkMount&PowerEqptDown script to terminate
	Night?
		PrepForNight_State
			no action
		
ColdIdle_State				# Daytime state with equipment powered down.
	PoweredToday?
		HotIdle_State
			run PowerEqptUp&ParkMount script
	Night?
		PrepForNight_State
			no action
		
HotStandby_State			# Night-time state with equipment powered up, mount parked.
	SafeToOpen?
		ReadyToImage_State
			run UnparkMount&StopTracking script
	!ImagingTonight?
		ColdStandby_State
			wait for ParkMount&PowerEqptDown script to terminate
	Day?				# Normal transition to Day if ImagingTonight.
		PrepForDay_State
			no action

ColdStandby_State			# Night-time state with equipment powered down.		
	ImagingTonight?
		HotStandby_State
			run PowerEqptUp&ParkMount script
	Day?				# Normal transition to day if !ImagingTonight.
		PrepForDay_State
			no action

ReadyToImage_State			# Safe night-time state, waiting to image,  mount unparked but not tracking.
	SafeToImage?
		Imaging_State
			run StartTracking script
	!SafeToOpen
		HotStandby_State
			run ParkMount script
	!ImagingTonight?
		ColdStandby_State
			wait for ParkMount&PowerEqptDown script to terminate
	Day?				# This condition should never occur because it will be proceeded by !SafeToOpen
		PrepForDay_State
			no action

Imaging_State				# Night time state while OK to Image with mount unparked and tracking.
	!SafeToImage
		ReadyToImage_State
			run StopTracking script
	!SafeAtPier
		HotStandby_State
			run ParkMount script
	!ImagingTonight?
		ColdStandby_State
			wait for ParkMount&PowerEqptDown  to terminate
	Day?				# This condition should never occur because it will be proceeded by !SafeToImage
		PrepForDay_State
			no action
```