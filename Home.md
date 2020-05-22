# Main Functions
Functions common with all RTCs.

## Status Functions

<table>
    <thead>
        <tr>
            <th>Function </th>
            <th>Parameters</th>
            <th>Returns</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>isRunning()</td>
            <td>None</td>
            <td>Return boolean true or false</td>
            <td>This method returns status of clock.</td>
        </tr>
        <tr>
            <td>startClock()</td>
            <td>None</td>
            <td>None</td>
            <td>Starts the Clock</td>
        </tr>
        <tr>
            <td>stopClock()</td>
            <td>None</td>
            <td>None</td>
            <td>Stops the Clock</td>
        </tr>
    </tbody>
</table>

## Set Functions

<table>
    <thead>
        <tr>
            <th>Function </th>
            <th>Parameters</th>
            <th>Returns</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>setDay(unsigned int)</td>
            <td>From 1 to 31</td>
            <td>None</td>
            <td>Sets day on RTC</td>
        </tr>
        <tr>
            <td>setMonth(unsigned int)</td>
            <td>From 0 to 23</td>
            <td>None</td>
            <td>Sets month on RTC</td>
        </tr>
        <tr>
            <td>setYear(unsigned int)</td>
            <td>2 or 4 digit year</td>
            <td>None</td>
            <td>Sets year on RTC</td>
        </tr>
        <tr>
            <td>setWeek(unsigned int)</td>
            <td>for 1 to 7, 1 is Sunday</td>
            <td>None</td>
            <td>Sets week day on RTC</td>
        </tr>
        <tr>
            <td>setHours(unsigned int)</td>
            <td>From 0 to 59</td>
            <td>None</td>
            <td>Sets hour on RTC</td>
        </tr>
        <tr>
            <td>setMinutes(unsigned int)</td>
            <td>From 0 to 59</td>
            <td>None</td>
            <td>Sets minute on RTC</td>
        </tr>
        <tr>
            <td>setSeconds(unsigned int)</td>
            <td>From 0 to 59</td>
            <td>None</td>
            <td>Sets second on RTC</td>
        </tr>
        <tr>
            <td>setEpoch(time_t)</td>
            <td>Unix timestamp</td>
            <td>None</td>
            <td>Sets date and time on RTC</td>
        </tr>
    </tbody>
</table>

## Conslidated Set Functions

<table>
    <thead>
        <tr>
            <th>Function </th>
            <th>Parameters</th>
            <th>Returns</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>setTime(unsigned int, unsigned int, unsigned int)</td>
            <td>(hour, minute, second)</td>
            <td>None</td>
            <td>Sets time on RTC</td>
        </tr>
        <tr>
            <td>setDate(unsigned int, unsigned int, unsigned int)</td>
            <td>(day, month, year)</td>
            <td>None</td>
            <td>Sets time on RTC</td>
        </tr>
        <tr>
            <td>setDateTime(char* date, char* time)</td>
            <td>(__DATE__, __TIME__)</td>
            <td>None</td>
            <td>Sets date & time on RTC from build time</td>
        </tr>
    </tbody>
</table>

## Get Functions

<table>
    <thead>
        <tr>
            <th>Function </th>
            <th>Parameters</th>
            <th>Returns</th>     
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>getDay()</td>
            <td>None</td>
            <td>unsigned int</td>
            <td>Gets day from RTC</td>
        </tr>
        <tr>
            <td>getMonth()</td>
            <td>None</td>
            <td>unsigned int</td>
            <td>Gets month from RTC</td>
        </tr>
        <tr>
            <td>getYear()</td>
            <td>None</td>
            <td>unsigned int</td>
            <td>Gets year from RTC</td>
        </tr>
        <tr>
            <td>getWeek()</td>
            <td>None</td>
            <td>unsigned int</td>
            <td>Gets week day from RTC</td>
        </tr>
        <tr>
            <td>getHours()</td>
            <td>None</td>
            <td>unsigned int</td>
            <td>Gets hour from RTC</td>
        </tr>
        <tr>
            <td>getMinutes()</td>
            <td>None</td>
            <td>unsigned int</td>
            <td>Gets minute from RTC</td>
        </tr>
        <tr>
            <td>getSeconds()</td>
            <td>None</td>
            <td>unsigned int</td>
            <td>Gets second from RTC</td>
        </tr>
        <tr>
            <td>getEpoch()</td>
            <td>None</td>
            <td>time_t</td>
            <td>Gets Unix timestamp from RTC</td>
        </tr>
    </tbody>
</table>


# Special Functions
* [DS3231](../wiki/DS3231)
* [DS1307](../wiki/DS1307)
* [PCF8563](../wiki/PCF8563)
