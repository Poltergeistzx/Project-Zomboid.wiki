### GameTime Instance
getGameTime() returns the actual instance
GameTime.instance from Lua is not the same and has the defaults of the class

## Calendar and Date functions
_*Month, Day are used like indexes starting from 0, increase / lower them by 1 where needed._

### World Dates 
* Defaults of class: 2012,7,22,9,0
* Zombie Outbreak: 1993,6,8,9,0
* Game start: StartYear, StartMonth, StartDay, StartTimeOfDay, 0

_*these are persistent values based on the sandbox start values_

### Calculate time difirence by using calendar functionality
```lua
local timeCalendar = getGameTime():getCalender()
local currentTime = timeCalendar:getTimeInMillis()

--safe to do on GameTime instance calendar but you can get a new calendar instead with Calendar.getInstance()
timeCalendar:set(1993,6,8,9,0)
local dateTime = timeCalendar:getTimeInMillis()

--calculate and do things on difference
local dt = math.abs(currentTime - dateTime)
print("Calculated Time Difference: ",dt)
local minMod, hourMod, dayMod = 1000*60, 1000*60*60, 1000*60*60*24
local days = math.floor(dt/dayMod)
if days ~= 0 then
	print("D: ",days)
	dt = dt % dayMod
end
local hours = math.floor(dt/hourMod)
if hours ~= 0 then
	print("H: ",hours)
	dt = dt % hourMod
end
local minutes = math.floor(dt/minMod)
if minutes ~= 0 then
	print("M: ",minutes)
	dt = dt - minutes*minMod
end
```

Cross class functionality:
* 	Updates the helicopter values for day, start & end time. Calls the helicopter pickRandomTarget.
* 	ErosionSeason also has dawn, dusk times which are more acurate and use float type.

Notes:
* PZ uses the PZCalendar class for calendar, which has available a minimal number of functions from the java Calendar class. The Kahlua os.date has a very similar functionality and can be somewhat limited as well, especially when it comes to locales.
* 	You can get the real time by using the Calendar.getInstance() which always return a new PZCalendar object with current time or the os.time function. However game functions should rarely require these.
* 	41.68 - When Using the Event EveryHours, the getNightsSurvived and getWorldAgeHours will be lower by a day, every day at 7.
