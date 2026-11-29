# Pause

> *"Dừng lại, lưu giữ, hiện thực hóa kỷ niệm"*

**Pause** là nền tảng kết hợp giữa **lưu trữ kỷ niệm số** và **in ấn photobooth theo yêu cầu (Print-on-Demand)** — dự án khởi nghiệp EXE tại FPT University.

Người dùng có thể gom ảnh theo từng chủ đề vào các **"Ngăn kéo Kỷ niệm" (Memory Drawers)** riêng tư, chia sẻ cùng bạn bè/người thân, ghép ảnh vào các mẫu khung photobooth phong cách retro và đặt in sản phẩm vật lý giao tận tay.

---

## ✨ Tính năng chính

- **Ngăn kéo Kỷ niệm (Memory Drawers)**:
  - Lưu trữ và phân loại ảnh theo từng dịp/chủ đề, hỗ trợ đổi ảnh bìa ngăn kéo.
  - Chia sẻ ngăn kéo với người thân/bạn bè qua lời mời với phân quyền **Xem** hoặc **Chỉnh sửa**.
  - Nén ảnh thông minh, tạo thumbnail và cache offline (Room) trên thiết bị Android.
- **Photobooth & Đặt in theo yêu cầu**:
  - Chọn mẫu khung photobooth (2–4 khung hình), điền ảnh trực tiếp từ ngăn kéo và xem trước bản in độ phân giải cao.
  - Đặt in vật lý với tùy chọn chất liệu giấy/bìa và theo dõi trạng thái đơn hàng.
  - Thanh toán qua **VietQR / PayOS** (App-to-App Open Banking tự động nhận diện giao dịch khi quay lại app) hoặc **COD**.
- **Gói Hội viên (Freemium)**:
  - **Free**: 3 ngăn kéo, tối đa 50 ảnh / ngăn kéo.
  - **PAUSE Go** (30.000 VNĐ/năm): 10 ngăn kéo, 5GB lưu trữ, mở khóa kho VIP Templates.
  - **PAUSE Plus** (55.000 VNĐ/năm): 25 ngăn kéo, 10GB lưu trữ, mở khóa kho VIP Templates & chia sẻ không giới hạn.
  - **PAUSE Premium** (100.000 VNĐ/năm): 50 ngăn kéo, 20GB lưu trữ, mở khóa kho VIP Templates & ưu đãi in ấn.
- **Web User & Web Admin**:
  - **Web User**: Trang giới thiệu sản phẩm và Studio **Preview Mẫu In 3D** tương tác 360° (Three.js).
  - **Web Admin**: Bảng điều khiển quản trị người dùng, template photobooth và đơn hàng in ấn theo chuẩn Material Design 3.

---

## 🏗️ Tech Stack

| Thành phần | Công nghệ | Ghi chú |
|---|---|---|
| **Mobile App** | Kotlin, Jetpack Compose, Clean Architecture + MVVM, Koin DI, Coil, Compose Navigation, Room | Nền tảng chính (Android 8.0 / SDK 26+) |
| **Web User** | Next.js 15 (App Router), React 19, TypeScript, CSS Modules, Three.js (`@react-three/fiber`, `@react-three/drei`) | Landing page & Preview 3D (Port `3001`) |
| **Web Admin** | Next.js 15 (App Router), React 19, TypeScript, CSS Modules (Material Design 3), Vitest | Admin dashboard (Port `3000`) |
| **Backend** | Supabase (PostgreSQL + RLS, Auth, Storage, Edge Functions bằng Deno/TypeScript) | Backend duy nhất của hệ thống |
| **Media Storage** | Cloudinary (ảnh ngăn kéo & preview photobooth) + Supabase Storage (avatar & templates) | Private buckets + Signed URL |
| **Push Notification** | Firebase Cloud Messaging (FCM) | Android |

---

## 📁 Cấu trúc dự án

```text
Pause/
├── app/
│   ├── mobile/          # Ứng dụng Android (Kotlin + Jetpack Compose)
│   ├── web-user/        # Landing page & Studio Preview 3D (Next.js)
│   └── web-admin/       # Admin Dashboard (Next.js)
├── supabase/            # Database migrations, Edge Functions, Email templates & tests
├── docs/
│   ├── 01-BA/           # Mô tả sản phẩm, thuật ngữ nghiệp vụ, SRS (FR & NFR)
│   ├── 02-Architecture/ # Thiết kế hệ thống, cấu trúc thư mục, hướng dẫn CI/CD
│   ├── 03-References/   # Database schema, chiến lược lưu trữ, danh sách màn hình
│   └── 04-Plans/        # Kế hoạch triển khai & danh sách task
├── PRODUCT.md           # Định vị sản phẩm & nguyên tắc thiết kế
├── DESIGN.md            # Hệ thống thiết kế UI/UX
├── AGENTS.md            # Hướng dẫn và quy chuẩn dành cho AI coding agents
└── LICENSE              # Giấy phép MIT
```

---

## 🚀 Cài đặt & Chạy local

### 1. Backend (`supabase/`)

Chạy từ thư mục gốc repository:

```bash
# Cài Supabase CLI (nếu chưa có)
npm install -g supabase

# Đăng nhập và link tới project Supabase Cloud
supabase login
supabase link --project-ref <project-ref>

# Đẩy migrations lên database
supabase db push
```

> Xem chi tiết cấu hình Auth, Email Templates và chạy local stack tại [`supabase/README.md`](supabase/README.md).

---

### 2. Mobile App (`app/mobile/`)

**Yêu cầu:** JDK 17+, Android SDK (`compileSdk 34`, `minSdk 26`), Gradle 8.7+.

```bash
cd app/mobile
cp local.properties.example local.properties
```

Điền các thông tin vào `app/mobile/local.properties` (không commit file này):

```properties
sdk.dir=C\:\\Users\\<you>\\AppData\\Local\\Android\\Sdk
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_ANON_KEY=<anon-key>
GOOGLE_WEB_CLIENT_ID=<web-client-id>.apps.googleusercontent.com
```

Build và chạy kiểm thử:

```bash
gradle :app:assembleDebug          # Build APK debug
gradle :app:testDebugUnitTest      # Chạy unit & local integration tests
gradle :app:lintDebug              # Kiểm tra lint
```

> Xem chi tiết kiến trúc và troubleshooting tại [`app/mobile/README.md`](app/mobile/README.md).

---

### 3. Web User (`app/web-user/`)

**Yêu cầu:** Node.js `>= 20.x` (khuyến nghị Node 22 LTS), npm `>= 10.x`.

```bash
cd app/web-user
npm install
cp .env.example .env.local
npm run dev
```

Truy cập: `http://localhost:3001`

Kiểm tra chất lượng:

```bash
npm run typecheck
npm run lint
npm run test
npm run build
```

---

### 4. Web Admin (`app/web-admin/`)

**Yêu cầu:** Node.js `>= 20.x`, npm `>= 10.x`.

```bash
cd app/web-admin
npm install
cp .env.example .env.local
npm run dev
```

Truy cập: `http://localhost:3000/admin/login`

> Có thể bật `USE_MOCK_ADMIN_DATA=true` trong `.env.local` để xem thử giao diện khi chưa kết nối Supabase (luôn tắt ở môi trường staging/production). Xem thêm tại [`app/web-admin/README.md`](app/web-admin/README.md).

---

## 📖 Tài liệu dự án

- [Mô tả sản phẩm (`docs/01-BA/production.md`)](docs/01-BA/production.md)
- [Thuật ngữ nghiệp vụ (`docs/01-BA/domain-glossary.md`)](docs/01-BA/domain-glossary.md)
- [Yêu cầu chức năng (`docs/01-BA/SRS/01-fr.md`)](docs/01-BA/SRS/01-fr.md)
- [Thiết kế hệ thống (`docs/02-Architecture/system-design.md`)](docs/02-Architecture/system-design.md)
- [Database Schema (`docs/03-References/db-schema.md`)](docs/03-References/db-schema.md)
- [Chiến lược lưu trữ (`docs/03-References/storage-strategy.md`)](docs/03-References/storage-strategy.md)

---

## 🛠️ Quy chuẩn phát triển

- **Quy tắc phân nhánh**:
  - Phát triển Mobile trên nhánh `mobile-app_dev` (hoặc `mobile-app-dev`).
  - Phát triển Web trên nhánh `webapp-dev`.
  - Không commit trực tiếp lên `main`.
- **Commit messages**: Tiếng Anh, tuân thủ Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
- **Bảo mật**: Không hardcode credentials/API keys; luôn bật Row Level Security (RLS) trên mọi bảng public; không đưa `SUPABASE_SERVICE_ROLE_KEY` hoặc `CLOUDINARY_API_SECRET` ra phía client.

---

## 📄 Giấy phép

Dự án được phát hành theo giấy phép [MIT License](LICENSE).
