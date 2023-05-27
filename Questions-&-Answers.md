These are questions you may ask about Snappy.

### Why doesn't Snappy work in my browser?

Snappy uses the [File System Access API](https://caniuse.com/native-filesystem-api) to save screenshots to a specified folder, as well as the [getDisplayMedia API](https://caniuse.com/mdn-api_mediadevices_getdisplaymedia) to capture screens, windows, and browser tabs. As of May 2023, the File System Access API is only fully supported on the desktop versions of Google Chrome and other Chromium-based browsers (Edge, Vivaldi, etc.), while the getDisplayMedia API is available on all desktop browsers to some extent, but no mobile browsers.

### How can I install Snappy?

In Google Chrome, click the three dots menu button in the toolbar, then select "Install Snappy." In Microsoft Edge, click the three dots menu, then navigate to Apps > Install Snappy.

### Why can't I capture a specific window or tab?

Some browsers only allow Snappy to capture screens and/or individual windows. Chromium-based browsers, like Google Chrome, Microsoft Edge, Vivaldi, and others should support all capture options.

### How can I save screenshots to cloud storage?

Snappy doesn't have direct integration with cloud storage services. If you have a cloud storage application on your device (like OneDrive or iCloud), you can create a folder inside that and then select it in Snappy.

### How can I prevent notifications and other elements from covering the screenshot?

This depends on the browser and operating system, but *generally*, selecting an individual window instead of a screen will hide content like system notifications.