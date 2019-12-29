## Updating user privileges

This is a manual process that requires database access. In the `ax_entrants` table, there is a column labeled `user_type_id`. These ids correlate to values in the `ax_user_types` table.

| level | description |
| ----- | ----- |
| 9 | System Administrator |
| 5 | Organization Administrator |
| 1 | Read Only User |

_System Administrator_: access to managing events and editing data for any organization
_Organization Administrator_: access to manage events and edit data for a single organization, which is specified with the `organization_id` field on the user's record
_Read Only User_: a normal user or 'entrant'; 'read-only' is an inaccurate description since these users can manipulate their own data

When removing privileges from a user, it is recommended that their `organization_id` be reset to `0` in addition to setting their `user_type_id` to `1`.
