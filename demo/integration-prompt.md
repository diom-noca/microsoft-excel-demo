# Build with Microsoft Excel

Prepare a test `.xlsx` workbook with a `Vendor Intake` sheet and columns `Request ID`, `Company`, `Owner`, and `Status`. Use the workbook input on the Microsoft Excel connector; no live workbook is needed.

```text
Build a Noca flow named Vendor Review Export. Start on a manual form submission with a test Excel workbook, a request ID, and a new status. Use the Microsoft Excel connector to load the workbook and find the matching request on the Vendor Intake sheet. If there is exactly one match, change its Status and return the processed workbook as a new .xlsx download. Leave the original file and all other rows unchanged. If the sheet or columns are missing, or the request ID matches zero or multiple rows, report the issue and do not return a modified workbook. Test with three fictional rows and verify only the selected status changes.
```
