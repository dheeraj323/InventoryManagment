# 🥛 Panihaar Milk Dairy — DMS (Distributor Management System)

A full-featured **React Native / Expo** mobile application for managing a milk dairy distribution business. The app covers the entire supply chain from vendor ordering and delivery tracking to staff payroll and financial ledger management.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features by Role](#features-by-role)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Data Models](#data-models)
- [Navigation Structure](#navigation-structure)
- [Firebase & Security](#firebase--security)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Build & Deployment](#build--deployment)
- [Design System](#design-system)

---

## Overview

**Panihaar Milk Dairy DMS** is a role-based mobile platform built for dairy distributors. It supports three distinct user roles — **Admin**, **Staff**, and **Vendor** — each with a tailored interface and scoped data access.

| Role | Description |
|------|-------------|
| **Admin** | Full control: manage vendors, staff, inventory, finances, routes, and audit logs |
| **Staff** | Delivery staff: manage daily loads, deliveries, cash collection, and settlements |
| **Vendor** | Retailers/shopkeepers: browse catalog, place orders, track deliveries, view ledger |

---

## Features by Role

### 👑 Admin

| Module | Features |
|--------|----------|
| **Dashboard** | Real-time KPIs: orders today, revenue, pending collections, low-stock alerts |
| **Order Management** | View all orders, approve/reject, assign to staff, finalize deliveries |
| **Vendor Management** | Full vendor 360° cockpit: profile, ledger, credit limit, balance, order history |
| **Inventory** | Product catalog, stock levels, low-stock alerts, supplier management |
| **Supplier Bills** | Add bills with Cloudinary attachments, track payables, audit history |
| **Finance** | Staff cash settlements, ledger entries, manual adjustments, audit trail |
| **Staff Management** | Approve staff accounts, manage routes, payroll, attendance, advances |
| **Route Management** | Create delivery routes, assign staff, track vendor counts |
| **Audit Logs** | Immutable log of all sensitive actions (ledger edits, credit limit changes) |

### 🚚 Staff

| Module | Features |
|--------|----------|
| **Dashboard** | Today's deliveries, cash in hand, active route summary |
| **Today's Deliveries** | Assigned order list, navigation to delivery addresses |
| **Delivery Detail** | Mark delivered/partially delivered, record damaged/missing items |
| **Actual Payment** | Record cash/online payments at delivery point |
| **Direct Delivery** | Create ad-hoc deliveries not tied to pre-booked orders |
| **Cash Settlement** | End-of-day cash handover with variance tracking |
| **Profile** | View assigned route, payroll info, advances |

### 🛍️ Vendor

| Module | Features |
|--------|----------|
| **Dashboard** | Account balance, recent orders, quick actions |
| **Product Catalog** | Browse products, add to cart |
| **Cart & Checkout** | Select payment method (Cash / Online / Pay Later / Advance) |
| **My Orders** | Track order status through lifecycle |
| **Order Detail** | View items, delivery info, payment breakdown |
| **Khata (Ledger)** | Full double-entry ledger view with running balance |
| **Profile** | Manage contact info, preferred payment mode |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Framework** | [Expo](https://expo.dev/) v57 (SDK 57) |
| **Language** | TypeScript 6 |
| **UI** | React Native 0.86 + custom Stitch design system |
| **State Management** | [Zustand](https://github.com/pmndrs/zustand) v4 |
| **Navigation** | React Navigation v6 (Stack + Bottom Tabs) |
| **Backend / DB** | Firebase Firestore (real-time subscriptions) |
| **Auth** | Firebase Authentication (email/password) |
| **Analytics** | Firebase Analytics (`@react-native-firebase`) |
| **Image Storage** | Cloudinary (supplier bill attachments) |
| **Image Picker** | `expo-image-picker` + `expo-image-manipulator` |
| **File System** | `expo-file-system`, `expo-document-picker` |
| **Location** | `expo-location` |
| **Persistence** | AsyncStorage (profile cache, offline fallback) |
| **Build** | Expo Application Services (EAS Build) |
| **Icons** | `@expo/vector-icons` (Ionicons) |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        App.tsx                              │
│                   SafeAreaProvider                          │
│                    RootNavigator                            │
└──────────┬────────────────┬──────────────────┬─────────────┘
           │                │                  │
     ┌─────▼──────┐  ┌──────▼──────┐  ┌────────▼──────┐
     │  Admin     │  │  Staff      │  │  Vendor        │
     │ Navigator  │  │ Navigator   │  │ Navigator      │
     └─────┬──────┘  └──────┬──────┘  └────────┬───────┘
           │                │                  │
     ┌─────▼──────────────────────────────────▼───────┐
     │              Zustand Stores                     │
     │  useAuthStore  useOrderStore  useLedgerStore    │
     │  useInventoryStore  useCashStore  useVendorStore│
     │  useRouteStore  useStaffStore  useCartStore     │
     └─────────────────────┬───────────────────────────┘
                           │
     ┌─────────────────────▼───────────────────────────┐
     │              Service Layer                       │
     │  authService  orderService  ledgerService        │
     │  paymentService  invoiceService  staffService    │
     │  productService  supplierService  routeService   │
     │  analyticsService  cloudinaryService             │
     └─────────────────────┬───────────────────────────┘
                           │
     ┌─────────────────────▼───────────────────────────┐
     │           Firebase / Firestore                   │
     │   Real-time listeners · Scoped security rules    │
     └──────────────────────────────────────────────────┘
```

### Key Architectural Decisions

- **Role-scoped real-time subscriptions** — Firestore listeners are filtered by role at the Navigator level. Vendors only receive their own data; Staff only receive assigned orders.
- **Idempotent delivery finalization** — The `deliveryFinalized` flag on orders prevents double-posting financial transactions to the ledger.
- **Immutable ledger** — `ledgerEntries` and `auditLogs` collections are write-once; deletes are denied at the Firestore rules level.
- **Secondary Firebase Auth instance** — Admins can create vendor/staff credentials without being signed out, via a named secondary Firebase app instance.
- **Advance balance system** — Vendors can hold advance credit that is automatically deducted from future orders.

---

## Project Structure

```
InventoryManagment/
├── App.tsx                          # Entry point
├── app.json                         # Expo config
├── eas.json                         # EAS Build config
├── firestore.rules                  # Firestore security rules
├── firestore.indexes.json           # Firestore composite indexes
├── babel.config.js
├── tsconfig.json
├── .env.example                     # Required env variables
│
├── assets/
│   ├── icon.png
│   ├── splash.png
│   ├── adaptive-icon.png
│   └── logo.png
│
└── src/
    ├── config/                      # Firebase initialization
    ├── types/
    │   └── index.ts                 # All shared TypeScript interfaces
    ├── theme/
    │   ├── colors.ts                # Brand color palette
    │   ├── typography.ts
    │   ├── spacing.ts
    │   ├── shadows.ts
    │   └── index.ts
    │
    ├── navigation/
    │   ├── RootNavigator.tsx        # Auth gate + role-based routing
    │   ├── AdminNavigator.tsx       # Bottom tabs + stacks for Admin
    │   ├── StaffNavigator.tsx       # Bottom tabs + stacks for Staff
    │   └── VendorNavigator.tsx      # Bottom tabs + stacks for Vendor
    │
    ├── store/                       # Zustand state stores
    │   ├── useAuthStore.ts
    │   ├── useOrderStore.ts
    │   ├── useLedgerStore.ts
    │   ├── useInventoryStore.ts
    │   ├── useCashStore.ts
    │   ├── useVendorStore.ts
    │   ├── useCartStore.ts
    │   ├── useRouteStore.ts
    │   ├── useStaffStore.ts
    │   ├── useStaffStockStore.ts
    │   ├── useStaffPayrollStore.ts
    │   └── useSupplierBillStore.ts
    │
    ├── services/                    # Firebase CRUD + business logic
    │   ├── authService.ts
    │   ├── orderService.ts
    │   ├── ledgerService.ts
    │   ├── paymentService.ts
    │   ├── invoiceService.ts
    │   ├── productService.ts
    │   ├── supplierService.ts
    │   ├── supplierBillService.ts
    │   ├── staffService.ts
    │   ├── staffStockService.ts
    │   ├── staffPayrollService.ts
    │   ├── routeService.ts
    │   ├── vendorService.ts
    │   ├── analyticsService.ts
    │   ├── cloudinaryService.ts
    │   ├── financialTransactionService.ts
    │   ├── reconciliationService.ts
    │   ├── settlementService.ts
    │   └── notificationService.ts
    │
    ├── screens/
    │   ├── auth/
    │   │   ├── LoginScreen.tsx
    │   │   └── PendingApprovalScreen.tsx
    │   ├── admin/
    │   │   ├── AdminDashboardScreen.tsx
    │   │   ├── AdminOrdersScreen.tsx
    │   │   ├── AdminOrderDetailScreen.tsx
    │   │   ├── AdminFinanceScreen.tsx
    │   │   ├── VendorListScreen.tsx
    │   │   ├── VendorDetailScreen.tsx
    │   │   ├── InventoryScreen.tsx
    │   │   ├── SupplierScreen.tsx
    │   │   ├── SupplierDetailScreen.tsx
    │   │   ├── AddSupplierBillScreen.tsx
    │   │   ├── SupplierBillDetailScreen.tsx
    │   │   ├── StaffManagementScreen.tsx
    │   │   ├── StaffApprovalScreen.tsx
    │   │   ├── StaffSettlementsScreen.tsx
    │   │   ├── RouteManagementScreen.tsx
    │   │   ├── AuditHistoryScreen.tsx
    │   │   └── AdminProfileScreen.tsx
    │   ├── staff/
    │   │   ├── StaffDashboardScreen.tsx
    │   │   ├── TodayDeliveriesScreen.tsx
    │   │   ├── DeliveryDetailScreen.tsx
    │   │   ├── ActualPaymentScreen.tsx
    │   │   ├── DirectDeliveryScreen.tsx
    │   │   ├── CashSettlementScreen.tsx
    │   │   └── StaffProfileScreen.tsx
    │   └── vendor/
    │       ├── VendorDashboardScreen.tsx
    │       ├── ProductCatalogScreen.tsx
    │       ├── CartScreen.tsx
    │       ├── CheckoutScreen.tsx
    │       ├── VendorOrdersScreen.tsx
    │       ├── VendorOrderDetailScreen.tsx
    │       ├── VendorLedgerScreen.tsx
    │       └── ProfileScreen.tsx
    │
    ├── components/                  # Reusable UI components
    │   ├── common/
    │   ├── cash/
    │   ├── catalog/
    │   ├── inventory/
    │   ├── ledger/
    │   ├── orders/
    │   ├── staff/
    │   └── vendor/
    │
    ├── hooks/                       # Custom React hooks
    ├── utils/
    │   ├── dateFormatter.ts
    │   ├── transactionFormatter.ts
    │   ├── compressImage.ts
    │   ├── locationUtils.ts
    │   └── errorHandler.ts
    └── constants/
```

---

## Data Models

### Core Entities

```
User          → Auth profile; role: ADMIN | STAFF | VENDOR
Vendor        → Retailer/shop with balance, credit limit, advance tracking
Staff         → Delivery employee with route, salary, advances
Product       → SKU, price, stock levels, low-stock threshold
Supplier      → Vendor who supplies goods; tracks payables
DeliveryRoute → Named route assigned to a staff member
```

### Transactional Entities

```
Order           → Full lifecycle: PENDING → APPROVED → OUT_FOR_DELIVERY → DELIVERED
OrderItem       → Line item with orderedQty, deliveredQty, damaged/missing tracking
Invoice         → Created on delivery finalization; mirrors order financials
Payment         → Cash/online payment record; receivable or payable
LedgerEntry     → Double-entry record (DEBIT/CREDIT) with running balance
CashCollection  → Cash collected per delivery by staff
CashSettlement  → End-of-day staff cash handover with variance
AuditLog        → Immutable record of sensitive admin actions
```

### Staff Operations

```
StaffDailyStockSession  → Morning load → deliveries → evening return tracking
StaffStockItem          → Per-product: preOrdered, extraLoaded, delivered, returned, damaged
StaffAttendance         → Daily presence record (PRESENT/ABSENT/HALF_DAY/LEAVE)
StaffAdvance            → Salary advance with repayment tracking
StaffSalarySlip         → Monthly payroll: earned salary, deductions, net payable
```

### Supplier Purchasing

```
SupplierBill            → Purchase bill with Cloudinary attachment, line items
SupplierBillItem        → Bill line items (product, qty, price)
BillAuditRecord         → Immutable bill edit history
```

### Order Status Lifecycle

```
PENDING → APPROVED → OUT_FOR_DELIVERY → DELIVERED
                                      ↘ PARTIALLY_DELIVERED
        → CANCELLED
```

### Payment Methods

```
CASH · ONLINE · PAY_LATER · PARTIALLY_PAID · ADVANCE · PENDING
```

---

## Navigation Structure

### Root Navigator (Auth Gate)

```
RootNavigator
├── Login              (unauthenticated)
├── PendingApproval    (status: PENDING_VERIFICATION | REJECTED)
├── AdminRoot          (role: ADMIN)
├── StaffRoot          (role: STAFF)
└── VendorRoot         (role: VENDOR)
```

### Admin — Bottom Tabs

```
Overview (5 tabs)
├── Overview tab → Dashboard → Vendors / Routes / Orders / Inventory / Finance / Staff
├── Orders tab   → Orders list → Order detail
├── Vendors tab  → Vendor list → Vendor 360 → Route management → Order detail
├── Finance tab  → Finance summary → Settlements / Audit / Suppliers / Vendor detail
└── Profile tab  → Admin profile → Route / Staff / Approval / Audit
```

### Staff — Bottom Tabs

```
├── Dashboard tab → Dashboard
├── Deliveries tab → Today's deliveries → Delivery detail → Actual payment
└── Profile tab → Staff profile
```

### Vendor — Bottom Tabs

```
├── Home tab    → Dashboard
├── Shop tab    → Product catalog → Cart → Checkout
├── Orders tab  → Orders list → Order detail
├── Khata tab   → Ledger view
└── Profile tab → Profile
```

---

## Firebase & Security

### Firestore Collections

| Collection | Access |
|------------|--------|
| `users` | Own profile (all); Admin/Staff read directory |
| `vendors` | Own record (vendor); Admin/Staff read all |
| `staff` | Own record (staff); Admin full access |
| `products` | All authenticated users |
| `orders` | Scoped by vendorId/staffId; Admin full access |
| `payments` | Admin + Staff write; Vendor reads own |
| `ledgerEntries` | **Immutable** — no deletes; Admin edits only limited fields |
| `invoices` | **Write-once** — no deletes |
| `cashSettlements` | Staff creates own; Admin verifies |
| `suppliers` | **Admin only** (confidential) |
| `suppliers/bills` | **Admin only** |
| `suppliers/bills/history` | **Immutable** audit trail |
| `auditLogs` | Admin reads; Admin/Staff creates; **immutable** |
| `notifications` | Targeted by userId or role |

### Key Security Rules

- Vendors can only update `preferredPaymentMode`, `phone`, `address` on their own record.
- Vendors can only create orders for their own `vendorId`.
- Vendors can only modify PENDING orders and cannot touch financial fields (`paidAmount`, `totalAmount`, `deliveryFinalized`).
- Staff can only update orders assigned to them.
- Ledger entries cannot be deleted; only an Admin can edit limited fields (`editedAt`, `editedBy`, `editReason`, `amount`).
- Supplier data is fully restricted to Admins.

---

## Getting Started

### Prerequisites

- Node.js ≥ 18
- Expo CLI (`npm install -g expo-cli`) or use `npx expo`
- EAS CLI for builds (`npm install -g eas-cli`)
- A Firebase project with Firestore + Authentication enabled
- A Cloudinary account (for supplier bill image uploads)

### Installation

```bash
# Clone the repo
git clone <repo-url>
cd InventoryManagment

# Install dependencies
npm install

# Copy env template and fill in values
cp .env.example .env
```

### Running the App

```bash
# Start Expo dev server
npm start

# Run on Android
npm run android

# Run on iOS
npm run ios

# Run on web
npm run web

# Type-check only
npm run ts:check
```

---

## Environment Variables

Create a `.env` file in the project root (see [`.env.example`](.env.example)):

```env
EXPO_PUBLIC_FIREBASE_API_KEY=your_api_key_here
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
EXPO_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project_id.firebasestorage.app
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
EXPO_PUBLIC_FIREBASE_APP_ID=your_app_id
EXPO_PUBLIC_FIREBASE_MEASUREMENT_ID=your_measurement_id
```

> **Note:** All variables are prefixed with `EXPO_PUBLIC_` to be accessible in Expo managed workflow. Never commit your actual `.env` file to version control.

---

## Build & Deployment

This project uses **Expo Application Services (EAS)** for building and submitting.

### Build Profiles

| Profile | Description |
|---------|-------------|
| `development` | Dev client build for internal testing (Expo Dev Client) |
| `preview` | Internal APK build for stakeholder testing |
| `production` | App Store / Play Store build with auto-increment versioning |

```bash
# Build for development (Android)
eas build --profile development --platform android

# Build internal preview APK
eas build --profile preview --platform android

# Production build
eas build --profile production --platform android

# Submit to Play Store
eas submit --platform android
```

> App package ID: `com.dheeraj33.panihaarmilkdairy`

---

## Design System

The app uses a custom **Stitch** design system built on a navy/blue brand palette.

### Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `primary` | `#10182B` | Deep Navy — primary actions, headers |
| `accent` | `#2563EB` | Blue 600 — links, active states |
| `background` | `#F4F6F9` | App background |
| `surface` | `#FFFFFF` | Cards, modals |
| `debit` | `#DC2626` | Red — amount due / "You Gave" |
| `credit` | `#16A34A` | Green — amount received / "You Got" |
| `warning` | `#F59E0B` | Amber — low stock, pending states |
| `success` | `#16A34A` | Positive feedback |
| `danger` | `#DC2626` | Errors, destructive actions |

### Ledger Color Convention (Khatabook-style)

- 🔴 **Red (Debit)** — Vendor owes money (invoice issued / goods delivered)
- 🟢 **Green (Credit)** — Payment received from vendor

### Theme Files

- [`src/theme/colors.ts`](src/theme/colors.ts) — Full color palette
- [`src/theme/typography.ts`](src/theme/typography.ts) — Font styles and sizes
- [`src/theme/spacing.ts`](src/theme/spacing.ts) — Spacing scale
- [`src/theme/shadows.ts`](src/theme/shadows.ts) — Elevation/shadow tokens

---

## Developer Notes

- **Do not replace Expo with bare React Native.** The project is Expo managed workflow.
- **Reuse existing components** in `src/components/` before creating new ones.
- **Mock data must be clearly labeled** — never fake success for unimplemented backend operations.
- **Make small, testable changes** — the codebase has complex financial logic; large refactors are risky.
- **Read Expo v56+ docs** at [docs.expo.dev/versions/v56.0.0/](https://docs.expo.dev/versions/v56.0.0/) before writing Expo-specific code.
- **Secondary Auth** — When creating vendor/staff credentials as Admin, use the `getSecondaryAuth()` pattern in `authService.ts` to avoid signing out the current admin session.
- **Idempotency** — Delivery finalization uses the `deliveryFinalized` flag + `idempotencyKey` on ledger entries to prevent double-posting.

---

## License

Private — All rights reserved. This codebase is proprietary software for internal use by Panihaar Milk Dairy.
