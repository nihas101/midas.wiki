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

# Interest Calculation

The **Interest Calculation** page calculates interest for a selected shareholder and year. It is available at:

```text
<base-url>/interest-calculation
```

To open the page, select **Interest Calculation** in the navigation.

[TODO: Add a screenshot of the Interest Calculation page]

The page displays the interest calculation based on the selected shareholder’s bookings for the selected year.

## Selecting a Shareholder and Year

Before a calculation can be displayed, select:

- A shareholder
- A year

Use the shareholder and year selectors in the header of the page.

[TODO: Add a screenshot highlighting the shareholder and year selectors.]

Once both values have been selected, the page loads the applicable bookings and displays the interest calculation. If either value is missing, the calculation table remains empty and the page actions are unavailable.

## Entering the Interest Rate

The **Interest Rate** field defines the percentage used for the calculation.

[TODO: Add a screenshot highlighting the Interest Rate field.]

When the interest rate is changed, the calculation is recalculated automatically.

Only valid percentage values can be entered. If an invalid value is entered, the field is marked as invalid and an error notification is displayed.

## Automatically Updating the Interest Booking

The **Update Interest Automatically** checkbox controls whether the calculated interest is recorded as a booking in the Bookings View.

[TODO: Add a screenshot highlighting the **Update Interest Automatically** checkbox.]

When enabled:

- Any existing system-generated interest booking for the selected shareholder and year is updated with the newly calculated amount.
- If no such booking exists, a new interest booking is created.
- The generated booking is dated at the end of December of the selected year.

When disabled, the interest calculation is displayed but the corresponding interest booking is not automatically created or updated.

## Interest Calculation Table

The calculation table displays the result broken down by month.

[TODO: Add a screenshot of the interest calculation table.]

The table includes the following information:

| Column           | Description                                          |
|------------------|------------------------------------------------------|
| Month            | The month covered by the row                         |
| Transactions     | The total value of transactions for the month        |
| Transaction type | The type of the transaction total                    |
| Balance          | The balance at the end of the month                  |
| Balance type     | The type of the balance transaction                  |
| Days             | The number of days used for the interest calculation |
| Interest amount  | The interest calculated for the month                |

If no interest-related bookings exist for the selected shareholder and year, the table remains empty.

## Locking the Calculation

The selected shareholder and year can be locked using the lock control in the page header. Clicking on it will open a dialog asking for confirmation before locking this year for the shareholder.

[TODO: Add a screenshot highlighting the lock control.]

When the calculation is locked:

- The interest rate field becomes read-only.
- The **Update Interest Automatically** checkbox is disabled.
- The calculation cannot be changed through the page controls.

Unlock the shareholder for this year to edit the interest rate or change the automatic update setting.

[TODO: Add a screenshot showing the page in its locked state.]

## Exporting the Calculation

The calculation can be exported as PDF using the export action in the page header.

[TODO: Add a screenshot highlighting the export button]

# Export

TODO

# Backup

TODO

# Settings

TODO