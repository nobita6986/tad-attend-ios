# Tài liệu bàn giao cho T1-iOS (`tad-attend-ios`)

> **Ngày bàn giao**: 01/12/2026  
> **Repository**: `https://github.com/nobita6986/tad-attend-ios` (tách độc lập từ monorepo `nobita6986/tad-attend`, bản mới nhất `v1.3.2` build `6` bao gồm toàn bộ các bản vá của PR #18)  
> **Backend Production**: `https://chamcong.tananhduong.com.vn` (repo backend riêng: `nobita6986/tad-attend`)

---

## 1. Vai trò & Phạm vi của T1-iOS

- **Phụ trách duy nhất**: Ứng dụng iOS native **TAD Attend** (`SwiftUI`, iOS 16+, `XcodeGen`, `Core ML`, `ARKit`, `CoreLocation`, `AVFoundation`).
- **Không tự ý sửa Backend / Database / VPS / Android**: Mọi nhu cầu thay đổi API backend hoặc cấu trúc DB phải đề xuất qua T0/Owner.
- **Quy trình PR & UAT bắt buộc**:
  1. Tạo nhánh tính năng từ `main`, cập nhật code + test trong `FaceAttendanceTests/FaceAttendanceTests.swift` và tăng `MARKETING_VERSION` / `CURRENT_PROJECT_VERSION` trong `project.yml`.
  2. Push nhánh, mở Pull Request (`gh pr create`) và chờ **iOS CI** (`Build iOS .ipa`) xanh 100%.
  3. Tải file `.ipa` artifact (`.\scripts\download-ipa.ps1 -Branch <branch>`) gửi Owner cài UAT trên iPhone thật.
  4. **Giữ PR ở trạng thái `OPEN`** — **TUYỆT ĐỐI KHÔNG tự ý merge** cho đến khi Owner hoàn tất UAT và ra lệnh merge.

---

## 2. Kiến trúc mã nguồn (`FaceAttendance/Sources/`)

| File | Trách nhiệm chính |
|---|---|
| `FaceAttendanceApp.swift` | Entry point SwiftUI app |
| `TADTheme.swift` | Design tokens Apple HIG Light/Dark, `CameraGuideOverlay` (oval sinh trắc học + vòng cung tiến độ), `PINPadView` (bàn phím PIN 6 chấm kèm haptic) |
| `ContentView.swift` | 3 tab: **Chấm công (Kiosk)** (ẩn hoàn toàn mã máy, hiện logo TAD + chi nhánh + pill vị trí + thẻ chúc mừng xanh), **Đăng ký khuôn mặt** (chọn NV có sẵn / tạo NV mới + thu 5 mẫu), **Cấu hình** (bắt buộc GPS trụ sở, kích hoạt tự động, mục *Cấu hình nâng cao* đóng gọn) |
| `RecognitionCoordinator.swift` | State machine Kiosk & Enrollment, liveness (chớp mắt hoặc quay đầu 9°, góc thẳng ±15°, smart retry 5 lần/3.2s), so khớp roster (`minMargin = 0.08`, báo riêng lỗi trùng 2 hồ sơ), kiểm tra geofence, gọi API, hàng đợi offline, âm thanh + giọng chào tiếng Việt (`AVSpeechSynthesizer`) |
| `FaceTrackingService.swift` | `ARSession` + `ARFaceTrackingConfiguration`: tính góc yaw **tương đối với camera theo trục dọc Portrait (`faceInCamera.columns.2.y`)** và đọc `eyeBlinkLeft`/`eyeBlinkRight` |
| `FaceEmbeddingEngine.swift` | Căn chỉnh 5 điểm mốc khuôn mặt Umeyama 2D (`112×112` RGB) khớp 100% với Android `FaceMath.kt`, chạy **Core ML `FaceEmbedding.mlmodelc`** theo đúng `multiArray.strides` (`sC`, `sH`, `sW`), chuẩn hóa L2 128 chiều |
| `LocationService.swift` | `CLLocationManager`, tính khoảng cách Haversine tới tọa độ trụ sở chi nhánh |
| `OfflineQueueStore.swift` | Lưu tạm lượt chấm công + ảnh JPEG khi mất mạng (giữ cố định `event_uuid` để chống ghi đúp trên backend) |
| `APIClient.swift` | Toàn bộ REST client HTTPS tới `/api/v1/*` |
| `Models.swift` | Codable DTOs + `AppError` tiếng Việt giản dị cho lao động phổ thông |
| `HardwareIDStore.swift` | Sinh & lưu cố định mã máy (`IOS-XXXX-...`) trong Keychain |
| `KeychainToken.swift` | Lưu / xóa Bearer device token trong Keychain (`DeviceTokenStore.save(_:)` trả về `Void`) |
| `AdminPIN.swift` | Lưu & xác thực SHA-256 PIN quản trị trong Keychain |

---

## 3. Pipeline AI Core ML & CI (`.github/workflows/ios-ci.yml`)

- **Model AI**: OpenCV Zoo **SFace** (`face_recognition_sface_2021dec.onnx`, SHA-256 `0ba9fbfa01b5270c96627c4ef784da859931e02f04419c829e83484087c34e79`) — **dùng chung không gian vector 128 chiều với bản Android**.
- Trong CI, bước `Convert OpenCV Zoo SFace ONNX -> Core ML` dùng **Python 3.11** (`onnx2torch` + `coremltools>=8.0`, FP16, `iOS16`) để chuyển sang `FaceAttendance/Resources/FaceEmbedding.mlpackage` và tự kiểm tra `cosine_vs_onnx >= 0.999` rồi **cache theo SHA-256** (`sface-coreml-v1-...`).
- **Quy tắc quan trọng khi sửa `FaceEmbeddingEngine.swift`**:
  - **KHÔNG BAO GIỜ** đổi thứ tự kênh RGB (`[0..255]` float32 NCHW) hoặc bỏ qua `multiArray.strides` (`sC`, `sH`, `sW`) — bỏ strides sẽ gây lỗi lệch pixel chéo trên Apple Silicon!
  - **KHÔNG BAO GIỜ** đổi trục yaw ARKit về `columns.2.x` — trong chế độ cầm dọc Portrait, `columns.2.y` mới là yaw trái/phải.
  - **KHÔNG BAO GIỜ** commit file `.onnx`, `.mlpackage`, `.p12`, `.mobileprovision` lên repo (repo đang `PUBLIC`).

---

## 4. Hợp đồng API Backend (`https://chamcong.tananhduong.com.vn/api/v1`)

| Endpoint | Auth | Ghi chú |
|---|---|---|
| `POST /devices/register` | Không | Body: `hardware_id`, `name?`, `device_model`, `latitude`, `longitude`, `gps_accuracy_meters`. Trả `status` (`pending`/`approved`), `nearest_branch`, `nearest_distance_meters`. |
| `POST /devices/activate` | Không | Body: `hardware_id`, `device_model`. Dùng để tự kích hoạt lại sau cài mới / polling duyệt. |
| `GET /device` | Bearer (>=40 ký tự) | Trả `device_id`, `name`, `direction`, `branch` (`latitude`, `longitude`, `allowed_radius_meters`, `enforce_geofence`), `model_id` (`sface`), `model_version` (`2021dec`), `embedding_dimensions` (`128`), `min_score` (`0.42`). |
| `GET /roster?model_id=&model_version=` | Bearer | Danh sách nhân viên thuộc chi nhánh của thiết bị đã có mẫu khuôn mặt (`id`, `code`, `full_name`, `gender`, `template[128]`). |
| `GET /enrollment-options` | Bearer | Trả `next_employee_code`, `shifts[]`, `employees[]` (`has_face`). |
| `POST /employees/enroll` | Bearer | `mode`: `"existing"` hoặc `"create"`, `consent_confirmed: true`, `embedding[128]`. |
| `POST /attendance` | Bearer | Multipart: `event_uuid`, `employee_id`, `captured_at` (ISO8601), `match_score`, `liveness_passed=1`, `liveness_method=arkit_head_turn`, `model_id`, `model_version`, `offline` (`0`/`1`), `latitude`, `longitude`, `gps_accuracy_meters`, `image` (JPEG ≤ 240KB). Trả `409` nếu lặp trong cooldown 60s. |

---

## 5. Điểm cần lưu ý khi UAT & Backlog phát triển tiếp cho T1-iOS

1. **Xác nhận UAT thực tế trên bản `v1.3.2` build `6`**:
   - Bản này vừa sửa lỗi `MLMultiArray` stride + trục ARKit Portrait yaw (`columns.2.y`) + thêm cảnh báo trùng 2 hồ sơ + lời chào âm thanh. Hãy kiểm tra lại với Owner sau khi cài thực tế trên iPhone.
   - Lưu ý nếu một số nhân viên trước đó từng đăng ký bằng bản cũ (trước `v1.3.1`), cần đăng ký lại 1 lần để ghi đè mẫu SFace chuẩn.
2. **Tối ưu tiếp theo (nếu Owner yêu cầu)**:
   - Thêm nút **Làm mới danh sách nhân viên (Đồng bộ)** nhỏ gọn trên màn hình Kiosk hoặc tự động làm mới định kỳ (VD mỗi 15 phút) khi máy chạy liên tục cả ngày.
   - Hỗ trợ chọn **giới tính (Nam/Nữ)** ngay trong form *Tạo nhân viên mới* trên tab Đăng ký (hiện `directEnroll` chưa gửi `gender`, nên lời chào mặc định là *"anh/chị"* đối với NV tạo mới từ iOS).
   - Bổ sung tùy chọn bật/tắt giọng đọc tiếng Việt trong *Cấu hình nâng cao* cho khu vực yên tĩnh.
   - Thêm unit test kiểm tra `FaceEmbeddingEngine.estimateSimilarityTransform` & `orderFiveLandmarks` trong `FaceAttendanceTests.swift` và chạy thêm bước `xcodebuild test` trên simulator trong CI nếu cần.
