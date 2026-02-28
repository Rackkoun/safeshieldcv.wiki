# SSCV Frontend

To run the SSCV frontend system, execute the following command from the root of the cloned repository:

``` shell
python frontend/run.py
```

If you start the frontend before the backend, an information message will appear in the UI: `Backend offline`.

See [Troubleshouting](Troubleshouting.md) for instructions on resolving this.

![backend offline on start](./sscv_docs_images/sscv_app_dashboard_no_backend_onstart.png)


## 1. UI component

The SSCV dashboard consists of three main sections:

- Detection Panel (top-left)
- Incident Visualization Panel (bottom-left)
- PPE Violation Control Panel (right side)

## 2. Detection Panel

Click `Start Camera` to allow SSCV to access the connected camera stream.


![ppe violation detected](./sscv_docs_images/sscv_app_dashboard_missing_ppe_detection.png)

To stop detection, click `Stop Camera`.

This button becomes enabled only after the camera has started.


## 3. The PPE Violation Control Panel

The top section displays real-time information about detected missing PPE items and captures screenshots as evidence for reports.

The bottom section allows users to generate human-readable reports for supervisors.

The bottom part of this panel help the user to generated human readable report to send to supervisors.

### 3.1. Generating a Report

Click `Generate Report` to create a report. Detection does not need to be active, but at least one missing PPE item must be present (see image above).

Report generation may take a few seconds. A progress bar will appear while the request is processed.

![generate report 01](./sscv_docs_images/sscv_app_dashboard_report_generation_01.png)


Once generation is complete, a preview of the email content appears in the UI. The report includes:

- Date and time of the violation

- Location

- Missing equipment

- Attached evidence image

### 3.2. Sending The Report

When the preview is available, the `Send Report` button becomes enabled.

![ppe violation detected](./sscv_docs_images/sscv_app_dashboard_report_generation_02.png)

Click the button to send the report to supervisors. You can add multiple recipients in the `To:` field (comma-separated).


## 4. The Incident Visualization Panel

![ppe violation detected](./sscv_docs_images/sscv_app_dashboard_report_sent_01.png)

After sending a report:

- The incident is saved to the local database.

- The daily incidents chart (left) updates.

- The incident table (right) shows the status of the current report.

Initially, the email status appears as False (❌) until the message is successfully delivered.

Once all recipients receive the email, the status changes to True (✅).

![ppe violation detected](./sscv_docs_images/sscv_app_dashboard_report_sent_02.png)

![ppe violation detected](./sscv_docs_images/sscv_app_dashboard_report_sent_03.png)