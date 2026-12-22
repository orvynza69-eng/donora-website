# DONORA — Complete Blood Donation Platform (Bangladesh)

**Give Today. Hope Tomorrow.**

A mobile-first, bilingual (Bangla default / English), privacy-first voluntary blood donation platform built with React, TypeScript, Tailwind CSS, Firebase Authentication (Google Sign-In only), Cloud Firestore, Firebase Storage, and Firebase Cloud Functions.

---

## Project Structure

- `src/components/` — Reusable UI components (`BrandLogo`, `DonorCard`, `ReportModal`, `ErrorBoundary`)
- `src/pages/` — `HomePage`, `FindDonorPage`, `EmergencyRequestsPage`, `CampsPage`, `StaticPages` (About/Contact/Privacy/Terms), `LoginPage`, `DonorRegistrationPage`, `DonorDashboardPage`, `AdminPanelPage`
- `src/layouts/` — `AppLayout` (responsive 3-zone header, mobile drawer, language/theme toggles, footer)
- `src/contexts/` — `AppContext` (auth, roles, language, theme, toast notifications, confirmation dialogs)
- `src/services/` — `firestoreService.ts` (bounded queries, RBAC-aware writes, batched audit logs, Storage uploads)
- `src/firebase/` — `config.ts` (Firebase Auth, Firestore with explicit database ID, Storage, Functions, optional App Check)
- `src/i18n/` — Centralized Bangla (`bn.ts`) and English (`en.ts`) translation dictionaries
- `src/utils/` — Pure eligibility, validation, sorting (`eligibility.ts` + `eligibility.test.ts`), and downloadable PNG Donor Card generator (`donorCard.ts`)
- `functions/src/index.ts` — All 20 Firebase Cloud Functions with App Check and server-side RBAC
- `firestore.rules`, `firebase/storage.rules`, `firebase/firestore.indexes.json` — Hardened security rules and composite indexes

## Official Brand Logo Note

Place your uploaded official DONORA logo file at `/src/assets/images/donora_logo_mark_1797872581164.jpg` (or update `DONORA_LOGO_URL` in `src/utils/donorCard.ts` and the favicon link in `index.html`).

## Setup & Deployment Checklist

1. **Firebase Project**:
   - Enable **Google Sign-In** in Firebase Authentication (disable email/password & anonymous).
   - Add your deployed domain to **Authentication → Settings → Authorized domains**.
   - Ensure `firebase-applet-config.json` contains your project's real values (already provisioned in AI Studio).
2. **Firestore Database & Indexes**:
   - Deploy rules: `firebase deploy --only firestore:rules`
   - Deploy indexes: `firebase deploy --only firestore:indexes`
3. **Firebase Storage**:
   - Deploy rules: `firebase deploy --only storage`
4. **Cloud Functions (Blaze plan)**:
   - `cd functions && npm install && npm run build`
   - `firebase deploy --only functions`
5. **Firebase App Check**:
   - Register your web app with reCAPTCHA v3 in the Firebase Console and set `recaptchaSiteKey` in `firebase-applet-config.json`.
6. **Official Super Admin**:
   - Only the verified Google account `amirhamjaalikofficial@gmail.com` (`email_verified == true`) receives `super_admin` privileges.
   - Assistant admins can only be promoted or demoted by the super admin inside the **Admin Management** tab.
7. **Hosting Deployment**:
   - `npm run build`
   - `firebase deploy --only hosting`

## Security Testing Checklist (Firebase Emulator Suite)

Test each case as **Visitor**, **Normal Donor**, **Assistant Admin**, and **Super Admin**:

- [ ] Visitor cannot read `private/{uid}` or `contacts/{uid}`.
- [ ] Donor cannot write to `roles/{uid}` or promote themselves.
- [ ] Donor cannot change `isVerified`, `badges`, `status`, `totalDonations`, or `eligibleAfterDays`.
- [ ] Donor cannot read another donor's `private/{uid}`.
- [ ] Donor cannot upload ID files > 5 MB or non-JPG/PNG/PDF types.
- [ ] Donor cannot upload profile photos > 2 MB or non-image types.
- [ ] Assistant admin cannot create/remove admins or change their own role.
- [ ] Assistant admin cannot permanently block/delete users or change `bloodGroup` / ID fields.
- [ ] Assistant admin cannot modify `settings/site` or export donor databases.
- [ ] Assistant admin can read only their own `auditLogs`, while Super Admin reads all.
- [ ] No user (including Super Admin) can update or delete `auditLogs/{logId}`.
- [ ] Every admin mutation commits an accompanying audit log entry.
- [ ] Public users cannot access `verification/{uid}/...` files in Firebase Storage.
- [ ] Unverified `amirhamjaalikofficial@gmail.com` token (`email_verified: false`) is denied admin privileges.
