<div align="center">

# Pause

<img src="web_screenshot.png" alt="Giao diện Pause trên web" width="100%" />

<br />

<p>
  <img src="https://img.shields.io/badge/KOTLIN-1.9.24-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin 1.9.24" />
  <img src="https://img.shields.io/badge/JETPACK%20COMPOSE-1.5-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/NEXT.JS-15-000000?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js 15" />
  <img src="https://img.shields.io/badge/REACT-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/SUPABASE-POSTGRESQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <br />
  <img src="https://img.shields.io/badge/LICENSE-MIT-007EC6?style=for-the-badge" alt="License MIT" />
</p>

Ngôn ngữ: Tiếng Việt

</div>

---

> *"Pause the moment, Keep the feeling"*

**Pause** là nền tảng lưu giữ kỷ niệm số và đặt in photobooth theo yêu cầu, được phát triển trong khuôn khổ dự án khởi nghiệp EXE tại FPT University.

Người dùng có thể lưu ảnh theo từng chủ đề trong các **Ngăn kéo Kỷ niệm (Memory Drawers)** riêng tư, chia sẻ với bạn bè và người thân, sau đó chọn ảnh để tạo mẫu in photobooth.

---

## Tính năng

### Ngăn kéo Kỷ niệm (Memory Drawers)

- Lưu trữ và phân loại ảnh theo từng dịp hoặc chủ đề; tùy chỉnh ảnh bìa cho mỗi ngăn kéo.
- Chia sẻ ngăn kéo với bạn bè, người thân qua lời mời với quyền **Xem** hoặc **Chỉnh sửa**.
- Tối ưu ảnh, tạo thumbnail và hỗ trợ lưu trữ ngoại tuyến trên thiết bị Android.

### Photobooth & Đặt in theo yêu cầu

- Chọn mẫu photobooth từ 2–4 khung hình, thêm ảnh từ ngăn kéo và xem trước bản in độ phân giải cao.
- Đặt in với tùy chọn chất liệu giấy hoặc bìa, đồng thời theo dõi trạng thái đơn hàng.

---

## Cấu trúc thư mục dự án

```text
Pause/
├── .github/
│   └── workflows/           # CI/CD pipelines (Mobile Android, Web User, Web Admin)
├── app/
│   ├── mobile/              # Ứng dụng Android (Kotlin + Jetpack Compose, Clean Architecture + MVVM)
│   ├── web-user/            # Landing page & 3D Photobooth Showcase (Next.js 15 + Three.js)
│   └── web-admin/           # Admin Dashboard quản lý đơn in, mẫu photobooth & người dùng (Next.js)
├── supabase/
│   ├── functions/           # Supabase Edge Functions (Deno / TypeScript)
│   ├── migrations/          # SQL migrations & Row Level Security (RLS)
│   ├── seed/                # Dữ liệu mẫu khởi tạo
│   └── config.toml          # Cấu hình Supabase local
├── docs/
│   ├── 01-BA/               # Business Analysis, SRS, glossary
│   ├── 02-Architecture/     # Thiết kế hệ thống, cấu trúc thư mục
│   ├── 03-References/       # DB schema, chiến lược lưu trữ, danh sách màn hình
│   └── 04-Plans/            # Kế hoạch sprint & phân rã công việc
├── DESIGN.md                # Hệ thống thiết kế UI/UX
├── PRODUCT.md               # Đặc tả sản phẩm
├── LICENSE                  # Giấy phép MIT
└── README.md                # Tài liệu giới thiệu dự án
```

---

## Tài liệu dự án

- [Tổng quan sản phẩm](docs/01-BA/production.md)
- [Thuật ngữ nghiệp vụ](docs/01-BA/domain-glossary.md)
- [Tổng quan tài liệu yêu cầu (SRS)](docs/01-BA/SRS/00-overview.md)
- [Yêu cầu chức năng](docs/01-BA/SRS/01-fr.md) · [Yêu cầu phi chức năng](docs/01-BA/SRS/02-nfr.md)
- [Thiết kế hệ thống](docs/02-Architecture/system-design.md) · [Cấu trúc thư mục](docs/02-Architecture/folder-structure.md)
- [Danh sách màn hình](docs/03-References/screen-inventory.md)
- [Database schema](docs/03-References/db-schema.md) · [Chiến lược lưu trữ](docs/03-References/storage-strategy.md)

---

## Giấy phép

Dự án được phát hành theo [MIT License](LICENSE).
