[x] 1. Install the required packages
[x] 2. Restart the workflow to see if the project is working
[x] 3. Verify the project is working using the feedback tool
[x] 4. Inform user the import is completed and they can start building, mark the import as completed using the complete_project_import tool
[x] 5. Build production-ready Hostinger deployment package (chainiq-hostinger.zip)
      - Fixed critical Bootstrap path bug in api/index.php (was causing 500 errors on login)
      - Removed erroneous nested Routes/Routes directory from hostinger-deploy
      - Synced 5 missing admin route files into hostinger-deploy
      - Seeded database: 100 users, 30 admins, 834 txns, 270 KYC docs, 64 cards, 396 messages, 343 notifications
      - Built fresh React frontend and synced into deploy package
      - Copied seeded SQLite DB + JWT secret + market cache into deploy package
      - Created chainiq-hostinger.zip (5.0 MB, 298 files, all checks passed)
