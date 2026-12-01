CHAROEN ENTERPRISES DAIRY MANAGEMENT SYSTEM — VERSION 8
COMPLETE DEPARTMENT DATA MIGRATION

WHAT IS INCLUDED
- Secure individual username/password accounts; passwords are stored as salted scrypt hashes.
- Owner-only creation of Owner and Farm Manager accounts. HR and management can create ordinary department accounts.
- Server-side role authorization for every data API; hiding a page in the browser is not treated as security.
- Separate protected server data sections for Milking & Herd, Supplies & Dispatch, Finance, Production Reports and Feed/Vet.
- Milking staff can read and update milking/herd records. Vet can read those records but cannot submit milking entries.
- Supplies staff can update invoice/delivery/receipt data. Finance staff can update daily costs and read reports. HR can manage staff accounts.
- Owner and Farm Manager can read and update all farm sections. Owner alone can import legacy data and create leadership accounts.
- HR employee registry now uses the same server-side user accounts and assigned roles; disabling an account blocks future sign-ins and invalidates active sessions.
- Password reset invalidates the employee's existing sessions.
- Audit log records sign-ins, sign-outs, account creation, password resets, account status changes, section updates, full-state updates and legacy imports.
- Login throttling after repeated failed attempts; HttpOnly, SameSite session cookies; 8-hour sessions.

INSTALL / START
Requirements: Node.js 18 or later.
1. Extract this ZIP on the computer/server that will host the application.
2. Open a terminal in the charoen-secure-app folder.
3. Set a strong Owner password before first start:
   Linux/macOS: OWNER_USERNAME=owner OWNER_PASSWORD='Use-A-Long-Unique-Password!' npm start
   Windows PowerShell: $env:OWNER_USERNAME='owner'; $env:OWNER_PASSWORD='Use-A-Long-Unique-Password!'; npm start
4. Open http://localhost:3000 in a browser on the same computer.
5. If OWNER_PASSWORD is omitted on first run, a random one-time password is printed in the server terminal. Save it immediately.

MIGRATE EXISTING VERSION 6 RECORDS
1. Open charoen-enterprises-dairy-system-v6-migration-export.html in the same browser/profile where you used Version 6 and where its records are saved.
2. Click “Export for Secure Version 8”. Save the downloaded JSON file.
3. Sign in to Version 8 as Owner.
4. Open HR & Access Control, choose the exported JSON file under Legacy data migration, then click Import legacy records.
5. Confirm the import. It replaces the current farm records, so back up data.json first if the new server already contains records.

DATA STORAGE AND BACKUPS
- The app stores users, farm data and audit records in data.json beside server.js. The server attempts to restrict this file to owner read/write permissions.
- Stop the server before manually copying data.json for a consistent backup. Keep backups encrypted and access-restricted.
- This package uses Node's built-in file storage rather than a transactional database. For multiple simultaneous operators or business-critical production, move the JSON stores to PostgreSQL or another managed database with automated backups and tested restore procedures.

DEPLOYMENT SECURITY
- Do not expose the Node server directly to the public internet over plain HTTP.
- Use a managed host or private network, HTTPS reverse proxy, firewall, strong unique passwords, restricted operating-system access, encrypted backups, monitoring and a tested recovery plan.
- Set secure cookie handling at the HTTPS reverse proxy and configure the deployment so the application only receives trusted traffic from that proxy.
- This is a fully wired server-backed application prototype, but it has not undergone an independent penetration test or formal compliance/security audit. Complete the deployment hardening and database migration before using it for regulated or high-value operations.

NOTES
- Department permissions are enforced by the server APIs, not just by the navigation display.
- The Feed & Vet page currently contains informational stock/alert panels rather than editable inventory transaction forms. Its API boundary is protected, but a full stock ledger, stock movement workflow and vet treatment record module would be a separate feature expansion.
