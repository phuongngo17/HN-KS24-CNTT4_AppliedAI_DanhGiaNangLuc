# Bài làm Applied AI

Họ tên:Ngô Thị Hoài Phương
Mã sinh viên:
Lớp:CNTT 4
Repository: https://github.com/phuongngo17/HN-KS24-CNTT4_AppliedAI_DanhGiaNangLuc
Công cụ AI đã dùng (ví dụ ChatGPT, Gemini, Claude, Copilot): Antigravity (Gemini)

## 1. Nhật ký dùng AI (Mục 4.4 – tối thiểu 5 dòng, mỗi dòng đủ 4 cột)

| # | Bạn hỏi / giao việc gì cho AI | AI trả lời / sinh ra gì (tóm tắt) | Bạn giữ, sửa hay bỏ – vì sao | Bạn kiểm chứng bằng cách nào (lệnh, test, kết quả) |
|---|---|---|---|---|
| 1 | Kiểm tra toàn bộ cấu trúc, công nghệ, lỗi hiện có và khả năng build của dự án JobMatch | AI liệt kê cấu trúc gói `job`, `application`, `common`, `ai` (trống), phát hiện `gradlew.bat` lỗi `-classpath ""` và xác định 3 lỗi B1, B2, B3 | Giữ phần phân tích và đối chiếu trực tiếp với source code `JobRepository`, `ApplicationService` | Chạy `java -jar gradle\wrapper\gradle-wrapper.jar clean build` -> `BUILD SUCCESSFUL` |
| 2 | Sửa lỗi B1 (`GET /api/jobs?skill=...` không tìm được kỹ năng) | AI đề xuất sửa `JobRepository.search` từ `j.skills = :skill` sang `lower(j.skills) like lower(concat('%', :skill, '%'))` | Giữ nguyên vì xử lý được chuỗi con và không phân biệt hoa/thường, giữ nguyên phân trang và lọc `level` | Viết test `b1_locSkillKhongPhanBietHoaThuongVaChuoiCon` trong `InternBugFixTest.java`, chạy trước khi sửa (FAIL) và sau khi sửa (PASS) |
| 3 | Sửa lỗi B2 (`GET /api/jobs` trả cả tin `CLOSED`) | AI đề xuất thêm `j.status = 'OPEN'` vào câu `@Query` `JobRepository.search` | Giữ nguyên vì không ảnh hưởng `GET /api/jobs/{id}` (vẫn dùng `findById`) | Viết test `b2_chiHienThiTinOpenVaVanXemDuocChiTietTinClosed`, chạy trước khi sửa (FAIL) và sau khi sửa (PASS) |
| 4 | Sửa lỗi B3 (nộp hồ sơ vào tin `CLOSED` vẫn thành công) | AI đề xuất kiểm tra `!"OPEN".equalsIgnoreCase(job.getStatus())` trong `ApplicationService.apply` và ném `BusinessException(HttpStatus.CONFLICT, "JOB_CLOSED", ...)` | Giữ nguyên vì tận dụng `GlobalExceptionHandler` và đúng chuẩn `ApiError` | Viết test `b3_chanNopHoSoVaoTinClosedVaGiuDungHanhViKhac`, chạy trước khi sửa (FAIL) và sau khi sửa (PASS) |
| 5 | Triển khai Mục 4.2.1 (`PATCH /api/applications/{id}/status`) và quy tắc tự động đóng tin khi `HIRED` | AI tạo `UpdateApplicationStatusRequest` với `@Pattern`, bổ sung `updateStatus` trong `ApplicationService` kiểm tra luồng chuyển trạng thái hợp lệ và set `job.status = "CLOSED"` trong cùng transaction | Giữ nguyên vì dùng `BusinessException` (`INVALID_TRANSITION`), `GlobalExceptionHandler` trả đúng 400 `VALIDATION_FAILED`, 404 `NOT_FOUND`, 409 `INVALID_TRANSITION` | Chạy `HrAndStatsFeatureTest#muc421_capNhatTrangThaiHoSoVaTuDongDongTinKhiHired` và `muc421_kiemTraCacTruongHopLoiCapNhatTrangThai` -> PASS |
| 6 | Triển khai Mục 4.2.2 (`GET /api/jobs/{id}/applications?status=`) và Mục 4.2.3 (`GET /api/jobs/stats`) | AI tái sử dụng `findByJobIdOrderByAppliedAtAscIdAsc` cho 4.2.2 và viết 2 câu `@Query` gộp `GROUP BY` cho 4.2.3 kèm `JobStatsResponse` | Giữ nguyên vì tránh truy vấn N+1, giữ đúng thứ tự `appliedAt ASC, id ASC` và luôn trả đủ 4 cấp độ | Chạy `HrAndStatsFeatureTest#muc422_...` và `muc423_...` cùng `clean build` -> `BUILD SUCCESSFUL` |

## 2. Lỗi đã sửa (Mục 4.1)

| Lỗi | Nguyên nhân (tệp, dòng) | Cách sửa | Test chứng minh |
|---|---|---|---|
| B1 | Hiện tượng: `GET /api/jobs?skill=java` hoặc `sql` không trả về kết quả. Nguyên nhân: `JobRepository.java` (dòng 13-14) dùng so sánh bằng tuyệt đối `j.skills = :skill` trên chuỗi kỹ năng ngăn cách dấu phẩy và phân biệt hoa/thường. | Sửa `@Query` `search` trong `JobRepository.java` (dòng 14-15) thành `lower(j.skills) like lower(concat('%', :skill, '%'))`. | `InternBugFixTest#b1_locSkillKhongPhanBietHoaThuongVaChuoiCon` (`.\gradlew.bat test`: PASS, `BUILD SUCCESSFUL`). |
| B2 | Hiện tượng: `GET /api/jobs` trả về cả tin `CLOSED` (id=4). Nguyên nhân: `JobRepository.java` (dòng 13-15) không có điều kiện lọc `j.status = 'OPEN'`. | Thêm điều kiện `j.status = 'OPEN'` vào `@Query` `search` trong `JobRepository.java` (dòng 13); giữ nguyên `findById` cho `GET /api/jobs/{id}`. | `InternBugFixTest#b2_chiHienThiTinOpenVaVanXemDuocChiTietTinClosed` (`.\gradlew.bat test`: PASS, `BUILD SUCCESSFUL`). |
| B3 | Hiện tượng: `POST /api/jobs/{jobId}/applications` vẫn cho nộp hồ sơ vào tin `CLOSED`. Nguyên nhân: `ApplicationService.java` (dòng 24-37) chưa kiểm tra `job.getStatus()` trước khi kiểm tra trùng email và lưu hồ sơ. | Bổ sung kiểm tra `if (!"OPEN".equalsIgnoreCase(job.getStatus()))` trong `ApplicationService.java` (dòng 27-29), ném `BusinessException(HttpStatus.CONFLICT, "JOB_CLOSED", ...)` để `GlobalExceptionHandler` trả 409 `JOB_CLOSED`. | `InternBugFixTest#b3_chanNopHoSoVaoTinClosedVaGiuDungHanhViKhac` (`.\gradlew.bat test`: PASS, `BUILD SUCCESSFUL`). |

## 3. Tính năng AI POST /api/ai/match (Mục 4.3)

### Prompt hệ thống bạn dùng (dán nguyên văn)

### Bạn xử lý thế nào khi mô hình trả sai định dạng, bịa dữ liệu, hoặc dịch vụ lỗi

### Một lần AI (trợ lý lập trình) gợi ý sai và bạn phát hiện ra

## 4. Các API và kiểm thử đã triển khai (Mục 4.2)

- **4.2.1 (`PATCH /api/applications/{id}/status`)**: `ApplicationController.updateStatus`, `ApplicationService.updateStatus`, `UpdateApplicationStatusRequest`. Chấp nhận 4 trạng thái (`SUBMITTED`, `REVIEWING`, `REJECTED`, `HIRED`; sai trả `400 VALIDATION_FAILED`), kiểm tra luồng chuyển trạng thái hợp lệ (sai trả `409 INVALID_TRANSITION`), tự động chuyển `Job.status = CLOSED` trong cùng transaction khi hồ sơ chuyển sang `HIRED`.
- **4.2.2 (`GET /api/jobs/{id}/applications?status=`)**: `ApplicationController.listByJob`, `ApplicationService.listByJob`. Kiểm tra `job` tồn tại (`404 NOT_FOUND`), kiểm tra `status` hợp lệ nếu có (`400 BAD_REQUEST`), tái sử dụng `ApplicationRepository.findByJobIdOrderByAppliedAtAscIdAsc` để giữ đúng thứ tự `appliedAt ASC, id ASC`.
- **4.2.3 (`GET /api/jobs/stats`)**: `JobController.getStats`, `JobService.getStats`, `JobStatsResponse`, `JobRepository.countOpenJobsByLevel`, `ApplicationRepository.countApplicationsByLevel`. Trả đủ 4 cấp độ (`INTERN`, `FRESHER`, `JUNIOR`, `MIDDLE`) đúng thứ tự, không hardcode và không bỏ qua hồ sơ thuộc tin `CLOSED`.
- **4.2.4 (Kiểm thử tự động)**: Đã tạo `HrAndStatsFeatureTest.java` gồm 4 test mới (`muc421_capNhatTrangThaiHoSoVaTuDongDongTinKhiHired`, `muc421_kiemTraCacTruongHopLoiCapNhatTrangThai`, `muc422_layDanhSachHoSoTheoTinVaLocTheoStatus`, `muc423_thongKeTheoCapDoChinhXacVaKhongBoQuaHoSoTinClosed`). Toàn bộ test (gồm `TuKiemTraTest`, `InternBugFixTest`, `HrAndStatsFeatureTest`) đều PASS.
