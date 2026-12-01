# Android APK cho E-Learning Learner

Workflow **Android APK Release** tự chạy khi có commit mới trên nhánh `main`; cũng có thể chạy thủ công bằng **Actions → Android APK Release → Run workflow** trên `main`. Mỗi lần chạy sẽ cài dependencies bằng `npm ci`, tạo native Android project bằng Expo prebuild, rồi build APK `arm64-v8a`.

Workflow tạo GitHub Release mới theo dạng `v<app-version>-build.<run-number>` (lần chạy lại sẽ có thêm attempt), đính kèm APK và file SHA-256, đồng thời upload hai file đó thành workflow artifact trong 14 ngày. Tải bản phát hành tại tab **Releases** của repository này; link bản mới nhất cũng có trong **Job summary** của workflow run.

## Cấu hình API

Trước khi chạy workflow, thêm **Actions repository variable**:

1. Mở **Settings → Secrets and variables → Actions → Variables**.
2. Chọn **New repository variable**.
3. Đặt tên `EXPO_PUBLIC_API_URL` và giá trị là API base URL mà bản build có thể truy cập, ví dụ URL backend production kết thúc ở `/api`.

Workflow sẽ dừng sớm nếu biến này chưa được đặt. Đây là biến public và URL sẽ được đóng gói trong ứng dụng; không lưu credential hoặc secret trong biến này. Endpoint production không được hard-code trong repository.

## Ký APK bằng keystore riêng (tùy chọn)

Nếu chưa cấu hình keystore, APK dùng preview signing và có thể cài đặt để kiểm thử. Để các bản phát hành giữ cùng một signing identity (cần thiết để cài bản mới đè lên bản cũ), tạo keystore một lần và giữ file/mật khẩu an toàn:

```powershell
keytool -genkeypair -v -storetype PKCS12 -keystore learner-release.p12 -alias learner-mobile -keyalg RSA -keysize 2048 -validity 10000
[Convert]::ToBase64String([IO.File]::ReadAllBytes("learner-release.p12")) | Set-Clipboard
```

Thêm đủ bốn **Repository secrets** tại **Settings → Secrets and variables → Actions → Secrets**:

- `ANDROID_KEYSTORE_BASE64`: nội dung Base64 trong clipboard.
- `ANDROID_KEYSTORE_PASSWORD`: mật khẩu keystore.
- `ANDROID_KEY_ALIAS`: `learner-mobile` (hoặc alias bạn đã chọn).
- `ANDROID_KEY_PASSWORD`: mật khẩu key; nếu trùng mật khẩu keystore, nhập lại cùng giá trị.

Hoặc không cấu hình secret nào để dùng preview signing. Nếu chỉ cấu hình một phần, workflow sẽ báo lỗi thay vì phát hành APK với chữ ký không mong muốn. Không commit keystore hoặc mật khẩu vào repository.
