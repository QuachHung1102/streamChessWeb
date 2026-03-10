# Chess Stream Web

Ứng dụng Next.js cho website theo dõi và phát trực tiếp giải cờ vua của trường học. Hệ thống dùng Supabase cho xác thực, hồ sơ người dùng và dữ liệu lịch thi đấu.

## Chạy dự án

Chạy lệnh trong đúng thư mục dự án:

```bash
npm run dev
```

Sau đó mở `http://localhost:3000` trong trình duyệt.

Biến môi trường cần có trong `.env.local`:

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` hoặc `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_DEFAULT_KEY`

## Supabase Profiles Setup

Trang đăng ký hiện lưu các trường sau cho học sinh:

- `full_name`
- `class_name`
- `student_code`
- `role`

Để các trường này được lưu vào PostgreSQL, hãy mở `Supabase SQL Editor` và chạy file sau:

- `supabase/001_create_profiles.sql`
- `supabase/002_create_tournament_tables.sql`
- `supabase/003_seed_tournament_sample_data.sql` (tùy chọn nhưng nên chạy để có dữ liệu mẫu)

Script này sẽ:

- Tạo enum `app_role`
- Tạo bảng `public.profiles`
- Tạo trigger tự đồng bộ từ `auth.users` sang `profiles`
- Bật RLS và policy cơ bản cho user

Script `002_create_tournament_tables.sql` sẽ:

- Tạo bảng `public.participants`
- Tạo bảng `public.matches`
- Tạo quan hệ `participant_1_id`, `participant_2_id`, `winner_id`, `next_match_id`
- Tạo helper `public.is_admin()` để dùng cho policy admin
- Bật RLS cho dữ liệu giải đấu

Script `003_seed_tournament_sample_data.sql` sẽ:

- Tạo dữ liệu mẫu cho `participants`
- Tạo 4 trận mẫu trong `matches`
- Gán người chơi vào từng trận bằng `participant_1_id` và `participant_2_id`

Ghi chú thiết kế:

- `status` của trận đấu không lưu trong database
- Trạng thái sẽ được tính ở ứng dụng từ `start_at` và `end_at`
- `winner_id` được lưu để sau này dựng sơ đồ loại trực tiếp

Sau khi chạy SQL xong, khi người dùng đăng ký ở trang `/register`, hệ thống sẽ:

1. Tạo tài khoản trong `auth.users`
2. Lưu metadata từ form đăng ký
3. Trigger tự tạo bản ghi tương ứng trong `public.profiles`

Schema hiện tại của `profiles` gồm:

- `id`
- `email`
- `full_name`
- `class_name`
- `student_code`
- `avatar_url`
- `role`
- `created_at`
- `updated_at`

Schema chính cho dữ liệu giải đấu:

- `participants`: người chơi hoặc người tham gia thi đấu
- `matches`: lịch thi đấu, nguồn YouTube, người thắng, và trận kế tiếp trong nhánh đấu

## Trạng thái kết nối hiện tại

Các trang sau đã ưu tiên đọc dữ liệu từ Supabase:

- `/matches`
- `/matches/[id]`
- `/admin/matches`

Nếu bảng `matches` đang trống, giao diện người dùng vẫn có thể fallback về dữ liệu mẫu trong code.
Riêng trang admin sẽ làm việc trực tiếp với dữ liệu thật trong Supabase và cho phép tạo mới nếu bảng chưa có bản ghi nào.

## Giao diện hiện có

- `/`: trang giới thiệu giải đấu
- `/register`: đăng ký tài khoản học sinh
- `/login`: đăng nhập
- `/matches`: danh sách trận đấu sau đăng nhập
- `/matches/[id]`: trang xem một trận cụ thể
- `/admin/matches`: quản trị lịch thi đấu cho tài khoản admin
# streamChessWeb
