## Phần 1: Phân tích logic

Trong lớp `TokenService`, thời gian sống của Access Token đang được cấu hình bằng biến:

```java
private final long ACCESS_TOKEN_EXPIRATION_MS = TimeUnit.SECONDS.toMillis(30); // 30 giây
```

Dòng code này có nghĩa là Access Token chỉ tồn tại trong **30 giây**.

Khi người dùng đăng nhập thành công, hệ thống tạo ra một Access Token. Token này được gửi kèm trong các request tiếp theo để truy cập tài nguyên bảo vệ như thông tin cá nhân, giỏ hàng, đơn hàng.

Trong hàm `generateAccessToken`, thời gian hết hạn được tính như sau:

```java
Date now = new Date();
Date expiryDate = new Date(now.getTime() + ACCESS_TOKEN_EXPIRATION_MS);
```

Vì `ACCESS_TOKEN_EXPIRATION_MS` chỉ bằng **30 giây**, nên `expiryDate` sẽ là thời điểm hiện tại cộng thêm 30 giây.

Sau 30 giây, khi người dùng tiếp tục gửi request, hàm `validateToken` sẽ kiểm tra token:

```java
Jwts.parser().setSigningKey(SECRET_KEY).parseClaimsJws(token);
```

Nếu token đã hết hạn, thư viện JWT sẽ ném ra exception, làm cho hàm `validateToken` trả về `false`.

```java
catch (Exception e) {
    return false;
}
```

Kết quả là hệ thống coi Access Token không hợp lệ và yêu cầu người dùng đăng nhập lại.

Nguyên nhân gốc rễ của vấn đề là: **thời gian hết hạn của Access Token bị cấu hình sai**. Yêu cầu nghiệp vụ là Access Token phải có thời hạn **15 phút**, nhưng code hiện tại lại thiết lập chỉ **30 giây**.

---
