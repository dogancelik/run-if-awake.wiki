## How to use it with Don't Sleep

Run If Awake is useful with [Don't Sleep](http://www.softwareok.com/?seite=Microsoft/DontSleep)

1. Create a Batch script named: `dont.bat`
2. Copy contents below:

```batch
taskkill /F /IM DontSleep_x64.exe /T
start /B %~dp0DontSleep_x64.exe -bg use_timer=1 set_timer=60 && exit
```

3. Set command to `dont.bat` in Run If Awake.
4. Set interval timer to 60 minutes
5. Start program like below

![window](https://user-images.githubusercontent.com/486818/28598544-f228432c-71ac-11e7-9ca3-6e676a1bf15e.png)