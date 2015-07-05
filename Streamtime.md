Streamtime commands:

Command|Level|Description|Examples
-------|-----|-----------|--------
`!streamtime`|Anyone|Shows when the next scheduled stream is supposed to be. This is extracted from the Twitch stream description, see [here](https://github.com/goto-bus-stop/wololobot/pull/3).
`!streamtime overwrite`|Mod|Overwrites the output of `!streamtime` with the given text. The overwrite text can contain some special strings: `$iftime{...}` will output `...` if there is a stream scheduled, and `$time` will output a countdown timer to the next stream.|`!streamtime overwrite ZeroEmpires is currently on vacation.$iftime{ Next stream in $time}`
`!streamtime overwrite_time`|Mod|Overwrites the next stream time. Time format is `YYYY-MM-DD hh:mm [AM|PM] [timezone]`.|`!streamtime overwrite_time 2015-08-17 13:30 PST`
`!streamtime overwrite_discard`|Mod|Discards overwrite message and time, resetting to the default behaviour.
`!streamtime update`|Anyone|Checks the stream description again for upcoming stream times. This is also done automatically every 5 minutes, so you usually won't have to use the `update` command.