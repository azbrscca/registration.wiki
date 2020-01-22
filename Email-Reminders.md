## Registration Open &amp; Close Email Reminders

Under _Account_ then _Email Reminders_ individuals can select to be notified via email when an event recently opened for registration or is nearing the close of registration. These email are kicked off via a cron job (`crontab -e` to view).

```
# run every two hours on the second minute
2 */2 * * * /usr/bin/php7.3 /kunden/homepages/12/d270970334/htdocs/registration.azbrscca.org/cron/emails.php
```

The script looks for events that have opened for registration in the last twelve hours or are closing in the next 12 hours. There is tracking in the `ax_event_reminders` table to prevent duplicate reminders for the same event.

User configuration for event reminders is stored in the `ax_reminders` table. Entrants can customize reminders per organization and can independently toggle reminders for event opening and closing.