
# Auto Fix 5Ghz Router

## Description

An unfinished automation project.

Some time ago, I noticed that my router's Wi-Fi connection was experiencing poor performance, occasionally becoming almost completely unstable.

After investigating the issue, I discovered that the 5 GHz band could potentially contribute to interference or connectivity issues, particularly with 2.4 GHz-only devices and at greater distances from the router.

I decided to disable the 5 GHz band. However, due to external factors, it would periodically become enabled again, forcing me to manually access the router's settings and disable it once more.

After dealing with this repetitive process, I decided to automate the entire procedure using Python and the `selenium` library.

The script automatically:
1. Accesses the router's administration panel.
2. Logs in using the configured credentials.
3. Navigates to the Wi-Fi settings.
4. Disables the 5 GHz frequency band.
5. Restarts the router.

The project is still incomplete, but it has also been a valuable opportunity to experiment with browser automation using Python and Selenium.
