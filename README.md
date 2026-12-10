# Date-Library-project--cpp

A small C++ library for working with dates, built around one class: `clsDate`. It keeps a single date and collects the usual date work in one place, so the calling code reads like `Date1.IncreaseDateByOneMonth()` instead of hand-written day/month/year arithmetic. A second small class, `clsPeriod`, holds a start date and an end date and answers questions about ranges.

## Files

| File | What it is |
| --- | --- |
| `clsDate.h` | The library: the `clsDate` class. |
| `clsPeriod.h` | `clsPeriod`: a start date and an end date, with overlap checks. |
| `clsString.h` | `clsString`: the string class `clsDate.h` uses to split a date string. |
| `Data Library.cpp` | Demo console program that creates `clsDate` objects, calls several methods and prints each result. |

`clsDate.h` uses `clsString::Split` from `clsString.h` to turn a date string like `"31/1/2022"` into day, month and year. `clsString.h` is part of this repo, so the project builds from these files as they are.

## The class

`clsDate` keeps its date in three private shorts, `_Day`, `_Month` and `_Year`, reached through the `Day`, `Month` and `Year` properties (backed by `GetDay()`/`SetDay()` and so on). Those properties use `__declspec(property(...))`, so the library builds in Visual Studio; GCC and Clang do not support it.

Four constructors:

- empty - today's date
- `"31/1/2022"` - a date written as `day/month/year`
- `(20, 12, 2022)` - day, month, year
- `(250, 2022)` - the day's order in the year, plus the year

Most operations come in two forms: a static version that takes a date and returns the result, e.g. `clsDate::GetDifferenceInDays(Date1, Date2)`, and an instance version that works on the object's own value, e.g. `Date1.GetDifferenceInDays(Date2)`. The methods that change the date update it in place; the rest only return a value.

## Methods

**Validity and text**

- `IsValidDate` / `IsValid` - is this a real calendar date
- `isLeapYear`
- `DateToString` - `d/m/yyyy`
- `Print`

**Counting**

- `NumberOfDaysInAYear`, `NumberOfDaysInAMonth`
- `NumberOfHoursInAYear`, `NumberOfHoursInAMonth`
- `NumberOfMinutesInAYear`, `NumberOfMinutesInAMonth`
- `NumberOfSecondsInAYear`, `NumberOfSecondsInAMonth`
- `DaysFromTheBeginingOfTheYear`
- `DaysUntilTheEndOfMonth`, `DaysUntilTheEndOfWeek`, `DaysUntilTheEndOfYear`

**Calendars and names**

- `GetSystemDate`
- `DayOfWeekOrder`, `DayShortName`, `MonthShortName`
- `PrintMonthCalendar`, `PrintYearCalendar`
- `GetDateFromDayOrderInYear`

**Adding and subtracting**

- `AddOneDay`, `AddDays`
- `IncreaseDateByOneWeek`, `IncreaseDateByXWeeks`, `IncreaseDateByOneMonth`, `IncreaseDateByXMonths`, `IncreaseDateByOneYear`, `IncreaseDateByXYears`, `IncreaseDateByXDays`, `IncreaseDateByOneDecade`, `IncreaseDateByXDecades`, `IncreaseDateByOneCentury`, `IncreaseDateByOneMillennium`
- the same set again as `DecreaseDateBy...`, starting with `DecreaseDateByOneDay`

**Comparing**

- `CompareDates` - returns `Before`, `Equal` or `After` (`enDateCompare`)
- `IsDate1BeforeDate2`, `IsDate1EqualDate2`, `IsDate1AfterDate2`
- `GetDifferenceInDays` - with an optional `IncludeEndDay`
- `SwapDates`

**Work and vacation**

- `IsWeekEnd`, `IsEndOfWeek`, `IsBusinessDay`
- `CalculateBusinessDays`, `CalculateVacationDays`, `CalculateVacationReturnDate`
- `CalculateMyAgeInDays`

**Checks on a date**

- `IsLastDayInMonth`, `IsLastMonthInYear`

## The class clsPeriod

`clsPeriod` holds a `StartDate` and an `EndDate`, both public.

- `IsOverlapPeriods(Period1, Period2)` - do two periods overlap
- `IsOverLapWith(Period2)` - the same check on the object's own period
- `Print`
