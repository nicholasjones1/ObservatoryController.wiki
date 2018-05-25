ObsMan State Machine

#State
#	Transition Condition
#		NextState
#			Transition Action

Start_State				# State machine always starts here,
	Always				# Always transitions immediately ...
		Initialised_State	# to Initialised_State, doing the following actions ...
			Parse configuration file and initialise
			Create Log File
			Create DebugLog if required

Initialised_State
	Day?
		PrepareForDay_State
	!Day?
		PrepareForNight_State
			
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
		
ColdIdle_State				# Daytime state with equipment powered down.
	PoweredToday?
		HotIdle_State
			run PowerEqptUp&ParkMount script
	Night?
		PrepForNight_State
		
HotStandby_State			# Night-time state with equipment powered up, mount parked.
	SafeToOpen?
		ReadyToImage_State
			run UnparkMount&StopTracking script
	!ImagingTonight?
		ColdStandby_State
			wait for ParkMount&PowerEqptDown script to terminate
	Day?				# Normal transition to Day if ImagingTonight.
		PrepForDay_State

ColdStandby_State			# Night-time state with equipment powered down.		
	ImagingTonight?
		HotStandby_State
			run PowerEqptUp&ParkMount script
	Day?				# Normal transition to day if !ImagingTonight.
		PrepForDay_State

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
