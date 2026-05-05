# TASKS — Pluto HRMS

Format: `[ ] PRIORITY | CATEGORY | Description | File`

Priority levels: **P0** (blocking), **P1** (core feature), **P2** (extended), **P3** (polish)

---

## Target Folder Structure

```
src/
├── app/
│   ├── (auth)/
│   │   ├── _layout.tsx
│   │   ├── login.tsx
│   │   └── forgot-password.tsx
│   ├── (app)/
│   │   ├── _layout.tsx              # auth guard + tab navigator
│   │   ├── dashboard/
│   │   │   └── index.tsx
│   │   ├── employees/
│   │   │   ├── index.tsx
│   │   │   ├── create.tsx
│   │   │   └── [id]/
│   │   │       ├── index.tsx
│   │   │       └── edit.tsx
│   │   ├── attendance/
│   │   │   ├── index.tsx
│   │   │   └── history.tsx
│   │   ├── leave/
│   │   │   ├── index.tsx
│   │   │   ├── apply.tsx
│   │   │   ├── balance.tsx
│   │   │   └── [id].tsx
│   │   ├── payroll/
│   │   │   ├── index.tsx
│   │   │   ├── structure.tsx
│   │   │   └── [id].tsx
│   │   ├── recruitment/
│   │   │   ├── index.tsx
│   │   │   ├── create.tsx
│   │   │   └── [jobId]/
│   │   │       ├── applicants.tsx
│   │   │       └── applicants/[id].tsx
│   │   ├── performance/
│   │   │   ├── goals.tsx
│   │   │   └── review.tsx
│   │   └── settings/
│   │       └── index.tsx
│   └── _layout.tsx                  # root layout
├── components/
│   ├── Avatar.tsx
│   ├── Button.tsx
│   ├── Card.tsx
│   ├── EmptyState.tsx
│   ├── Input.tsx
│   ├── Skeleton.tsx
│   └── StatusBadge.tsx
├── hooks/
│   ├── useAuth.ts
│   ├── useEmployee.ts
│   ├── useNotifications.ts
│   ├── usePermission.ts
│   └── useTenant.ts
├── services/
│   ├── api.ts                       # axios instance + interceptors
│   ├── auth.service.ts
│   ├── attendance.service.ts
│   ├── employee.service.ts
│   ├── leave.service.ts
│   ├── notifications.service.ts
│   ├── payroll.service.ts
│   ├── performance.service.ts
│   └── recruitment.service.ts
├── store/
│   ├── auth.store.ts
│   └── employee.store.ts
├── utils/
│   ├── formatters.ts
│   ├── offlineQueue.ts
│   ├── tokenStorage.ts
│   └── validators.ts
└── constants/
    ├── attendance.ts
    ├── leaveTypes.ts
    └── roles.ts
```

---

## Tasks

### Foundation & Setup

- [ ] P0 | Setup | Create src/ directory tree matching the target structure above | src/
- [ ] P0 | Setup | Install dependencies: axios, zustand, @react-native-async-storage/async-storage, expo-secure-store, expo-notifications, expo-image-picker, react-native-pdf | package.json
- [ ] P0 | Setup | Add .env.example with EXPO_PUBLIC_API_URL and EXPO_PUBLIC_TENANT_ID | .env.example
- [ ] P0 | Setup | Configure tsconfig paths: @/src/* alias | tsconfig.json

### Multi-Tenancy

- [ ] P0 | Multi-Tenancy | Create Axios instance; request interceptor injects X-Tenant-ID from SecureStore; response interceptor handles 401 silent refresh | src/services/api.ts
- [ ] P0 | Multi-Tenancy | useTenant hook — read/write active tenant, flush store on switch | src/hooks/useTenant.ts

### Authentication

- [ ] P0 | Auth | JWT auth service: login(), logout(), refreshToken(), getCurrentUser() | src/services/auth.service.ts
- [ ] P0 | Auth | Token storage helpers wrapping expo-secure-store | src/utils/tokenStorage.ts
- [ ] P0 | Auth | Zustand auth store: user, accessToken, role, tenantId, isAuthenticated | src/store/auth.store.ts
- [ ] P0 | Auth | useAuth hook exposing store actions and state | src/hooks/useAuth.ts
- [ ] P0 | Auth | Root layout: redirect to (auth)/login when not authenticated | src/app/_layout.tsx
- [ ] P0 | Auth | Auth layout (unauthenticated stack) | src/app/(auth)/_layout.tsx
- [ ] P0 | Auth | Login screen: email/password form, error states, tenant slug field | src/app/(auth)/login.tsx
- [ ] P0 | Auth | Forgot-password screen: email input, submit to API | src/app/(auth)/forgot-password.tsx
- [ ] P0 | Auth | Protected app layout: verify token on mount, set up tab navigator | src/app/(app)/_layout.tsx

### RBAC

- [ ] P0 | RBAC | Role and permission constants (SUPER_ADMIN, HR_MANAGER, EMPLOYEE) | src/constants/roles.ts
- [ ] P0 | RBAC | usePermission(permission) hook — returns boolean, gates UI and routes | src/hooks/usePermission.ts

### Shared Components

- [ ] P1 | Components | Button — variants (primary, secondary, danger), loading state | src/components/Button.tsx
- [ ] P1 | Components | Input — label, error message, secure text, multiline | src/components/Input.tsx
- [ ] P1 | Components | Avatar — image with fallback initials, size variants | src/components/Avatar.tsx
- [ ] P1 | Components | StatusBadge — color-coded pill for leave/attendance/recruitment status | src/components/StatusBadge.tsx
- [ ] P1 | Components | Card — shadow container with optional press handler | src/components/Card.tsx
- [ ] P1 | Components | EmptyState — icon + title + optional CTA button | src/components/EmptyState.tsx
- [ ] P1 | Components | Skeleton — animated placeholder for loading lists | src/components/Skeleton.tsx

### Utilities

- [ ] P1 | Utils | Date/time formatters: formatDate, formatTime, formatRelative, formatDuration | src/utils/formatters.ts
- [ ] P1 | Utils | Validators: email, phone, required, passwordStrength | src/utils/validators.ts
- [ ] P1 | Utils | Offline queue: enqueue(event), flushQueue(), listenForConnectivity() using AsyncStorage | src/utils/offlineQueue.ts

### Dashboard

- [ ] P1 | Dashboard | Dashboard screen: today's attendance status, leave balance summary, quick-action buttons, recent activity feed | src/app/(app)/dashboard/index.tsx

### Employee Directory

- [ ] P1 | Employees | Employee service: list(filters), getById(id), create(data), update(id, data), delete(id), uploadPhoto(id, file) | src/services/employee.service.ts
- [ ] P1 | Employees | Zustand employee store: list, selected, pagination, filters | src/store/employee.store.ts
- [ ] P1 | Employees | useEmployee hook wrapping service calls with loading/error state | src/hooks/useEmployee.ts
- [ ] P1 | Employees | Employee list screen: search bar, department filter, paginated FlatList | src/app/(app)/employees/index.tsx
- [ ] P1 | Employees | Employee detail screen: profile photo, personal info, role, department, contact | src/app/(app)/employees/[id]/index.tsx
- [ ] P1 | Employees | Create employee screen (HR Manager + Super Admin only) | src/app/(app)/employees/create.tsx
- [ ] P1 | Employees | Edit employee screen: pre-filled form, photo picker, save | src/app/(app)/employees/[id]/edit.tsx
- [ ] P1 | Employees | Profile photo upload using expo-image-picker + multipart/form-data | src/services/employee.service.ts

### Attendance

- [ ] P1 | Attendance | Attendance status constants and shift types | src/constants/attendance.ts
- [ ] P1 | Attendance | Attendance service: clockIn(location), clockOut(location), getHistory(filters) | src/services/attendance.service.ts
- [ ] P1 | Attendance | Clock in/out screen: current time display, GPS capture via expo-location, offline fallback to queue | src/app/(app)/attendance/index.tsx
- [ ] P1 | Attendance | Attendance history screen: calendar view + list of daily records | src/app/(app)/attendance/history.tsx
- [ ] P1 | Attendance | Offline queue integration: store clock events in AsyncStorage when offline, flush on reconnect | src/utils/offlineQueue.ts

### Leave Management

- [ ] P1 | Leave | Leave type and status constants (ANNUAL, SICK, CASUAL; PENDING, APPROVED, REJECTED) | src/constants/leaveTypes.ts
- [ ] P1 | Leave | Leave service: apply(data), getMyLeaves(), getTeamLeaves(), approve(id), reject(id, reason), getBalance() | src/services/leave.service.ts
- [ ] P1 | Leave | Leave list screen: tabs for My Requests and Team Approvals (HR Manager) | src/app/(app)/leave/index.tsx
- [ ] P1 | Leave | Apply leave screen: type picker, date range, reason, half-day option | src/app/(app)/leave/apply.tsx
- [ ] P1 | Leave | Leave detail screen: full info + approve/reject actions for managers | src/app/(app)/leave/[id].tsx
- [ ] P1 | Leave | Leave balance screen: per-type balance cards | src/app/(app)/leave/balance.tsx

### Payroll

- [ ] P2 | Payroll | Payroll service: getSalaryStructures(), getPayslips(employeeId), generatePayslip(month), exportPDF(id) | src/services/payroll.service.ts
- [ ] P2 | Payroll | Payslip list screen: month selector, list of payslips with download button | src/app/(app)/payroll/index.tsx
- [ ] P2 | Payroll | Payslip detail screen: earnings/deductions breakdown, net pay, download PDF | src/app/(app)/payroll/[id].tsx
- [ ] P2 | Payroll | Salary structure screen (HR Manager): base, allowances, deductions per grade | src/app/(app)/payroll/structure.tsx
- [ ] P2 | Payroll | PDF export: use react-native-pdf or share via expo-sharing | src/services/payroll.service.ts

### Recruitment

- [ ] P2 | Recruitment | Recruitment service: getJobs(), createJob(data), updateJob(id, data), getApplicants(jobId), updateStage(applicantId, stage) | src/services/recruitment.service.ts
- [ ] P2 | Recruitment | Job postings list screen: open/closed filter, post count | src/app/(app)/recruitment/index.tsx
- [ ] P2 | Recruitment | Create job posting screen (HR Manager): title, department, description, requirements | src/app/(app)/recruitment/create.tsx
- [ ] P2 | Recruitment | Applicant pipeline screen: horizontal stage columns (Applied → Screening → Interview → Offer → Hired) | src/app/(app)/recruitment/[jobId]/applicants.tsx
- [ ] P2 | Recruitment | Applicant detail screen: resume link, stage history, notes, move-stage action | src/app/(app)/recruitment/[jobId]/applicants/[id].tsx

### Performance

- [ ] P2 | Performance | Performance service: getGoals(employeeId), createGoal(data), submitReview(data), getRatings(employeeId) | src/services/performance.service.ts
- [ ] P2 | Performance | Goals screen: list goals with progress, add/edit goal | src/app/(app)/performance/goals.tsx
- [ ] P2 | Performance | Review screen: rating sliders per competency, written feedback, submit | src/app/(app)/performance/review.tsx

### Settings

- [ ] P2 | Settings | Settings screen: edit profile, change password, notification preferences, theme toggle, logout | src/app/(app)/settings/index.tsx

### Push Notifications

- [ ] P3 | Notifications | Register device for push notifications, send token to API | src/services/notifications.service.ts
- [ ] P3 | Notifications | useNotifications hook: request permission, handle foreground/background events, navigate on tap | src/hooks/useNotifications.ts
- [ ] P3 | Notifications | Wire up notifications for: leave approval/rejection, attendance reminders, payslip available | src/services/notifications.service.ts
