# Getwell Operations Hub

Responsive internal clinic operations tracker built with HTML/CSS/JavaScript, GitHub Pages, Google Apps Script and Google Sheets.

## Included

- Responsive dashboard for desktop, iMac, Android and iPhone
- Monthly calendar with due-date / reported-date modes
- KPI cards and needs-attention panel
- Create, edit, view and follow up records
- Status, priority, assignee and due-date tracking
- Activity and edit history (previous/current record snapshots are stored in the Activity_Log sheet)
- Daily outstanding report preview, PNG download and native device sharing where supported
- Settings page for Apps Script URL and member-name selection

## Important access and privacy note

The requested member-name selection is **not authentication**. It only attributes a change to the selected name. Anyone who can access the deployed web app endpoint may be able to read or modify the spreadsheet-backed records. Do not store patient names, IC numbers, phone numbers, diagnoses, clinical notes, passwords, or other sensitive personal/medical data in this version. Use non-identifying operational references only. Before using this with confidential information, add real user authentication, server-side role checks and restricted access.

The Apps Script endpoint uses JSONP GET requests so the GitHub Pages frontend can read responses across origins. This is a practical starter architecture, not a hardened API. Keep record descriptions short; browser URL limits apply to encoded requests. File attachments are currently stored as URLs only; this project does not upload files to Drive.

## 1. Create the Google Sheets database

1. Create a new blank Google Sheet named **Getwell Operations Hub Database**.
2. Open **Extensions → Apps Script**.
3. Replace the editor contents with the complete contents of `Code.gs` from this project.
4. Save the Apps Script project.
5. From the function selector, choose `setupGetwellOperationsHub` and click **Run**.
6. Approve the requested Google Sheets permissions.
7. Return to the spreadsheet. The setup function creates these tabs:
   - `Records`
   - `Activity_Log`
   - `Staff_Directory`
   - `Categories`
   - `Settings`
   - `Daily_Reports`
8. Open `Staff_Directory` and replace the sample member with the actual clinic member names. Columns are `Member_Name`, `Role`, `Active`. Use `TRUE` for active members and `FALSE` for inactive members. Add one member per row.

The Apps Script is bound to the spreadsheet, so `getActiveSpreadsheet()` will locate it. If you later convert to a standalone Apps Script project, set `CONFIG.SPREADSHEET_ID` to the spreadsheet ID.

## 2. Deploy Google Apps Script

1. In Apps Script, click **Deploy → New deployment**.
2. Select type **Web app**.
3. Description: `Getwell Operations Hub API`.
4. Execute as: **Me**.
5. Who has access: choose the narrowest option that works for your intended staff. The simple member-name selector does not verify identity. If you choose broad/public access, anyone who obtains the URL may access the data.
6. Click **Deploy**, authorise if prompted, and copy the Web App URL ending in `/exec`.
7. Do not use the `/dev` test URL for the live GitHub Pages application.

Whenever you change `Code.gs`, create a new version via **Deploy → Manage deployments → Edit → New version → Deploy**.

## 3. Publish on GitHub Pages

1. Create a GitHub repository named `getwell-operations-hub`.
2. Upload `index.html`, `styles.css`, `app.js` and `README.md` to the repository root. Keep filenames exactly as provided.
3. Open repository **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Expected URL: `https://YOUR-GITHUB-USERNAME.github.io/getwell-operations-hub/`.

## 4. Connect the web app

1. Open the GitHub Pages website on a device.
2. Open **Settings** in the sidebar.
3. Paste the deployed Apps Script `/exec` URL into **Google Apps Script connection**.
4. Enter/select the member name.
5. Click **Save settings & connect**.
6. Confirm the connection indicator says Connected and records load.
7. Repeat on each device. The URL and selected member are saved locally in that browser/device.

## 5. Daily use

- Select your member name in the top bar.
- Click **Create new record** to log a complaint, issue, task, purchase request or payment obligation.
- Assign a responsible person and a due date where possible.
- Use the calendar to inspect records by due date or reported date.
- Open a record to review details, edit it, or add a follow-up.
- The app flags records whose due date has passed and records with no action for 48+ hours. The attention section also includes unassigned matters (the age calculation is based on original report time).
- Open Reports to generate, download or share the daily outstanding PNG summary.

## Data model

`Records` stores the current record state. `Activity_Log` stores append-only create/edit/follow-up events, including before/after JSON snapshots for edits. The frontend never overwrites original `Reported_At` during edits.

## Current implementation notes / next hardening steps

- Member-name selection is attribution only; implement authenticated accounts before relying on individual accountability.
- Add server-side role permissions before allowing doctors/staff to have different editing rights.
- Add a Drive upload flow if attachments need to be uploaded instead of linking to an existing file.
- Consider a scheduled Apps Script trigger for email reminders if proactive notifications are required. The current app displays reminders when opened/synced.
- Test the Apps Script JSONP endpoint and sharing support on the clinic's actual Google account and target devices before operational rollout.

## Staff KPI module (added)

The application now includes Staff KPI & Performance in the sidebar.

### New Google Sheets tabs
- `Task_Master` — each staff member's assigned routine duties and points per completion.
- `Staff_Task_Submissions` — evidence image reference, server timestamp, remarks and soft-delete fields.
- `KPI_Adjustments` — doctor/admin manual point adjustments with reason and timestamp.
- `KPI_Audit_Log` — append-only audit events for KPI submissions, edits, deletions, assignments and adjustments.
- `KPI_Approvals` — special task / issue contribution approval queue.

Run `setupGetwellOperationsHub()` again after updating `Code.gs`; it creates missing tabs and preserves existing data.

### Configure the shared KPI management password
In the Apps Script editor, run this once, replacing the example with a strong password of at least 12 characters:

```javascript
setKpiSharedPassword('REPLACE-WITH-A-LONG-UNIQUE-PASSWORD');
```

Do not put the password in the frontend source, spreadsheet cells or GitHub repository. This is a shared credential, so it cannot identify which doctor/admin used it; the selected member name is recorded as the actor. Individual credentials are safer and provide stronger attribution.

### Image evidence
KPI images are uploaded to a private Google Drive folder created automatically by the backend. The folder ID is stored in Apps Script Properties. Images are limited to JPG, PNG or WebP and 5 MB. Google Drive file URLs are stored in `Staff_Task_Submissions`.

### KPI rules in this version
- Routine submissions receive the task's configured points automatically.
- Staff can edit their own image and remarks; server submission timestamp is immutable.
- Staff can soft-delete their own accidental submission; it is excluded from totals but retained in the sheet and audit log.
- Doctors/admins can assign tasks and make reasoned positive/negative adjustments after entering the shared password.
- `KPI_Approvals` stores special contribution requests for review. The approval workflow can be extended with a dedicated staff submission form and approval UI.

### Important deployment and privacy limitations
The existing frontend uses JSONP GET requests to communicate with Apps Script for compatibility with GitHub Pages. This is suitable for a controlled prototype but is not appropriate for transmitting a shared password or sensitive patient data in production because GET parameters may appear in browser history, logs or monitoring. Before production use, move privileged KPI actions to a POST-based authenticated API, add per-user doctor/admin credentials, restrict Drive file access, and test the web app deployment permissions. Member-name selection is attribution only, not authentication.


## Daily Clinic Checklist (added)

The Daily Checklist tab contains separate Morning Shift and Night Shift lists. Morning defaults include sweeping/mopping, waiting area, patient and staff toilets, rooms, sink, doctor desk restocking (needles/alcohol swabs), appointment list sharing, appointment reminders, checking Operations & Issues, and following up unresolved matters. Night duties start empty and can be configured later.

Staff can tick items from mobile. Tick state is intentionally temporary and is not stored in Google Sheets; it resets when the page is refreshed/reopened. Checklist definitions are shared through the `Settings` sheet keys `Checklist_Morning` and `Checklist_Night`. Management edits lists in Settings and saves them using the same doctor/admin KPI password. Run `setupGetwellOperationsHub()` after updating `Code.gs` (it will preserve existing non-empty tabs), then redeploy the Apps Script Web App.

**Configuration note:** The current shared password is the same KPI management password configured with `setKpiSharedPassword()`. Because the app's current frontend transport uses JSONP GET, this is a development-stage access gate, not suitable for production-grade secret handling. Do not use it to protect confidential clinical or staff data until the backend is moved to authenticated POST requests and role-based identity verification.
