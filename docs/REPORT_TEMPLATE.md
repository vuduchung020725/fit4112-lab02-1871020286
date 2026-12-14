# FIT4112 – Lab 3: Báo cáo phân cụm khách hàng

**Họ tên / MSSV:** Vũ Đức Chung – 1871020286  
**Lớp:** HTTT 18-01  
**Lộ trình:** Foundation (`TRACK = "FOUNDATION"`)  
**Nguồn dữ liệu:** `retail_transactions_demo.csv` (dữ liệu giả lập mặc định)  
**Repo bài làm:** https://github.com/vuduchung020725/fit4112-lab02-1871020286

## 1. Đặc trưng khách hàng
- **Số dòng giao dịch trước/sau làm sạch:** `933` / `928` dòng (loại `5` dòng lỗi có chủ ý: `C799999` hóa đơn hủy và `Quantity = -1`, `799998` có `Quantity = -2`, `799997` có `UnitPrice = 0`, `799996` thiếu `CustomerID`, `799995` ở `France`).
- **Số khách hàng:** `96` khách hàng duy nhất (`CustomerID`).
- **Giải thích:** **Recency** là số ngày từ lần mua gần nhất đến ngày tham chiếu (nhỏ = mới mua gần đây); **Frequency** là số hóa đơn mua hàng duy nhất (`nunique(InvoiceNo)`, không đếm theo số dòng); **Monetary** là tổng chi tiêu hợp lệ (`Quantity × UnitPrice`).
- **Ngày tham chiếu để tính Recency:** `2026-07-01` (cố định để đảm bảo tái lập).

## 2. Cấu hình K-Means và lựa chọn k
- **Biến đổi đặc trưng:** `log1p + StandardScaler` (`np.log1p` nén độ lệch phải rồi chuẩn hóa về trung bình 0, độ lệch chuẩn 1).
- **Vì sao phải chuẩn hóa:** Ba biến RFM có thang đo rất khác nhau (`Monetary` `31.50–3,418.56` với `std = 1,291.40`, trong khi `Frequency` `2–9` với `std = 2.65` và `Recency` `3–157`). Nếu dùng trực tiếp với khoảng cách Euclidean, `Monetary` sẽ lấn át hoàn toàn `Recency` và `Frequency`.
- **Các k đã thử:** `k = 2, 3, 4` (`random_state=42`, `n_init=10`).
- **k chọn:** **`k = 4`** (`log1p+scaler`).

| Cấu hình đặc trưng | k | Silhouette | Cụm nhỏ nhất (khách) | Ghi chú |
|---|---:|---:|---:|---|
| `log1p+scaler` | 2 | 0.590 | 48 | Mới tách 2 nhóm lớn (`48 / 48`), còn gộp hành vi |
| `log1p+scaler` | 3 | 0.694 | 24 | Tốt hơn nhưng vẫn còn 1 cụm lớn `48` khách |
| `log1p+scaler` | 4 | 0.823 | 24 | Silhouette cao nhất, 4 cụm cân bằng (`24` khách/cụm) |

**Vì sao chọn k/cấu hình này:** Tại `k = 4`, Silhouette đạt cao nhất (`0.823`), không sinh cụm quá nhỏ (mỗi cụm đều có `24` khách ≥ 5) và tách biệt rõ cả 4 nhóm theo chiều *mới mua / lâu chưa mua* kết hợp *giá trị cao / thấp*.

## 3. Phân khúc khách hàng

| Cụm (ID) | Số khách | Recency trung vị | Frequency trung vị | Monetary trung vị | Tên nhóm đề xuất |
|---:|---:|---:|---:|---:|---|
| 2 | 24 | 8.0 | 8.0 | 3,049.44 | Khách hàng VIP / Trung thành giá trị cao |
| 1 | 24 | 100.0 | 6.0 | 576.30 | Khách từng mua tốt – Nguy cơ rời bỏ |
| 0 | 24 | 16.0 | 2.0 | 35.40 | Khách mới / Mua gần đây giá trị thấp |
| 3 | 24 | 150.0 | 2.0 | 35.40 | Khách ít tương tác / Ngủ đông giá trị thấp |

**Lưu ý:** Nhãn `0/1/2/3` chỉ là định danh ngẫu nhiên (ở đây `Cluster 2` mới là nhóm giá trị cao nhất, còn `Cluster 0` có chi tiêu thấp); mọi đánh giá đều dựa trên giá trị RFM gốc.

## 4. Hai đề xuất và giới hạn
1. **Nhóm Khách hàng VIP (`Cluster 2`):** Đề xuất chương trình chăm sóc ưu tiên (ưu đãi thành viên, miễn phí giao hàng, gợi ý combo `Luxury Decor + Premium Bundle + Gift Set`), vì nhóm này chiếm `25%` khách hàng nhưng mua rất gần đây (`Recency = 8.0` ngày), đều đặn (`Frequency = 8.0` đơn) và chi tiêu vượt trội (`Monetary = 3,049.44`).
2. **Nhóm Nguy cơ rời bỏ (`Cluster 1`):** Đề xuất chiến dịch tái kích hoạt có thời hạn (email/voucher cá nhân hóa cho nhóm hàng `Desk Organizer` và `Office Essentials`), vì họ từng có tần suất và chi tiêu khá tốt (`Frequency = 6.0`, `Monetary = 576.30`) nhưng đã `100.0` ngày chưa quay lại.

**Giới hạn phân tích:** `retail_transactions_demo.csv` là dữ liệu giả lập nhỏ (`96` khách hàng) chỉ minh họa phương pháp, không phản ánh khách hàng thật; kết quả phân cụm thay đổi theo ngày tham chiếu RFM (`2026-07-01`) và Silhouette cao (`0.823`) không đồng nghĩa chiến dịch thực tế chắc chắn tăng doanh thu nếu chưa kiểm chứng A/B.
