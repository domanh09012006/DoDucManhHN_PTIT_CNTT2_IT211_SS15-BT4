# Phần 1 - Phân tích logic

## 1. Vai trò của UserDetailsService trong Spring Security

Trong Spring Security, `UserDetailsService` là thành phần chịu trách nhiệm cung cấp thông tin người dùng cho quá trình
xác thực. Khi người dùng gửi yêu cầu đăng nhập, Spring Security sẽ gọi phương thức `loadUserByUsername()` để tìm kiếm
thông tin người dùng dựa trên username được nhập.

Thông thường, `UserDetailsService` sẽ truy vấn dữ liệu từ cơ sở dữ liệu thông qua Repository. Sau khi tìm thấy người
dùng, hệ thống sẽ trả về một đối tượng `UserDetails` chứa các thông tin quan trọng như:

* Username.
* Mật khẩu đã được mã hóa.
* Danh sách quyền hoặc vai trò (ROLE_USER, ROLE_LIBRARIAN, ROLE_ADMIN,...).
* Trạng thái tài khoản (khóa tài khoản, hết hạn, vô hiệu hóa,...).

Nhờ cơ chế này, Spring Security có thể xác thực người dùng một cách linh hoạt mà không cần lưu trữ tài khoản cố định
trong mã nguồn. Việc sử dụng `CustomUserDetailsService` giúp hệ thống dễ dàng quản lý người dùng trực tiếp từ database,
hỗ trợ thêm, sửa, xóa tài khoản mà không cần khởi động lại ứng dụng.

## 2. Vai trò của PasswordEncoder

`PasswordEncoder` là thành phần chịu trách nhiệm mã hóa và kiểm tra mật khẩu trong Spring Security. Khi người dùng đăng
ký tài khoản, mật khẩu sẽ được mã hóa trước khi lưu vào cơ sở dữ liệu. Khi đăng nhập, mật khẩu người dùng nhập vào sẽ
được so sánh với mật khẩu đã mã hóa bằng phương thức của PasswordEncoder.

Mục tiêu chính của PasswordEncoder là bảo vệ thông tin đăng nhập của người dùng, giảm thiểu rủi ro khi dữ liệu bị rò rỉ
hoặc bị truy cập trái phép.

Quá trình hoạt động gồm:

1. Người dùng nhập mật khẩu.
2. Spring Security lấy mật khẩu đã mã hóa từ database.
3. PasswordEncoder thực hiện kiểm tra sự khớp giữa mật khẩu nhập vào và mật khẩu đã mã hóa.
4. Nếu khớp, người dùng được xác thực thành công; ngược lại sẽ bị từ chối truy cập.

## 3. Tại sao không nên lưu mật khẩu dạng Plain Text hoặc sử dụng NoOpPasswordEncoder?

Lưu mật khẩu dưới dạng văn bản thuần túy (Plain Text) hoặc sử dụng `NoOpPasswordEncoder` là một trong những lỗ hổng bảo
mật nghiêm trọng nhất trong phát triển phần mềm.

Nếu mật khẩu được lưu nguyên bản trong cơ sở dữ liệu, bất kỳ ai có quyền truy cập vào database đều có thể đọc được toàn
bộ thông tin đăng nhập của người dùng. Điều này đặc biệt nguy hiểm vì nhiều người dùng có thói quen sử dụng cùng một mật
khẩu cho nhiều hệ thống khác nhau.

Ngay cả khi cơ sở dữ liệu được bảo vệ bởi tường lửa, VPN hoặc các cơ chế bảo mật mạng hiện đại, vẫn tồn tại nhiều nguy
cơ như:

* SQL Injection.
* Rò rỉ dữ liệu từ nhân viên nội bộ.
* Sao lưu dữ liệu bị đánh cắp.
* Máy chủ bị tấn công.
* Lỗi cấu hình hệ thống.

Khi đó, nếu mật khẩu được lưu dưới dạng Plain Text, kẻ tấn công có thể sử dụng ngay các tài khoản bị lộ mà không cần
thực hiện bất kỳ bước giải mã nào.

`NoOpPasswordEncoder` cũng nguy hiểm tương tự vì thực chất nó không thực hiện mã hóa mà chỉ lưu mật khẩu nguyên trạng.
Do đó giải pháp này chỉ phù hợp cho mục đích học tập hoặc thử nghiệm, tuyệt đối không được sử dụng trong môi trường thực
tế.

## 4. Tại sao BCryptPasswordEncoder được khuyến nghị sử dụng?

`BCryptPasswordEncoder` là một trong những giải pháp mã hóa mật khẩu phổ biến và được khuyến nghị sử dụng trong các ứng
dụng web hiện đại.

Ưu điểm của BCrypt gồm:

* Tự động sinh Salt ngẫu nhiên cho mỗi mật khẩu.
* Chống tấn công Rainbow Table.
* Hỗ trợ cấu hình độ phức tạp (work factor).
* Làm chậm quá trình dò mật khẩu bằng Brute Force.
* Được tích hợp sẵn trong Spring Security.

Một ưu điểm quan trọng là ngay cả khi hai người dùng sử dụng cùng một mật khẩu, kết quả mã hóa BCrypt vẫn khác nhau do
mỗi mật khẩu được gắn một Salt riêng biệt.

Ví dụ:

Mật khẩu gốc:

```text
password123
```

Kết quả mã hóa lần 1:

```text
$2a$10$7E7...
```

Kết quả mã hóa lần 2:

```text
$2a$10$X9K...
```

Mặc dù cùng một mật khẩu nhưng giá trị mã hóa hoàn toàn khác nhau. Điều này giúp tăng đáng kể khả năng bảo vệ dữ liệu
người dùng trước các cuộc tấn công hiện đại.

Vì những lý do trên, BCryptPasswordEncoder được xem là lựa chọn tiêu chuẩn trong hầu hết các hệ thống sử dụng Spring
Security hiện nay.
