<!-- (WO-017) Measured on WebView 153: the page froze 60 s after it was hidden. Chromium 143 cut the delay from 5 minutes to 1. -->
Android's WebView freezes your page **one minute** after your app leaves the screen (**five minutes** before WebView 143). The page stays frozen until the user opens your app again. A periodic fetch comes at most every 15 minutes, so most fetch events find the page frozen.

In a frozen page, your fetch and timeout callbacks still run, and so does the code they run synchronously. What they wait for does not come until the user opens your app again:

- timers (`setTimeout`, `setInterval`);
- network responses (`fetch()`, `XMLHttpRequest`);
- the promises that wait on either.

So a callback that awaits a network request or a timer before it calls `finish(taskId)` does not finish while your app is in the background. From tsbackgroundfetch 4.1.2, if the task is still open 5 seconds after its timeout, the SDK finishes it and logs a warning in Logcat (tag `TSBackgroundFetch`). Before 4.1.2 the task stayed open: JobScheduler held a wake lock for it, and counted a task left open 10 minutes or more against your app as a timed-out job.

The timeout still comes, 60 seconds after the event. Call `finish(taskId)` in your timeout callback synchronously, before any `await`:

```javascript
BackgroundFetch.configure({minimumFetchInterval: 15}, async (taskId) => {
  // In a frozen page, this await resolves only once the user opens the app.
  await fetch('https://example.com/data');
  BackgroundFetch.finish(taskId);
}, (taskId) => {
  // Finish at once: anything after an await waits for the user to open the app.
  BackgroundFetch.finish(taskId);
}).catch((reason) => {
  console.warn('[BackgroundFetch] configure() rejected:', reason);
});
```

!!! tip "Testing it"
    Press **HOME**, wait more than a minute, then simulate a fetch event:

    ```bash
    adb shell cmd jobscheduler run -f <your.application.id> 999
    ```
