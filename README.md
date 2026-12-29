# Homestay Booking & Community Platform (ISP392 — Summer 2025, Group 2)

A full-stack Java Web application developed for **ISP392** at FPT University (Supervisor: **SangNV**), combining homestay/house rental management, online booking & VNPay payments, contracts, and a social community newsfeed.

*Forked from team upstream repository [KhanhHuyen182494/ISP392_2025_SUM_IS1904_EIS_Group2](https://github.com/KhanhHuyen182494/ISP392_2025_SUM_IS1904_EIS_Group2) to showcase on portfolio & CV (49 commits contributed by [@lephuonghaha](https://github.com/lephuonghaha)).*

---

## Core Features
- **Authentication & Access Control:** Sign up, login/logout, email OTP account verification, forgot/change password, remember-me tokens, and role/feature-based authorization (`BaseAuthorization`, `AuthorizationManagementController`).
- **House, Room & Booking Management:** Manage houses, room types, available listings, booking requests, booking history, and rental contracts (`HousesController`, `RoomController`, `BookingController`, `ContractController`).
- **Online Payments:** Payment checkout, VNPay return handling, and payment history (`PaymentController`, `VNPayReturnController`, `PaymentHistoryController`).
- **Community Newsfeed & Reviews:** Posts, AJAX lazy-loading feeds, search, comments, likes, feedbacks, and reviews (`NewsfeedController`, `PostController`, `CommentController`, `ReviewsController`).
- **Admin Dashboard & Moderation:** User, post, booking, review, and permission management (`Admin/*Controller`).

---

## Tech Stack
- **Backend:** Java, Jakarta Servlet & JSP, JDBC (MVC / DAO / DTO)
- **Database:** Microsoft SQL Server (versioned scripts under `Database Version/` — `DBv1.0.0.sql` to `DBv2.1.9.sql`)
- **Frontend:** JSP, HTML, CSS, JavaScript, AJAX
- **Integrations:** VNPay payment gateway, Email OTP
- **Build / IDE:** Apache Ant (`build.xml`), NetBeans

---

## Project Structure
```text
swp/
├── src/java/
│   ├── API/            # API endpoints
│   ├── Base/           # Base classes
│   ├── Configuration/  # App & DB configuration
│   ├── Controller/     # Admin, Authentication & Common Servlets
│   ├── DAL/            # Data Access Layer (JDBC)
│   ├── DTO/            # Data Transfer Objects
│   ├── Model/          # 25+ domain models (House, Room, Booking, Payment, Post...)
│   ├── Task/           # Scheduled background tasks
│   └── Utils/          # Helper utilities
├── web/                # JSP views & static assets
├── Database Version/   # Incremental SQL Server migration scripts
└── build.xml           # Ant build configuration
```
