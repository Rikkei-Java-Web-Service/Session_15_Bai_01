# Phân tích logic – Vấn đề bảo mật trong SecurityFilterChain

## Nguyên nhân gốc rễ

Trong cấu hình hiện tại, ta có hai quy tắc chính:

1. **Trang chủ `/`** được khai báo `permitAll()`, nghĩa là ai cũng có thể truy cập.
2. **`anyRequest().authenticated()`** áp dụng cho tất cả các request khác, yêu cầu người dùng phải đăng nhập.

## Hệ quả

- Khi người dùng truy cập vào `/admin/orders`, đường dẫn này không khớp với quy tắc permitAll (chỉ áp dụng cho `/`).
- Do đó, nó rơi vào quy tắc tổng quát `anyRequest().authenticated()`.
- Quy tắc này chỉ kiểm tra việc đăng nhập, không kiểm tra vai trò (role).
- Vì vậy, bất kỳ tài khoản nào đã đăng nhập hợp lệ (kể cả role USER) đều có thể truy cập `/admin/orders`.

## Kết luận

Nguyên nhân gốc rễ của việc tài khoản thường vẫn truy cập được trang quản trị là:
- **Thiếu quy tắc phân quyền riêng cho `/admin/**`.**
- **Thứ tự khai báo** khiến mọi request không được permit đều bị bắt bởi `authenticated()`, nhưng không có kiểm tra vai trò.

Đây là lỗ hổng bảo mật: hệ thống chỉ xác thực người dùng đã đăng nhập, nhưng không phân biệt quyền truy cập dựa trên vai trò.
