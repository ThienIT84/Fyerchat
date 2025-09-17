# Hướng dẫn cấu hình Supabase cho Chat App

## 1. Tạo project Supabase

1. Truy cập https://supabase.com
2. Đăng ký/Đăng nhập tài khoản
3. Tạo project mới:
   - Project name: `nckhmessage`
   - Database password: (tạo mật khẩu mạnh)
   - Region: Singapore (gần Việt Nam nhất)

## 2. Lấy thông tin kết nối

1. Vào **Settings** > **API**
2. Copy **Project URL** và **anon public key**
3. Cập nhật file `lib/supabase_config.dart`:
   ```dart
   static const String supabaseUrl = 'YOUR_PROJECT_URL';
   static const String supabaseAnonKey = 'YOUR_ANON_KEY';
   ```

## 3. Tạo database schema

1. Vào **SQL Editor** trong Supabase Dashboard
2. Copy và chạy script từ file `supabase_setup.sql`
3. Kiểm tra bảng `messages` đã được tạo

## 4. Cấu hình Storage

1. Vào **Storage** trong Supabase Dashboard
2. Kiểm tra bucket `chat-files` đã được tạo
3. Cấu hình policy nếu cần

## 5. Test kết nối

1. Chạy ứng dụng: `flutter run`
2. Gửi tin nhắn và kiểm tra trong Supabase Dashboard
3. Kiểm tra realtime updates

## 6. Cấu hình bảo mật (tùy chọn)

1. Vào **Authentication** > **Settings**
2. Cấu hình email/password authentication
3. Thêm user management nếu cần

## 7. Monitoring

1. Vào **Logs** để xem logs
2. Vào **Database** > **Tables** để xem dữ liệu
3. Vào **Storage** để quản lý files

## Troubleshooting

### Lỗi kết nối
- Kiểm tra URL và API key
- Kiểm tra internet connection
- Kiểm tra firewall settings

### Lỗi database
- Kiểm tra SQL script đã chạy đúng
- Kiểm tra permissions
- Kiểm tra RLS policies

### Lỗi storage
- Kiểm tra bucket đã tạo
- Kiểm tra storage policies
- Kiểm tra file size limits
