# Ma Trận Triết Học Biện Chứng v2.2

Ứng dụng web trắc nghiệm đơn file (`index.html`, chạy hoàn toàn cục bộ trên trình duyệt, không phụ thuộc CDN hay máy chủ ngoài) nhằm khảo sát thiên hướng thế giới quan triết học qua **9 trục cốt lõi** (`27` tiểu khía cạnh), **2 mô-đun có điều kiện** (`M1` Tôn giáo, `M2` Mỹ học), **53 trường phái thuần tính điểm**, **163 hồ sơ triết gia** và **220 câu hỏi chuyên sâu** qua **5 chặng**.

- **Phiên bản mới nhất (v2.2):** https://hien070807rise-glitch.github.io/dialectical-worldview-matrix/
- **Bản lưu trữ v1.0 (5 trục, 12 trường phái, 35 triết gia, 34 câu hỏi):** https://hien070807rise-glitch.github.io/dialectical-worldview-matrix/v1.html

## Tính năng chính (v2.2)

- **Chế độ chuyên sâu duy nhất (`220` câu hỏi, `5` chặng xen kẽ):** Thang đo Likert 5 nấc không chọn sẵn (`-2` đến `+2`, điểm trung lập trọng số `0,5`) đi kèm 2 lối thoát biện chứng (*Phụ thuộc ngữ cảnh / định nghĩa* và *Chưa có lập trường / Chưa quen khái niệm*, loại khỏi mẫu số).
- **Hệ thống phân loại 2 lớp:** 53 trường phái thuần chấm điểm (`163` hồ sơ triết gia, `134` mệnh đề phủ quyết) tách riêng với 10 nhãn truyền thống địa–lịch sử / chuyên đề (bao gồm `Truyền thống Triết học Việt Nam`: Trần Nhân Tông, Nguyễn Trãi, Lê Quý Đôn, Phan Châu Trinh, Trần Đức Thảo).
- **Bảng kết quả *Bản đồ trước khi gán nhãn*:** Thanh niềm tin 4 tầng, 9 thanh trục kèm 3 chấm tiểu khía cạnh, Luận đề chính–phụ–tự nhận 3 lớp, **Radar 9 trục vẽ bằng SVG thuần**, **Bản đồ PCA 2D/3D tương tác bằng Canvas thuần**, phát hiện điểm căng thẳng 4 loại, chất vấn biện chứng (*Stress-Test*) và 3 mục nhật ký phản tư lưu cục bộ.
- **Lưu tiến độ, so sánh bạn bè & xuất thẻ PNG:** Hỗ trợ lưu/nối lại qua nhiều phiên bằng mã `#save2=...`, chồng lớp so sánh trực tiếp với bạn bè qua `#cmp2=...`, và xuất thẻ kết quả PNG ngoại tuyến.
- **Khám phá 3 tab minh bạch:** Giải mã toàn bộ `220` câu hỏi, Từ điển bách khoa 2 lớp, và Báo cáo phương pháp luận công bố trung thực chỉ số kiểm định (đồng thuận mù tiền trọng tài `Pearson r = 0,8331`, trọng tài `950/950` bất đồng, hậu trọng tài `0,9281 / 0,9186`, mô phỏng Monte Carlo `10.000` hồ sơ `Top-1 = 99,62%`).
- **Tối ưu trải nghiệm đọc:** Phím tắt `1–5` / `6–7` / phím mũi tên, chú giải thuật ngữ tại chỗ, ngăn kéo *Đường đi*, tự động lưu vào `localStorage`, và chuyển đổi nền tối Charcoal ↔ nền sáng Giấy ấm.

## Chạy cục bộ (Localhost)

Tải tệp `index.html` về mở trực tiếp trên trình duyệt hoặc chạy:

```bash
python -m http.server 8000
```

*Lưu ý giới hạn: Ma trận này là công cụ phản tư triết học khám phá dựa trên mô hình lý thuyết và mô phỏng tổng hợp, không phải bài kiểm tra tâm trắc lâm sàng chuẩn hóa trên mẫu dân số lớn.*
