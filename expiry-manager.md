# Subscription & Expiry Manager

A system so no renewal charge ever lands silently.

## How it works
- Register every known expiry/renewal date (memberships, trials, cards,
  phone plans) in one tracked list.
- Chained reminders fire days before each date, not on the day.
- Free trials get a cancel-by reminder early enough to act; cancelling a
  trial early keeps benefits until the trial end date.
- Monthly re-scan of subscriptions: what renewed, what is unused, what to
  cancel — cancellations only with the owner's confirmation.
- Verify "set to cancel" states from provider emails, not memory.
