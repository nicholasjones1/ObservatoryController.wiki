```
/*==============================================================================*
v0.0	Initial design.								
v0.1	Added states to manage parking the mount.
v0.2	Added states and conditions to manage power up/down delays.
	
TODO:	Add night-time flats (panel) capability.
	Add sky flats capability?

State Machine Design Criteria:
==============================
The ObsMon state machine monitors observatory status and ensures equipment safety.

The state machine can be run at any time, irrespective of time of day, equipment 
status or conditions, and will transition to the desired state without toggling 
any outputs unnecessarily.

States can be characterised as either
	Transient States, where the machine will preform transition immediately.
	Short Term States, where the machine will wait for an action to complete, 
	or a timer to expire before transitioning.
	Long Term States, where the machine will spend significant time.
Short and Long Term States monitor all inputs to ensure the machine is always 
sensitive to any changes that may impact the observatory.  Transient States only
transition on specific conditions, but must provide a path if that condition is 
TRUE or FALSE.

States can be characterised as 
	Night-time States or 
	Daytime states.  
Equipment is powered down in daytime states unless PoweredToday() returns TRUE, 
and powered up in night-time states unless ImagingTonight() returns FALSE.

A set of Short Term states manage parking of the mount.  Any transition to a
Parking State shall be preceded by a call to ParkMount().

Another set of Short term States manage power up/down to ensure that power is 
never repeatedly toggled on and off.  No calls to PowerUp() or PowerDown() shall
be made outside these Power states.

Any Long Term State that has equipment powered up monitors SafeAtPier() to ensure
the telescope does not crash into the pier at the meridian.  If an imminent pier 
crash is detected by SafeAtPier() returning FALSE, the state machine will park 
the mount and transition to the corresponding Short Term Parking state.

Parking states and Power states are always preceded by a call to ParkMount() so
don't need to monitor SafeAtPier() since all efforts to ensure equipment safety 
have already been taken.
 *==============================================================================*/

/*------------------------------------------------------------------------------*
 Enumerate STATES:
 *------------------------------------------------------------------------------*/
typedef enum _STATE {
	// v0.0 states:
	// Transient states:
	START = 0,
	PREP_FOR_DAY,
	PREP_FOR_NIGHT,
	// Long term states:
	COLD_IDLE,
	HOT_IDLE,
	COLD_STANDBY,
	HOT_STANDBY,
	WAITING_TO_IMAGE,
	IMAGING,
	// v0.1 additional states:
	// Short term Park states.  ParkMount() must be called before transitioning to these states.
        // Nick comment: it is the run() of these states that performs the power-up of the mount, parks it and then return the next state transition that needs to follow - a idle or standby state
	PARK_2_COLDIDLE,
	PARK_2_HOTIDLE,
	PARK_2_COLDSTANDBY,
	PARK_2_HOTSTANDBY,
	// v0.2 additional states:
	// Short term Power states.  These are the only states allowed to call PowerUp() and PowerDown().
	POWERDOWN_2_IDLE,
	POWERUP_2_IDLE,
	POWERDOWN_2_STANDBY,
	POWERUP_2_STANDBY
 STATE;

/* Nick comments
Naming - Naming convention - not using numbers in names
    Park_To_ColdIdle
    Park_To_HotIdle
    Park_To_ColdStandby
    Park_To_HotStandby

Question, POWERDOWN_2_IDLE does this mean Powerdown to ColdIdle?
POWERDOWN_2_STANDBY, does this mean Powerdown to ColdStandby?

*/


/*------------------------------------------------------------------------------*
Transition Condition function prototypes:
 *------------------------------------------------------------------------------*/
bool	isDay(void);		// Returns true if (AstroDawn + DawnDelay < Now() <= AstroDusk - DuskAdvance).
bool	isPoweredToday(void);	// Returns true if equipment is to be powered up today.
bool	isImagingTonight(void);	// Returns true if equipment is to be powered up to allow imaging tonight.
bool	isSafeToOpen(void);	// Returns true if safe to open dome.
bool	isSafeAtPier(void);	// Returns false if scope is at Meridian Limit, else true.
bool	isConnectFailed(void);	// Returns true if the mount ASCOM driver failed to connect to the mount.
bool	isParked(void);		// Returns true if mount has parked.
bool	isPowerUpTimerExp(void);	// Returns true if PowerUp Timer expired.
bool	isPowerDownTimerExp(void);// Returns true if PowerDown Timer expired.

/*------------------------------------------------------------------------------*
Transition Action function prototypes:
 *------------------------------------------------------------------------------*/
void	LoadConfig(void);	// Loads details from config file, opens log file and debug file if required.
void	PowerUp(void);		// Powers equipment up and starts PowerUp Timer. 
void	ParkMount(void);	// Connects to the Mount ASCOM driver and issues Park Command.
				// Uses the file system to indicate the following status options:
				// ??CONNECTING, indicating that the ASCOM driver is connecting to the mount.
				// CONECTION_FAILED, indicating that the mount is probably powered down.
				// ??PARKING, indicating that the mount is in the process of parking.
				// PARKED, indicating that the mount is parked.
				// ??TIMEOUT, indicating that the mount timed out parking??
void	PowerDown(void);	// Powers equipment down and starts PowerDown Timer.
void	UnParkMount(void);	// Connects to the Mount ASCOM driver and issues an UnPark Command.
				// Does not provide feedback of success or failure since the State Machine does not make use of this.
void	StopTracking(void);	// Connects to the Mount ASCOM driver and issues a Stop Tracking Command.
				// Does not provide feedback of success or failure since the State Machine does not make use of this.
void	StartTracking(void);	// Connects to the Mount ASCOM driver and issues a Start Tracking Command.
				// Does not provide feedback of success or failure since the State Machine does not make use of this.

/*------------------------------------------------------------------------------*
Define ObsMon State Machine:
 *------------------------------------------------------------------------------*/
BEGIN_STATEMACHINE ObsMon_State_Machine
{
        // State machine always starts here.
	STATE START			
	{
		( Day() )				PREP_FOR_DAY		{}
		( !Day() )				PREP_FOR_NIGHT		{}
	}
        // Makes no assumptions about power status or power requirements.
	STATE PREP_FOR_DAY		
	{
		( PoweredToday() )			PARK_2_HOTIDLE		{ParkMount();}
		( !PoweredToday() )			PARK_2_COLDIDLE		{ParkMount();}
	}
        // Makes no assumptions about power status or power requirements.
	STATE PREP_FOR_NIGHT
	{
		( ImagingTonight() )			PARK_2_HOTSTANDBY	{ParkMount();}
		( !ImagingTonight() )			PARK_2_COLDSTANDBY	{ParkMount();}
	}
        // Long term Daytime state with equipment powered down.
	STATE COLD_IDLE			
	{
		( PoweredToday() )			POWERUP_2_IDLE		{}
		( !Day() )				PREP_FOR_NIGHT		{}
	}
        // Long term Daytime state with equipment powered up, mount parked.
	STATE HOT_IDLE			
	{
		( !PoweredToday() )			PARK_2_COLDIDLE		{ParkMount();}
		( !Day() )				PREP_FOR_NIGHT		{}
		( !SafeAtPier() )			PARK_2_HOTIDLE		{ParkMount();}
	}
        // Long term Night-time state with equipment powered down.
	STATE COLD_STANDBY		
	{
		( ImagingTonight() )			POWERUP_2_STANDBY	{}
		( Day() )				PREP_FOR_DAY		{}
	}
        // Long term Night-time state with equipment powered up, mount parked.
	STATE HOT_STANDBY		
	{
		( !ImagingTonight() )			PARK_2_COLDSTANDBY	{ParkMount();}
		( Day() )				PREP_FOR_DAY		{}
		( !SafeAtPier() )			PARK_2_HOTSTANDBY	{ParkMount();}
		( SafeToOpen() )			READY_TO_IMAGE		{UnParkMount(); StopTracking();}
	}
        // Long term night-time state, waiting to image, mount unparked but not tracking.
	STATE READY_TO_IMAGE		
	{
		( !ImagingTonight() )			PARK_2_COLDSTANDBY	{ParkMount();}
		( Day() )				PREP_FOR_DAY		{}
		( !SafeAtPier() )			PARK_2_HOTSTANDBY	{ParkMount();}
		( !SafeToOpen() )			PARK_2_HOTSTANDBY	{ParkMount();}
		( SafeToImage() )			IMAGING			{StartTracking();}
	}
        // Long term Night-time state while OK to Image with mount unparked and tracking.
	STATE IMAGING			
	{
		( !ImagingTonight() )			PARK_2_COLDSTANDBY	{ParkMount()}
		( Day() )				PREP_FOR_DAY		()
		( !SafeAtPier() )			PARK_2_HOTSTANDBY	{ParkMount();}
		( !SafeToOpen() )			PARK_2_HOTSTANDBY	{ParkMount();}
		( !SafeToImage() )			READY_TO_IMAGE		{StopTracking();}
	}
        
        /*
          Short term Parking state, completes the park then powers down
          unless Day() or PoweredToday() changes.
        */
	STATE PARK_2_COLDIDLE 
	{
		( !Day() & !ImagingTonight() )		PARK_2_COLDSTANDBY	{}
		( !Day() & ImagingTonight() )		PARK_2_HOTSTANDBY	{}
		( PoweredToday() )			PARK_2_HOTIDLE		{}
		( Parked() )				POWERDOWN_2_IDLE	{}
		( ConnectionFailed() )			COLD_IDLE		{}
	}

        /*
           Short term Parking state, completes the park, 
           power up if necessary unless Day() or PoweredToday() changes.
         */
	STATE PARK_2_HOTIDLE
	{
		( !Day() & !ImagingTonight() )		PARK_2_COLDSTANBY	{}
		( !Day() & ImagingTonight() )		PARK_2_HOTSTANDBY	{}
		( !PoweredToday() )			PARK_2_COLDIDLE		{}
		( Parked() )				HOT_IDLE		{}
		( ConnectionFailed() )			POWERUP_2_IDLE		{}
	}
        /*
           Short term Parking state, completes park, 
          then power down unless Day() or ImagingTonight() changes.
        */
	STATE PARK_2_COLDSTANDBY
	{
		( Day() & PoweredToday() )		PARK_2_HOTIDLE		{}
		( Day() & !PoweredToday() )		PARK_2_COLDIDLE		{}
		( ImagingTonight() )			PARK_2_HOTSTANDBY	{}
		( Parked() )				POWERDOWN_2_STANDBY	{}
		( ConnectionFailed() )			COLD_STANDBY		{}
	}
	STATE PARK_2_HOTSTANDBY		// Short term Parking state, completes park, power up if necessary unless Day() or ImagingTonight() changes.
	{
		( Day() & PoweredToday() )		PARK_2_HOTIDLE		{}
		( Day() & !PoweredToday() )		PARK_2_COLDIDLE		{}
		( !ImagingTonight() )			PARK_2_COLDSTANDBY	{}
		( Parked() )				HOT_STANDBY		{}
		( ConnectionFailed() )			POWERUP_2_STANDBY	{}
	}
	STATE POWERDOWN_2_IDLE		// Short term Power state waits until mount has been powered up long enough before powering it down.
	{
		( !SafeAtPier() )			PARK_2_COLDIDLE		{ParkMount();}
		( !Day() & !ImagingTonight() )		POWERDOWN_2_STANDBY	{}
		( !Day() & ImagingTonight() )		HOT_STANDBY		{}
		( PoweredToday() )			HOT_IDLE		{}
		( PowerUpTimerExp() )			COLD_IDLE		{PowerDown();}
	}
	STATE POWERUP_2_IDLE		// Short term Power state waits until mount has been powered down long enough before powering it up.
	{
		( !Day() & !ImagingTonight() )		COLD_STANDBY		{}
		( !Day() & ImagingTonight() )		PARK_2_HOTSTANDBY	{PowerUp(); ParkMount();}
		( !PoweredToday() )			COLD_IDLE		{}
		( PowerDownTimerExp() )			PARK_2_HOTIDLE		{PowerUp(); ParkMount();}
	}
	STATE POWERDOWN_2_STANDBY	// Short term Power state waits until mount has been powered up long enough before powering it down.
	{
		( !SafeAtPier() )			PARK_2_COLDSTANDBY	{ParkMount();}
		( Day() & PoweredToday() )		HOT_IDLE		{}
		( Day() & !PoweredToday() )		POWERDOWN_2_IDLE	{}
		( ImagingTonight() )			HOT_STANDBY		{}
		( PowerUpTimerExp() )			COLD_STANDBY		{PowerDown();}
	}
	STATE POWERUP_2_STANDBY		// Short term Power state waits until mount has been powered down long enough before powering it up.
	{
		( Day() & PoweredToday() )		POWERUP_2_IDLE		{}
		( Day() & !PoweredToday() )		COLD_IDLE		{}
		( !ImagingTonight() )			COLD_STANDBY		{}
		( PowerDownTimerExp() )			PARK_2_HOTSTANDBY	{PowerUp(); ParkMount();}
	}
}
```