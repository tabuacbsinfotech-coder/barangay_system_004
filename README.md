# Barangay Information System: UI Prototype

**Group members:**

1. Baduria, Gabriel Isaac Q
2. Balibalita, Jahren Dayne F.
3. Pescasio, Rychellie G.
4. Tabuac, Ronel U
5. Vinson, Reizle Mae U.

**Section:** \[Your section\]

**Course / Activity:** \[Course code and activity title\]

A web-based UI prototype of a barangay system, built with plain HTML, CSS and JavaScript. It shows how **residents** and **barangay staff** would use the system. Use fictional data only. Everything is saved in the browser only (no server or database).

## How to open

- **Easiest:** download or clone this repository and double-click `index.html`.
- **VS Code:** open the folder, right-click `index.html`, then choose *Open with Live Server*.
- **Hosted preview (optional):** \[paste your GitHub Pages link here\]

## Files

Keep all files in the same folder.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure |
| `styles.css` | Look and layout |
| `app.js` | Logic: accounts, roles, validation, add/edit/delete, certificate issuing |
| `config.js` | Menus, pages, table columns, forms, dropdown lists, certificate text |
| `sample.js` | Fictional sample data used by the *Load sample data* button |

## Quick demo

1. Open the app and select **Load sample data** on the sign-in screen.
2. Sign in with these fictional accounts:

| Role | Email | Password |
| --- | --- | --- |
| Staff (administrator) | `admin@example.com` | `secret1` |
| Resident | `juan@example.com` | `pass123` |
| Resident (waiting for verification) | `maria@example.com` | `pass123` |

3. **Main user flow (certificate request):**
   1. Sign in as Juan, then open **New request**.
   2. Fill in the form and submit (**Request form**).
   3. See the reference number (**Confirmation**).
   4. Select **Track status** (**Status** timeline).
   5. Sign out, sign in as the administrator, open **Request processing**, and select **Advance** to move the request forward. Approval issues a certificate with a control number.
   6. Sign in as Juan again to see the new status and view the certificate.

## Requirement-to-screen checklist

Replace the requirement names so they match the proposal exactly.

| # | Functional requirement | Screen / section | Page |
| --- | --- | --- | --- |
| FR1 | User login and roles | Sign in, menus change by role | Sign in |
| FR2 | Resident sign-up and account verification | Create account form, staff verification list | Create account, Account verification |
| FR3 | Dashboard and summary | Live counts and items waiting for action | Dashboard |
| FR4 | Resident records | Table with add, edit, delete and profile dialog | Residents |
| FR5 | Household management | Residents grouped by household number | Households |
| FR6 | Online certificate request | Request form and confirmation | New request |
| FR7 | Request tracking by residents | My requests list and status timeline | My requests, Track status |
| FR8 | Request processing and certificate issuing | Advance, reject with reason, view certificate | Request processing |
| FR9 | Blotter and complaint recording | Table with add, edit status, delete | Blotter |
| FR10 | Business permits | Table with add, edit, delete | Business permits |
| FR11 | Announcements | Feed with post, edit, delete | Announcements |
| FR12 | Officials directory | Cards with add, edit, delete | Officials |
| FR13 | Reports | Charts from the records | Reports |
| FR14 | System settings | Barangay name, certificate signatory, erase data | Settings |
| FR15 | Search | Search box above each table | All tables |

## Notes

- This is a prototype. Passwords are hashed in the browser for demonstration only and this is not production security.
- Each browser keeps its own data. Use **Settings, Erase all data** to reset.
