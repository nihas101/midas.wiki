# Main Page

TODO

# Shareholders

The **Shareholders** page provides an overview of the shareholders managed by the application. It is available at:

```text
<base-url>/shareholders
```

To open the page, select the **Shareholders** item in the navigation.

[TODO: Add a screenshot of the Shareholders page]

The page contains a table showing the current shareholders.

## Creating New Shareholders

A new shareholder can be created by clicking the **Add Shareholder** button. This displays entry fields for:

- An optional ID, which is displayed in PDF and XLSX exports
- The shareholder’s first name
- The shareholder’s last name

[TODO: Add a screenshot of the page after clicking **Add Shareholder**.]

After entering the shareholder’s data, click **Save** to create the shareholder. To discard the entered data, click **Cancel** next to the entry fields.

## Editing and Deleting Existing Shareholders

Each shareholder row contains a list of available actions. These actions allow you to edit or delete the corresponding shareholder.

[TODO: Add a screenshot highlighting the actions available for a shareholder row.]

Clicking **Edit** makes the shareholder’s ID, first name, and last name editable. Click **Save** to persist the changes. Clicking **Cancel** discards the changes and restores the previous values.

Clicking **Delete** opens a confirmation dialog asking whether the shareholder, including all associated data, should be deleted. Click **Delete** in the dialog to confirm the deletion. Clicking **Cancel** closes the dialog without deleting the shareholder.

[TODO: Add a screenshot of the deletion confirmation dialog.]

## Deletion with Restrict Mode

The **Delete**-button may be disabled depending on the configured deletion mode. When the deletion mode is set to **restrict**, a shareholder cannot be deleted if other data is still associated with that shareholder. In this case the associated data must be deleted before the shareholder can be deleted. This is intended to prevent accidental deletion of shareholders.

[TODO: Add a screenshot showing the tool tip when a shareholder cannot be deleted]

By default the mode is set to **cascade**, which will delete the shareholder and their associated data.

# Bookings

TODO

# Account Statements

TODO

# Interest

TODO

# Export

TODO

# Backup

TODO

# Settings

TODO