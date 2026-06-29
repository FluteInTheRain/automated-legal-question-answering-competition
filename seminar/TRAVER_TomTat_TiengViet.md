# 📚 Tóm Tắt Bài Báo: TRAVER — Hệ Thống Gia Sư AI Dạy Lập Trình

> **Tên bài báo:** *Training Turn-by-Turn Verifiers for Dialogue Tutoring Agents: The Curious Case of LLMs as Your Coding Tutors*
> **Tác giả:** Jian Wang, Yinpei Dai, Yichi Zhang, Ziqiao Ma, Wenjie Li, Joyce Chai
> **Tổ chức:** Đại học Hong Kong Polytechnic & Đại học Michigan
> **Năm:** 2025

---

## 🗂️ MỤC LỤC

1. [Tóm tắt nhanh (Overview)](#1-tóm-tắt-nhanh)
2. [Bối cảnh & Vấn đề](#2-bối-cảnh--vấn-đề)
3. [Giải pháp: TRAVER](#3-giải-pháp-traver)
4. [Phương pháp đánh giá: DICT](#4-phương-pháp-đánh-giá-dict)
5. [Kết quả thực nghiệm](#5-kết-quả-thực-nghiệm)
6. [Kết luận & Hạn chế](#6-kết-luận--hạn-chế)

---

## 1. Tóm Tắt Nhanh

| Mục | Nội dung |
|-----|----------|
| **Vấn đề** | Làm thế nào để AI có thể đóng vai **gia sư lập trình** — chủ động hướng dẫn học viên giải quyết bài toán code phức tạp? |
| **Đề xuất** | Workflow mới tên **TRAVER** gồm 2 thành phần: Theo dõi kiến thức (Knowledge Tracing) + Xác minh từng lượt (Turn-by-Turn Verifier) |
| **Đánh giá** | Giao thức tự động **DICT** dùng sinh viên mô phỏng + kiểm tra code thực tế |
| **Kết quả** | TRAVER đạt tỉ lệ thành công cao hơn đáng kể so với các phương pháp khác |
| **Đóng góp chính** | Mở ra hướng nghiên cứu mới về *task-level tutoring* (dạy giải quyết bài toán thực tế, không chỉ truyền kiến thức) |

---

## 2. Bối Cảnh & Vấn Đề

### 2.1. Tại sao cần gia sư AI?

Gia sư cá nhân từ lâu đã được chứng minh là **một trong những cách học hiệu quả nhất**. Nghiên cứu cho thấy gia sư thông minh (ITS - Intelligent Tutoring Systems) có thể đạt hiệu quả tương đương gia sư người thật.

Với sự bùng nổ của các mô hình ngôn ngữ lớn (LLMs), cơ hội xây dựng hệ thống gia sư AI chất lượng cao hơn bao giờ hết.

### 2.2. Nghiên cứu trước đây làm gì?

Các nghiên cứu trước chủ yếu tập trung vào **truyền tải kiến thức**:
- Học ngoại ngữ
- Lý luận toán học
- Giáo dục khoa học

Tuy nhiên, những hướng này **chưa đủ** cho các tình huống đòi hỏi cả hiểu biết lẫn **ứng dụng thực tế** để giải bài toán cụ thể.

### 2.3. Vấn đề cụ thể: Gia sư lập trình

```
┌─────────────────────────────────────────────────────────┐
│                  BÀI TOÁN GIA SƯ LẬP TRÌNH               │
├─────────────────────────────────────────────────────────┤
│  GIA SƯ biết:                                           │
│   • Nhiệm vụ lập trình cần hoàn thành                   │
│   • Các dependency (thư viện, hàm liên quan)            │
│   • Các bước giải mẫu                                   │
│   • Code context của repository                         │
│                                                         │
│  HỌC VIÊN chỉ biết:                                     │
│   • Mô tả bài toán                                      │
│   • Một phần kiến thức (tùy trình độ)                   │
│                                                         │
│  MỤC TIÊU:                                             │
│   Gia sư hướng dẫn học viên qua đối thoại để           │
│   học viên tự viết được code ĐÚNG (pass unit test)     │
└─────────────────────────────────────────────────────────┘
```

### 2.4. Khó khăn là gì?

Các LLM sẵn có **thiếu 2 loại nền tảng (grounding)**:

- **Epistemic grounding** — Chuyên môn về kiến thức cụ thể của bài toán, không phải kiến thức chung chung
- **Communicative grounding** — Khả năng chủ động điều chỉnh cách giao tiếp phù hợp với trình độ từng học viên

---

## 3. Giải Pháp: TRAVER

**TRAVER** = **Tr**ace-**a**nd-**Ver**ify (Theo dõi & Xác minh)

Gồm 2 thành phần chính:

### 3.1. Thành phần 1: Knowledge Tracing (Theo dõi kiến thức)

**Mục đích:** Ước tính xem học viên đang hiểu đến đâu sau mỗi lượt hội thoại.

**Cách hoạt động:**

```
Kiến thức bài toán K  →  Tập các Knowledge Components (KCs)
                          KC1, KC2, ..., KCn
                          (mỗi KC là 1 dependency hoặc 1 bước giải)

Tại lượt t:
  Gia sư đánh giá từng KC:
    → KC_i: "Đã hiểu" ✅ hay "Chưa hiểu" ❌

  → Tập trung vào các KC còn thiếu trong lượt tiếp theo
```

**Ví dụ:**
- KC1: "Hiểu cách dùng `inner_outer` function" → ❌ Chưa biết → Gia sư giải thích
- KC2: "Biết cách tính `matchup_channels`" → ✅ Đã biết → Bỏ qua, không mất thời gian

### 3.2. Thành phần 2: Turn-by-Turn Verifier (Bộ xác minh từng lượt)

**Mục đích:** Chọn câu trả lời TỐT NHẤT trong số nhiều lựa chọn tại mỗi lượt.

**Cách hoạt động:**

```
Tại mỗi lượt hội thoại:

  Bước 1: Sinh ra N câu trả lời ứng viên (song song)
           r1, r2, r3, ..., rN

  Bước 2: Verifier chấm điểm mỗi câu
           v(r1) = 0.72, v(r2) = 0.45, v(r3) = 0.89, ...

  Bước 3: Chọn câu có điểm cao nhất
           → Chọn r3 (điểm 0.89)
```

**Công thức điểm thưởng (reward):**

Điểm tại lượt t được tính tích lũy, có tính đến:
- Tiến độ đã đạt được ở các lượt trước
- Khoảng cách còn lại đến cuối buổi học (lượt về sau được trọng số cao hơn)

**Huấn luyện Verifier:**
- Dùng mô hình **Mistral-7B** + thêm một lớp linear
- Fine-tune bằng LoRA (hiệu quả về tính toán)
- Nhãn: các hội thoại dẫn đến học viên code đúng = **dương tính**; ngược lại = **âm tính**

### 3.3. Sơ đồ tổng thể TRAVER

```
┌──────────────────────────────────────────────────────────────┐
│                     WORKFLOW TRAVER                          │
│                                                              │
│  Input: Nhiệm vụ T + Kiến thức K + Lịch sử hội thoại Ct    │
│                           │                                  │
│                           ▼                                  │
│          ┌────────────────────────────┐                      │
│          │   Knowledge Tracing (KT)   │                      │
│          │  Đánh giá từng KC:         │                      │
│          │  KC1 ✅, KC2 ❌, KC3 ❌ ...│                      │
│          └────────────────┬───────────┘                      │
│                           │ (biết KC nào còn thiếu)         │
│                           ▼                                  │
│          ┌────────────────────────────┐                      │
│          │   Sinh N câu trả lời       │                      │
│          │   (Parallel Sampling)      │                      │
│          │   r1, r2, ..., rN          │                      │
│          └────────────────┬───────────┘                      │
│                           │                                  │
│                           ▼                                  │
│          ┌────────────────────────────┐                      │
│          │   Verifier chấm điểm       │                      │
│          │   → Chọn r* tốt nhất       │                      │
│          └────────────────┬───────────┘                      │
│                           │                                  │
│                           ▼                                  │
│                    Câu trả lời tối ưu                        │
└──────────────────────────────────────────────────────────────┘
```

---

## 4. Phương Pháp Đánh Giá: DICT

**DICT** = **Di**alogue for **C**oding **T**utoring

Vì đánh giá bằng người thật tốn kém và chậm, nhóm tác giả xây dựng **giao thức tự động**:

### 4.1. Mô phỏng học viên ở 3 trình độ

| Trình độ | Kiến thức có sẵn | Đặc điểm |
|----------|-----------------|----------|
| **Thấp (Low)** | Không có gì ngoài mô tả bài toán | Người mới hoàn toàn |
| **Trung (Medium)** | ~50% dependencies (ngẫu nhiên) | Có nền tảng một phần |
| **Cao (High)** | ~50% dependencies + code context | Có kinh nghiệm |

> Mô hình học viên: **Mixtral-8x7B-Instruct** — được chọn vì dữ liệu training của nó kết thúc trước khi các bài toán test được tạo ra → tránh data leakage.

### 4.2. Quy trình đánh giá

```
PRE-TEST
  └── Học viên tự code trước khi học → đo baseline

TUTORING SESSION
  └── Gia sư & học viên hội thoại tối đa 8 lượt
      └── Dialogue Manager (góc nhìn toàn cục) quyết định khi nào dừng

POST-TEST
  └── Học viên code lại sau khi học
      └── Chạy unit test tự động → Đánh giá kết quả
```

### 4.3. Chỉ số đánh giá

**Recall@k**: Học viên nhớ được bao nhiêu % dependencies trong code?

**Pass@k**: Bao nhiêu % chương trình do học viên viết pass hết test cases?

**Tutoring Outcome Rate (∆%)**: Cải thiện tương đối so với trước khi học:

```
∆% = (Sau học - Trước học) / Trước học × 100%
```

---

## 5. Kết Quả Thực Nghiệm

### 5.1. So sánh các phương pháp

| Phương pháp | Pass Rate | ∆% Pass |
|-------------|-----------|---------|
| Pre-Test (trước học) | 21.2% | — |
| Vanilla GPT-4o | 38.7% | +82.8% |
| Self-Refine (GPT-4o) | 40.6% | +91.7% |
| TreeInstruct (GPT-4o) | 39.8% | +88.1% |
| **TRAVER (GPT-4o)** | **43.7%** | **+106.5%** |
| Oracle (cho full kiến thức) | 51.9% | +144.8% |

> **TRAVER đạt kết quả tốt nhất trong tất cả phương pháp**, vượt trội cả GPT-4o thông thường và các baseline mạnh khác.

### 5.2. Khả năng thích ứng với từng trình độ học viên

**Phát hiện quan trọng:** LLM thông thường khó thích nghi với **học viên cao cấp**!

- Học viên **trình độ thấp** → dễ dạy hơn (cần giải thích từ đầu)
- Học viên **trình độ cao** → khó dạy hơn (cần hướng dẫn tinh tế, đúng trọng tâm)
- Một số model thậm chí làm học viên cao cấp **tệ hơn** (∆%P < 0) vì dạy những thứ họ đã biết!

**TRAVER cải thiện đều ở tất cả trình độ**, thu hẹp khoảng cách với Oracle.

### 5.3. Phân tích Ablation Study

| Cấu hình | Pass Rate | ∆% Pass |
|----------|-----------|---------|
| TRAVER đầy đủ (GPT-4o) | **43.7%** | **+106.5%** |
| Bỏ Knowledge Tracing | 41.7% | +97.1% |
| Bỏ Verifier | 39.8% | +88.2% |

→ **Cả hai thành phần đều đóng góp**, Verifier có ảnh hưởng lớn hơn.

### 5.4. Inference-Time Scaling

Một tính chất thú vị của TRAVER: **càng sinh nhiều ứng viên, kết quả càng tốt!**

```
N = 1  câu ứng viên  →  Pass ~35%
N = 5  câu ứng viên  →  Pass ~36%
N = 10 câu ứng viên  →  Pass ~37%
N = 20 câu ứng viên  →  Pass ~39%

Mối quan hệ tuyến tính: R² = 0.983
```

> Điều này có nghĩa là có thể **đánh đổi tính toán lấy chất lượng** — bài toán quan trọng thì cho phép sinh nhiều ứng viên hơn.

### 5.5. Đánh giá của con người

Các chuyên gia đánh giá TRAVER vượt trội so với baseline về:

| Tiêu chí | TRAVER win | Baseline win | Hòa |
|----------|-----------|--------------|-----|
| **Tính chủ động (Proactivity)** | 42.2% | 26.7% | 31.1% |
| **Khả năng thích ứng (Adaptability)** | 40.0% | 33.3% | 26.7% |
| **Tính mạch lạc (Coherence)** | 24.4% | 25.6% | 50.0% |

---

## 6. Kết Luận & Hạn Chế

### ✅ Đóng góp của bài báo

1. **Định nghĩa bài toán mới**: Gia sư lập trình goal-driven và cá nhân hóa
2. **TRAVER workflow**: Kết hợp Knowledge Tracing + Turn-by-Turn Verifier hiệu quả
3. **DICT evaluation protocol**: Đánh giá tự động, có thể tái lập, tiết kiệm chi phí
4. **Inference-time scaling**: Chứng minh có thể cải thiện chất lượng bằng cách tăng tính toán lúc inference

### ⚠️ Hạn chế

- **Học viên mô phỏng ≠ học viên thật**: LLM đóng vai học viên không hoàn toàn phản ánh hành vi người thực
- **Chưa thử với người thật**: Cần human-in-the-loop evaluation trong tương lai
- **Phạm vi bài toán**: Tập trung vào Python, chưa thử ngôn ngữ khác

### 🔭 Hướng mở rộng

- Áp dụng TRAVER cho các lĩnh vực ngoài lập trình (toán học, khoa học...)
- Tích hợp đánh giá với người học thật
- Cải thiện mô hình mô phỏng học viên để gần với thực tế hơn

---

## 📖 Bảng Thuật Ngữ

| Thuật ngữ | Nghĩa |
|-----------|-------|
| **LLM** | Large Language Model — Mô hình ngôn ngữ lớn (như GPT-4, Claude...) |
| **ITS** | Intelligent Tutoring System — Hệ thống gia sư thông minh |
| **Knowledge Tracing (KT)** | Theo dõi quá trình học sinh tiếp thu kiến thức theo từng lượt |
| **Knowledge Component (KC)** | Một đơn vị kiến thức cụ thể cần nắm để hoàn thành bài toán |
| **Verifier** | Mô hình AI đánh giá chất lượng câu trả lời, chọn cái tốt nhất |
| **LoRA** | Kỹ thuật fine-tune nhẹ (Low-Rank Adaptation) — tiết kiệm bộ nhớ |
| **Pass@k** | Xác suất ít nhất 1 trong k chương trình được sinh ra là đúng |
| **Recall@k** | Tỉ lệ dependencies được nhắc đến trong k chương trình sinh ra |
| **Epistemic grounding** | Nền tảng về kiến thức chuyên môn cụ thể |
| **Communicative grounding** | Nền tảng giao tiếp thích ứng với người học |
| **Inference-time scaling** | Cải thiện kết quả bằng tăng tính toán lúc chạy (không cần train lại) |

---

*Tóm tắt được tạo bởi Claude • Bài báo gốc: arXiv:2502.13311v3*
