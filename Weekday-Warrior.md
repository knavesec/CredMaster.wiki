### Overview

In an effort to blend into typical user traffic, the Weekday Warrior flag allows you to spray Monday-Friday at 7AM, 11AM and 3PM. It will not spray on the weekends, nor during the night. If you get a valid hit, it would be much more likely to go undetected by an opposing SOC. 

### Command Line

This input is specified by `--weekday-warrior <UTC offset>`. The input UTC offset helps orient the program to the desired timezone of your target. For example if you were in the UK, your 7AM is a different time than New York's 7AM. 

### Example Command

```
credmaster.py <usual arguments> --weekday-warrior -6
```
