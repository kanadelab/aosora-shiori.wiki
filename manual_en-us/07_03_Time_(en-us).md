_This document has been translated from Japanese. Please check the [original document](07_03_Time) if something seems incorrect or outdated, and submit an issue if needed._

----

# Time

Date and time acquisition.

## Time.GetNowHour()
Gets the current hour in 24-hour format.
```
local hour = Time.GetNowHour(); // Current hour
```

## Time.GetGetNowMinute()
Gets the current minute.
```
local minute = Time.GetNowMinute(); // Current minute
```

## Time.GetNowYear()
Gets the current year.
```
local year = Time.GetNowYear(); // Current year
```

## Time.GetNowMonth()
Gets the current month.
```
local month = Time.GetNowMonth(); // Current month
```

## Time.GetNowDate()
Gets the current day.
```
local date = Time.GetNowDate(); // Current day
```

## Time.GetNowDayOfWeek()
Gets a number indicating the current day of the week.  
It is an integer in a sequence where 0 is Sunday and 6 is Saturday.

## Time.GetNowUnixEpoch()
Gets a numerical value representing the time according to the Unix epoch rules.