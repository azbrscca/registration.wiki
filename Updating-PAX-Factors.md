## Step-by-Step Guide to Updating PAX Factors in the Registration Database

Log in to the Ionos console, click _Hosting_, then click _Databases_. Open the _live registration database_ in PhpMyAdmin.

Find the table `ax_scca_classes` and click on it, then click on SQL in the top nav header.

_Query for the current active classes (assuming you run this in December)_
```
SELECT `id` as `prev_id`, `name`, `initials`, `pax`, `type`, `date_effective` from `ax_scca_classes` where YEAR(`date_effective`) = YEAR(CURRENT_DATE);
```

_Export results as SQL using Custom options_
- Under _Format-specific options_, uncheck _Display comments_
- Under _Format-specific options_, toggle _data_ instead of the default of structure and data
- Click _Go_ to export

_Open the exported SQL file and make manual edits_
- Find/replace all instances of `2019` (expiring year) with `2020` (new year) to update the `date_effective`. If classes were added mid-year, be sure to reset the `month` and `date` to `01` and `01`
- Manually update the PAX factors in the SQL
- If adding a new class, set the `prev_id` for the new class to be `0`. All this does is help move cars forward to their updated class when a user registers for a new event. It prevents users from having to manually update their dropdown.
- Run the SQL!

Once the insert is done, run this query as well to set the `date_created` field for the new classes (update the year!):
```
UPDATE `ax_scca_classes` SET `date_created` = CURRENT_TIMESTAMP where YEAR(`date_effective`) = 2020;
```
Or alternatively (again assuming you run this in December):
```
UPDATE `ax_scca_classes` SET `date_created` = CURRENT_TIMESTAMP where YEAR(`date_effective`) = (YEAR(CURRENT_DATE)+1);
```

### Recommendations
- PhpMyAdmin allows testing of a query before executing it. I definitely recommend this and tend to review the number of rows affected as a sanity check that the query is doing the right thing
- Past database updates, for PAX factor updates and other modifications, are saved in the `db/updates` directory
- I usually test drive this on the dev database first (you need this done in case you want to open test events on the dev site to play around with stuff)