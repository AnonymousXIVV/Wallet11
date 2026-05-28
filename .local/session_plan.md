# Objective
Add bulk actions, delete buttons, CSV imports, bulk suspend/activate to all admin pages.

# Tasks

### T001: PHP routes — signup/deposit/withdrawal delete + cascade fix
- New: signup_request_delete.php, deposit_request_delete.php, withdrawal_delete.php
- Update: lead_delete.php permanent section to also DELETE FROM signup_requests
- Register new routes in api/public/index.php

### T002: adminApi.js — add delete API functions
- deleteSignupRequestApi, deleteDepositRequestApi, deleteWithdrawalApi

### T003: Leads — bulk suspend/activate (SuperAdminPanel + UserManagement)
- Add handleBulkSuspend / handleBulkActivate using updateLeadApi({status})
- Add buttons to both bulk action bars

### T004: Transactions.jsx — checkboxes + bulk delete on ledger tab
- selectedTxnIds state, select-all, bulk delete bar

### T005: SignupRequests.jsx — delete per row + checkboxes + bulk delete
- Add Delete button per row
- Add selectedIds state + bulk delete bar

### T006: DepositRequests.jsx — delete per row + checkboxes + bulk delete
- Add Delete button per row
- Add selectedIds state + bulk delete bar

### T007: WithdrawalQueue.jsx — delete per row + checkboxes + bulk delete
- Similar to T006

### T008: KycReview.jsx — checkboxes + bulk approve
- Add checkbox state + bulk approve/reject bar

### T009: CryptoAddresses.jsx — checkboxes + bulk delete/revoke
- Check if CSV import UI already exists, add if not

### T010: CSV import UI — leads (UserManagement + SuperAdminPanel)
- File input that parses CSV and calls importLeadsApi

### T011: CSV import UI — crypto addresses
- File input that parses CSV and calls bulkImportCryptoAddresses

### T012: Build + ZIP
- npm run build, copy to hostinger-deploy, rebuild ZIP
