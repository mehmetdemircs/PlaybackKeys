# Manual playback checks

These cases come from the 27 October 2026 review of PlaybackKeys 0.7.0 (`5635d3e`). They describe expected behavior to test. Results depend on the browser, permissions and site.

| Scenario | What to check |
| --- | --- |
| Start videos in two tabs, then deliberately select one and press a shortcut. | Only the selected video responds, once. |
| Start a lecture, scroll the player out of view and press pause. | The same lecture pauses. |
| Save a custom seek interval, restart the browser and seek once. | The first command uses the saved interval. |
| Grant site access, reload, then revoke access. | The controls reflect effective permission at each step and explain when playback is unavailable. |
| Complete setup and try the first shortcut using only the keyboard. | Focus stays visible and the user can tell whether the command worked. |
| Open the privacy link from each localized store listing. | Each link opens the intended policy without requiring a sign-in. |
