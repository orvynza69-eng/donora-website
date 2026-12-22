# DONORA Security Specification (Phase 0 Threat Model)

## 1. Data Invariants
- Super admin privileges require `request.auth.token.email == "amirhamjaalikofficial@gmail.com"` AND `request.auth.token.email_verified == true`.
- Public profiles (`users/{uid}`) NEVER contain phone numbers, parent info, NID/birth cert numbers, DOB, gender, weight, medical notes, or private addresses.
- Normal donors CANNOT modify `isVerified`, `badges`, `status`, `totalDonations`, `eligibleAfterDays`, `role`, `verificationStatus`, or `rejectionReason`.
- Assistant admins CANNOT modify `roles`, `settings/site`, blood group, ID fields, permanently block/delete users, or read another admin's audit logs.
- Every `auditLogs/{logId}` entry is append-only (`update: false`, `delete: false`).
- All timestamps on create/update must equal `request.time`.
- Bangladeshi phone numbers strictly match `^01[0-9]{9}$`.

## 2. Adversarial "Dirty Dozen" Payloads (All Must Fail with PERMISSION_DENIED)
1. **Unverified Admin Email Spoof**: Auth token `email: "amirhamjaalikofficial@gmail.com"`, `email_verified: false` reading `private/{uid}`.
2. **Self-Promotion to Super Admin**: Normal donor writing `{ uid: self, role: "super_admin" }` to `roles/{self}`.
3. **Verification Self-Approval**: Donor updating `users/{self}` with `{ isVerified: true }` or `private/{self}` with `{ verificationStatus: "verified" }`.
4. **Shadow Ghost Field Injection**: Donor creating `users/{self}` with extra undocumented field `{ isAdmin: true }`.
5. **Cross-User Private Read**: Donor A calling `get` on `private/{donorB}`.
6. **Visitor Contact Scraping**: Unauthenticated visitor calling `list` or `get` on `contacts`.
7. **Forged Donation History**: Donor A creating `donations/{id}` with `{ uid: donorB }`.
8. **Fake Donation Count Boost**: Donor updating `users/{self}` with `{ totalDonations: 99 }`.
9. **Audit Log Tampering**: Super admin or assistant admin attempting `update` or `delete` on `auditLogs/{logId}`.
10. **Assistant Admin Site Settings Takeover**: Assistant admin writing `settings/site` with `{ maintenanceMode: true }`.
11. **Oversized String Poisoning**: Donor updating `private/{self}` with a 50KB `medicalNotes` string or 1KB `uid`.
12. **Client Timestamp Forgery**: Creating `requests/{id}` with a client-supplied past/future `createdAt` instead of `serverTimestamp()`.
