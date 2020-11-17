![Setup-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/quick-start.png)
# Binding

## Unique Phrase

You need to have a **unique** binding phrase in the [`user_defines.txt`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/user_defines.txt) file.  After flashing your TX and RX will automatically be bound:

```c
-DMY_BINDING_PHRASE="default ExpressLRS binding phrase"
```

## Connection Check

Go to the `Telemetry Page` of your model setup and try to find new sensors. If the telemetry data shows up then you are connected!

**NOTE: The [BIND] button on the LUA script is still a work in progress, and should not be used to attempt binding!**