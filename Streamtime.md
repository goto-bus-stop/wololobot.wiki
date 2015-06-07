A thing by [@jazzpi](https://github.com/jazzpi)!

Streamtime commands:

 * `!streamtime` - shows when the next scheduled stream is supposed to be. This is extracted from the Twitch stream description, see [here](https://github.com/goto-bus-stop/wololobot/pull/3).
 * `!streamtime overwrite` - overwrites the output of `!streamtime` with the given text. The overwrite text can contain some special strings: `$iftime{...}` will output `...` if there is a stream scheduled, and `$time` will output a countdown timer to the next stream.
 * `!streamtime overwrite_time` - overwrites the next stream time. Time format is `YYYY-MM-DD hh:mm [AM|PM] [timezone]`.
 * `!streamtime overwrite_discard` - discards overwrite message and time, resetting to the default behaviour.
 * `!streamtime update` - checks the stream description again for upcoming stream times. This is also done automatically every 5 minutes, so you usually won't have to use the `update` command.