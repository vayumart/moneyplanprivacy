# Play Console answers for MoneyPlan

Not part of the website. Use this as a reference when filling in the Play Console forms.

## App content → Privacy policy
URL: `https://<your-host>/index.html` (must be public, no login, not a PDF)

## App content → Data safety
| Question | Answer |
|---|---|
| Does your app collect or share any of the required user data types? | **No.** All data stays on the device and is never sent to you or a third party. |
| Is all collected data encrypted in transit? | Not applicable (no data collected). |
| Do you provide a way for users to request data deletion? | Not applicable (no account). In-app: Profile → Erase all data. |

Note: the Expo Updates check sends only app version, platform and channel, with the IP address, to Expo. This is generally treated as app functionality and not user data, but re-check the current Play Data safety guidance before submitting.

## App content → Data deletion (account deletion URL)
The app has no accounts. If the form still asks for a URL, use `https://<your-host>/delete-data.html`.

## Other declarations
| Item | Answer |
|---|---|
| Ads | No ads |
| App access | All functionality available without login |
| Target audience | 18 and over (not designed for children) |
| Financial features | Personal finance tracking only. No loans offered, no payments, no banking, no investment or trading |
| Permissions | POST_NOTIFICATIONS (reminders). Confirm the final list in the built manifest, as library permissions such as RECEIVE_BOOT_COMPLETED and VIBRATE may be merged in |
| Content rating | Everyone / no sensitive content |
