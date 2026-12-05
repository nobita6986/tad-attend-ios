# HR chấm công — iOS Client (SwiftUI · Core ML SFace · ARKit)

Ứng dụng chấm công khuôn mặt on-device iOS của **CTCP TMDV & XNK Tân Ánh Dương**, kết nối trực tiếp hệ thống backend `https://chamcong.tananhduong.com.vn`.

> **Tài liệu bàn giao cho T1-iOS**: xem chi tiết tại [HANDOVER.md](./HANDOVER.md).

## Tính năng chính (v1.3.4 · build 10)
- **Nhận diện khuôn mặt on-device SFace (Core ML)**: chuyển đổi tự động từ OpenCV Zoo `face_recognition_sface_2021dec.onnx` sang `FaceEmbedding.mlpackage` trong CI (chạy trên Apple Neural Engine, độ tương đồng `cosine >= 0.999` và tương thích 100% với bản Android).
- **Liveness tự nhiên (ARKit)**: phát hiện chớp mắt hoặc quay nhẹ đầu ±9° theo hệ tọa độ tương đối với camera (trục portrait `columns.2.y`), tự động chụp lại tối đa 5 khung hình trong 3 giây.
- **GPS Geofencing & Xác thực trụ sở**:
  - Bắt buộc đứng tại trụ sở chi nhánh để gửi tọa độ GPS khi đăng ký thiết bị lần đầu (`POST /api/v1/devices/register`).
  - Kiểm tra bán kính Haversine trước khi gửi lượt chấm công (`POST /api/v1/attendance`).
- **Hàng đợi ngoại tuyến (`OfflineQueueStore`)**: tự động lưu lượt chấm công khi mất mạng (kèm `event_uuid` cố định chống trùng) và tự đẩy bù khi có mạng.
- **Giao diện chuẩn Apple HIG (iOS 16+)**: khung oval sinh trắc học, bàn phím PIN quản trị 6 chấm, ngôn ngữ giản dị cho lao động phổ thông, thẻ xanh + âm thanh chuông + giọng chào tiếng Việt (`AVSpeechSynthesizer`), cảnh báo rõ khi trùng khuôn mặt giữa 2 hồ sơ.

## Build & Tải `.ipa`
Dự án sử dụng **XcodeGen** (`project.yml`) và build tự động trên **GitHub Actions** (`.github/workflows/ios-ci.yml`):
```powershell
.\scripts\download-ipa.ps1
```
