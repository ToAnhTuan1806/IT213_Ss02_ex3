## 1. Tính toán chi phí cơ sở hàng ngày và hàng tháng (30 ngày)

### a. Thông số khối lượng dữ liệu đầu vào và đầu ra
- Số lượng hóa đơn xử lý mỗi ngày: 10,000 hóa đơn.
- Input token mỗi hóa đơn: 1,500 tokens.
- Output token mỗi hóa đơn: 500 tokens.

Tổng lượng token xử lý trong một ngày:
- **Tổng Input Tokens/ngày:** $10,000 \times 1,500 = 15,000,000\text{ tokens} = 15\text{ M tokens}$.
- **Tổng Output Tokens/ngày:** $10,000 \times 500 = 5,000,000\text{ tokens} = 5\text{ M tokens}$.

---

### b. Chi phí Mô hình A (Direct API - DeepSeek Chat)
- Đơn giá Input: $0.14 / 1M tokens.
- Đơn giá Output: $0.28 / 1M tokens.

**Tính toán chi phí:**
- Chi phí Input hàng ngày: $15\text{ M tokens} \times 0.14\text{ USD} = 2.10\text{ USD}$.
- Chi phí Output hàng ngày: $5\text{ M tokens} \times 0.28\text{ USD} = 1.40\text{ USD}$.
- **Tổng chi phí hàng ngày (Mô hình A):** $2.10 + 1.40 = 3.50\text{ USD/ngày}$.
- **Tổng chi phí hàng tháng (30 ngày):** $3.50\text{ USD} \times 30 = 105.00\text{ USD/tháng}$.

---

### c. Chi phí Mô hình B (API Aggregator - OpenRouter gọi Gemini 2.5 Flash - Trường hợp lý thuyết)
- Đơn giá Input: $0.075 / 1M tokens.
- Đơn giá Output: $0.30 / 1M tokens.

**Tính toán chi phí:**
- Chi phí Input hàng ngày: $15\text{ M tokens} \times 0.075\text{ USD} = 1.125\text{ USD}$.
- Chi phí Output hàng ngày: $5\text{ M tokens} \times 0.30\text{ USD} = 1.500\text{ USD}$.
- **Tổng chi phí hàng ngày (Mô hình B lý thuyết):** $1.125 + 1.500 = 2.625\text{ USD/ngày}$.
- **Tổng chi phí hàng tháng (30 ngày):** $2.625\text{ USD} \times 30 = 78.75\text{ USD/tháng}$.

---

## 2. Tính toán chi phí điều chỉnh của Mô hình B (Tính cả tỷ lệ lỗi và Retry)

### a. Khối lượng token phát sinh do Retry
- Tỷ lệ lỗi/mất kết nối: 0.5%.
- Tỷ lệ token đầu vào phát sinh thêm do retry: 5% tổng số token đầu vào hàng ngày.
- **Số Input Token phát sinh thêm mỗi ngày:** $15,000,000\text{ tokens} \times 5\% = 750,000\text{ tokens} = 0.75\text{ M tokens}$.
- **Tổng Input Tokens thực tế mỗi ngày:** $15\text{ M} + 0.75\text{ M} = 15.75\text{ M tokens}$.
- **Tổng Output Tokens thành công mỗi ngày:** Vẫn giữ nguyên $5\text{ M tokens}$ (do các request lỗi ngắt kết nối không tạo ra output tính phí hoàn chỉnh).

### b. Chi phí thực tế sau điều chỉnh
- Chi phí Input thực tế/ngày: $15.75\text{ M tokens} \times 0.075\text{ USD} = 1.18125\text{ USD}$.
- Chi phí Output thực tế/ngày: $5\text{ M tokens} \times 0.30\text{ USD} = 1.50000\text{ USD}$.
- **Tổng chi phí thực tế hàng ngày (Mô hình B):** $1.18125 + 1.50000 = 2.68125\text{ USD/ngày}$ (xấp xỉ $2.68\text{ USD/ngày}$).
- **Tổng chi phí thực tế hàng tháng (30 ngày - Mô hình B):** $2.68125\text{ USD} \times 30 = 80.4375\text{ USD/tháng}$ (xấp xỉ $80.44\text{ USD/tháng}$).

**Nhận xét tài chính:** Sau khi cộng thêm 5% chi phí retry do lỗi mạng, Mô hình B ($80.44/tháng) vẫn tiết kiệm hơn Mô hình A ($105.00/tháng) số tiền là **$24.56/tháng** (tương đương tiết kiệm ~23.4% ngân sách).

---

## 3. Phân tích kiến trúc và các yếu tố phi tài chính (Trade-offs)

Đứng dưới góc độ Kỹ sư giải pháp (Solution Architect), việc lựa chọn giữa Direct API và API Aggregator cần cân nhắc toàn diện các yếu tố kỹ thuật sau:

### a. Vendor Lock-in (Rủi ro ràng buộc nhà cung cấp)
- **Mô hình A (Direct API - DeepSeek):**
  - Rủi ro khóa chặt vào hệ sinh thái của một nhà cung cấp. Nếu cần đổi sang model khác (như OpenAI, Anthropic, Google), hệ thống phải sửa đổi cấu hình endpoint, authentication header và kiểm thử lại tính tương thích của SDK.
- **Mô hình B (Aggregator - OpenRouter):**
  - Giảm thiểu tối đa Vendor Lock-in. OpenRouter đóng vai trò như một lớp trừu tượng (Abstraction Layer) chuẩn hóa theo chuẩn OpenAI API. Việc chuyển đổi giữa Gemini, Claude, GPT hay DeepSeek chỉ cần thay đổi một chuỗi định danh model duy nhất trong cấu hình properties.

### b. Latency (Độ trễ xử lý)
- **Mô hình A (Direct API):**
  - Kết nối điểm-tới-điểm (Point-to-point) trực tiếp tới máy chủ DeepSeek, giảm bớt 1 bước chuyển tiếp mạng (network hop). Độ trễ mạng (Network Latency) thấp hơn từ 50ms - 150ms so với đi qua bên thứ ba.
- **Mô hình B (Aggregator):**
  - Request phải đi qua proxy trung gian của OpenRouter trước khi tới máy chủ Google, làm tăng độ trễ tổng thể.
  - *Đánh giá với bài toán:* Hệ thống phân tích hóa đơn của R-Logistics là dạng xử lý dữ liệu theo lô hoặc theo luồng nền (Asynchronous/Batch processing), do đó độ trễ thêm 100ms hoàn toàn không ảnh hưởng đến trải nghiệm người dùng cuối.

### c. SLA, Tính sẵn sàng và Cơ chế Fallback
- **Mô hình A (Direct API):**
  - Phụ thuộc hoàn toàn vào hạ tầng của DeepSeek. Nếu hạ tầng DeepSeek bị nghẽn (Rate Limit, Server Error 503), toàn bộ quy trình xử lý hóa đơn sẽ bị dừng trệ nếu không tự xây dựng hệ thống fallback phức tạp.
- **Mô hình B (Aggregator):**
  - OpenRouter hỗ trợ tính năng tự động chuyển đổi định tuyến (Auto-routing / Fallback). Khi một nhà cung cấp cụ thể bị gián đoạn, OpenRouter có thể tự động chuyển request sang provider dự phòng mà không làm đứt gãy luồng xử lý của hệ thống.

---

## 4. Bảng tổng hợp so sánh toàn diện

| Tiêu chí | Mô hình A: Direct API (DeepSeek) | Mô hình B: Aggregator (OpenRouter + Gemini) |
| :--- | :--- | :--- |
| **Chi phí hàng tháng (30 ngày)** | $105.00 | $80.44 (đã tính lỗi/retry) |
| **Vendor Lock-in** | Cao (dính chặt vào SDK/API của nhà cung cấp) | Rất thấp (dễ dàng đổi model qua 1 key cấu hình) |
| **Độ trễ mạng (Latency)** | Thấp (kết nối trực tiếp) | Cao hơn 50-150ms (qua proxy trung gian) |
| **Khả năng dự phòng (Fallback)** | Tự phát triển | Hỗ trợ sẵn cơ chế Auto-fallback giữa các provider |
| **Độ phức tạp tích hợp** | Tương đương | Tương đương (chuẩn REST/OpenAI) |

---

## 5. Kết luận & Quyết định giải pháp cho dự án lâu dài

**Quyết định lựa chọn: Mô hình B (OpenRouter + Gemini 2.5 Flash)** kết hợp với cơ chế Retry & Circuit Breaker tại tầng ứng dụng Spring Boot.

**Lý do lựa chọn:**
1. **Tối ưu chi phí:** Tiết kiệm hơn 23% chi phí vận hành hàng tháng cho doanh nghiệp.
2. **Khả năng xử lý JSON:** Gemini 2.5 Flash có tốc độ xử lý nhanh và khả năng xuất dữ liệu có cấu trúc (Structured JSON Output) rất ổn định và chính xác cho bài toán trích xuất hóa đơn logistics.
3. **Tính linh hoạt kiến trúc:** Giúp hệ thống của R-Logistics dễ dàng thích ứng với các thế hệ mô hình AI mới trong tương lai mà không cần tái cấu trúc mã nguồn.
