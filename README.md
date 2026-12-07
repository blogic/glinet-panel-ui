# glinet-panel-ui

The front panel interface for the GL.iNet BE10000 and BE14000: a 320x240 DRM
display with a capacitive touchscreen, driven from ucode.

It shows an idle clock with the weather and the link rate, then a set of pages
the user swipes between: traffic, wireless, the networks and their switches, the
radios, QR codes to join them, the clients, the interfaces and their addresses,
the ports, the system gauges, brightness and reboot. Rows open sub pages with
the detail behind them.

Written against [ucode-mod-lvgl](https://github.com/blogic/ucode-mod-lvgl).

## Screens

Every picture below is the panel itself at 320x240, taken with
ubus call lvgl screenshot.

<table>
<tr>
<td align="center"><img src="screenshots/idle.png" width="240"><br><sub>Idle</sub></td>
<td align="center"><img src="screenshots/pin.png" width="240"><br><sub>PIN</sub></td>
<td align="center"><img src="screenshots/traffic.png" width="240"><br><sub>Traffic</sub></td>
</tr>
<tr>
<td align="center"><img src="screenshots/weather.png" width="240"><br><sub>Weather</sub></td>
<td align="center"><img src="screenshots/wifi.png" width="240"><br><sub>Wi-Fi</sub></td>
<td align="center"><img src="screenshots/wifi-ssid.png" width="240"><br><sub>Wi-Fi, one network</sub></td>
</tr>
<tr>
<td align="center"><img src="screenshots/qrcodes.png" width="240"><br><sub>QR codes</sub></td>
<td align="center"><img src="screenshots/ports.png" width="240"><br><sub>Ports</sub></td>
<td align="center"><img src="screenshots/system.png" width="240"><br><sub>System</sub></td>
</tr>
</table>

## Notices

Anything on the router can put a notice across the top of the panel, in front
of whatever page is shown:

    ubus call lvgl notify '{ "title": "Backup", "text": "Finished in 4 min" }'
    ubus call lvgl dismiss

* `level`: `info`, `warn` or `error`, the colour of the mark. `info` by
  default.
* `timeout`: seconds until it goes, 5 by default. 0 keeps it until it is
  tapped or dismissed. A tap always takes it down.
* `icon`: the mark on the left, by default the level's own. One of `info`,
  `warning`, `error`, `check`, `shield`, `wifi`, `globe`, `lock` and `sun`,
  or the path of a PNG of your own, drawn as a coverage mask like these.
* `busy`: true counts dots up behind the last line, for "switching" until
  the outcome replaces it.
* `wake`: `light`, the default, lights an idle panel over the idle screen for
  as long as the notice is up, then lets it go back to idle. `full` wakes it as
  a touch would, so with a PIN set the keypad comes up under the notice.
* `locked`: what it shows while the panel is shut behind its PIN, on the idle
  screen and the keypad: `show` everything, only the `title` (the default), or
  `hide` it until the PIN has been entered. Without a PIN nothing is held back.

There is one notice at a time. A new one replaces the one before it, so a
caller can report progress and then the outcome.

## Packaging

The OpenWrt package is glinet-panel-ui in
[feed-blogic](https://github.com/blogic/feed-blogic).

## Licence

The application is GPL-2.0-only; LICENSE.txt carries the text.
