# File 3 - Tóm tắt và giải thích (Tiếng Việt, bản triển khai)

## Nguồn và phạm vi
- Nguồn đặc tả kỹ thuật chính: file-1-full-content.md.
- Mục tiêu của tài liệu này: giải thích cấu trúc bài toán và hướng triển khai thực tế theo góc nhìn kỹ sư AI cấp cao.

## 1) Bài toán thực chất là gì
Đây không phải bài toán phân loại văn bản đơn thuần. Hệ thống cần làm 4 việc cùng lúc:
1. Hiểu truy vấn vụ việc từ case_query.
2. Chủ động gọi API để lấy các đoạn nội dung vụ án liên quan.
3. Truy hồi điều luật phù hợp từ law corpus.
4. Dự đoán kết quả và nộp bằng chứng pháp lý theo đúng schema.

Tư duy đúng: xây một pipeline suy luận có truy hồi, không phải chỉ nạp query vào một mô hình và lấy nhãn.

## 2) Cấu trúc đầu vào, đầu ra và hợp đồng dữ liệu

### Đầu vào bắt buộc
- Mỗi mẫu có:
	- case_id
	- case_query

### Đầu ra nộp bài
- Tệp nộp gồm danh sách object, mỗi object theo case_id.
- Mỗi object cần:
	- case_id
	- prediction
	- law_evidence (danh sách luật, mỗi phần tử có law_id và aid)

### Lưu ý nhãn dự đoán
- Ở phần mô tả tổng quan có nhắc 4 nhãn.
- Ở phần submission/validation chỉ chấp nhận A_WIN và B_WIN.
- Khi triển khai, nên coi submission/validation là nguồn ràng buộc cuối cùng để tránh lỗi format.

## 3) Cấu trúc API và cách dùng đúng

### API cốt lõi
- Endpoint tìm đoạn vụ án:
	- POST /v1/case_segments/search
- Có cơ chế Bearer token.

### Ý nghĩa kiến trúc
- Case content không đưa thẳng toàn văn cho test set.
- Vì vậy chất lượng hệ thống phụ thuộc mạnh vào retrieval strategy qua API.

### Hệ quả kỹ thuật
- Cần cơ chế truy vấn nhiều vòng cho mỗi case.
- Cần theo dõi số lượt gọi API theo từng case để tối ưu điểm (vì có phạt).

## 4) Hàm điểm và điều gì quyết định thứ hạng

Điểm cuối:

FinalScore = 0.70 x OutcomeAccuracy + 0.20 x PenalizedCaseRecall + 0.10 x MicroLawF1

Diễn giải kỹ thuật:
- 70 phần trăm là đoán đúng bên thắng thua.
- 20 phần trăm là truy hồi đúng bằng chứng vụ án nhưng có phạt theo số lần gọi API.
- 10 phần trăm là truy hồi đúng điều luật trên toàn bộ tập.

Kết luận ưu tiên tối ưu:
1. Outcome classifier/reasoner phải chắc.
2. Retrieval evidence phải đúng trọng tâm.
3. Không spam API.

## 5) Cơ chế phạt API: điểm dễ mất nhất

Với mỗi case i:
- Không phạt đến ngưỡng 2 x m_i (m_i là số segment của case đó).
- Phạt tuyến tính trong khoảng (2 x m_i, 5 x m_i).
- Từ 5 x m_i trở lên: thành phần recall theo case về 0.

Ý nghĩa vận hành:
- Gọi API quá ít: thiếu bằng chứng, recall thấp.
- Gọi API quá nhiều: bị phạt mạnh, recall hữu hiệu thấp.
- Chiến lược tốt nhất là truy vấn có điều hướng và dừng sớm khi đủ bằng chứng.

## 6) Kiến trúc hệ thống khuyến nghị (thực dụng)

### Tầng 1: Query Planning
- Chuẩn hóa case_query.
- Trích thực thể pháp lý chính: chủ thể, tài sản, quan hệ tranh chấp, yêu cầu khởi kiện.
- Sinh tập truy vấn con theo giả thuyết pháp lý.

### Tầng 2: Case Retrieval Agent
- Gọi API theo vòng lặp.
- Mỗi vòng đánh điểm độ liên quan của segment mới.
- Dừng khi đạt ngưỡng phủ bằng chứng hoặc sắp chạm ngân sách API.

### Tầng 3: Law Retrieval
- Từ bằng chứng đã lấy, truy hồi law_id và aid liên quan.
- Rerank theo mức hỗ trợ cho lập luận thắng/thua.

### Tầng 4: Decision Engine
- Tổng hợp bằng chứng vụ án + điều luật.
- Suy luận nhãn prediction.
- Tạo law_evidence đúng schema nộp bài.

### Tầng 5: Validator trước khi nộp
- Kiểm tra đầy đủ mọi case_id.
- Không trùng case_id.
- prediction hợp lệ.
- law_evidence đúng kiểu dữ liệu.
- JSON parse được.

## 7) Những việc đội cần làm ngay

1. Chốt data contract nội bộ bám đúng schema nộp.
2. Viết wrapper chuẩn cho API, có logging theo case_id và số call.
3. Xây retrieval pipeline có budget controller theo từng case.
4. Thiết kế bộ đánh giá offline mô phỏng đủ 3 thành phần điểm.
5. Thêm bước kiểm tra format tự động trước khi xuất submission.
6. Chuẩn bị sẵn báo cáo tái lập: mô hình, cấu hình, prompt, hậu xử lý.

## 8) Ràng buộc thi đấu cần tuân thủ
- Tối đa 3 lần nộp mỗi ngày.
- Cấm mô hình proprietary/đóng.
- Chỉ dùng mô hình open-weight dưới 10B tham số.
- Không dùng bộ dữ liệu gán nhãn ngoài bị cấm theo điều lệ.

## 9) Checklist kỹ thuật trước mỗi lần submit
- Đủ số lượng dự đoán cho toàn bộ test set.
- Không sai tên trường.
- Không sai kiểu dữ liệu.
- law_id và aid hợp lệ.
- Theo dõi được số call API từng case để giải thích hiệu năng.
- Soát nhanh trade-off giữa Accuracy và Penalized Case Recall.

## 10) Tóm tắt điều hành
Muốn có điểm cao, hệ thống phải cân bằng 3 trục cùng lúc:
- Dự đoán đúng kết quả.
- Truy hồi đúng bằng chứng và điều luật.
- Giữ hiệu quả gọi API trong ngân sách để không bị phạt.

Nếu xem đây là bài toán agentic retrieval + legal reasoning có ràng buộc chi phí truy vấn, đội sẽ thiết kế đúng ngay từ đầu và tránh mất điểm do lỗi kiến trúc.
