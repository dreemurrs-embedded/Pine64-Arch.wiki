For apps that aren't supported for mobile (e.g. gnome-system-monitor, gnome-maps,...), it's possible to make Phoc to scale the app to fit with the display.

As of phoc-0.4.0-2, scale-to-fit helper script is available, which makes this task simpler, and it's also very easy to adapt it to an app.

To do this, open the terminal:
1. Run your favorite wayland app, but with the following environment variable: `WAYLAND_DEBUG=client`
2. Look for something that looks like this `xdg_toplevel@37.set_app_id(“firefox”)`
3. Now the name inside set_app_id is your appid (which is "firefox"), now to adapt it you need to exit the app and run: `scale-to-fit firefox on`

And without reboot or any modification, the application will start just fine.