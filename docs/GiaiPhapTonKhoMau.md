# GIẢI PHÁP QUẢN LÝ TỒN KHO CHẾ PHẨM MÁU TẠI CÁC BỆNH VIỆN NHẬN MÁU TỪ BV TRUYỀN MÁU HUYẾT HỌC

| Thông tin | Nội dung |
|---|---|
| Loại tài liệu | Đề xuất giải pháp (khái niệm + kiến trúc + lộ trình) |
| Phiên bản | 0.1 (bản nháp để thảo luận) |
| Ngày lập | 30/11/2026 |
| Mục tiêu chính | Biết **tồn kho thực tế theo thời gian thực** của từng chế phẩm máu, theo nhóm máu, tại từng bệnh viện đã đặt máu từ BV Truyền máu Huyết học (BTH) |
| Nền tảng đề xuất | Cùng nền tảng với QLTB-CNTT: .NET 10, ASP.NET Core, EF Core, SQL Server, SignalR, PWA |

---

## 1. Bài toán

### 1.1. Hiện trạng (giả định, cần xác nhận)

- BTH biết rõ **đã xuất** bao nhiêu đơn vị máu cho mỗi bệnh viện (BV) theo đơn dự trù/đặt máu.
- Sau khi giao, BTH **không thấy** túi máu đó đi đâu: đã truyền, còn trong tủ, đã huỷ do hết hạn/hỏng, hay được chuyển cho BV khác.
- Hệ quả:
  - Không biết BV còn bao nhiêu máu khi duyệt đơn mới → BV dễ đặt dư "để phòng", gây **hết hạn – huỷ bỏ** (tiểu cầu chỉ dùng được ~5 ngày).
  - Khi thiếu máu khu vực, không thể **điều phối** máu sắp hết hạn từ BV dư sang BV thiếu.
  - Báo cáo tồn kho của BV (nếu có) là thủ công, chậm, không đối chiếu được với số đã xuất.

### 1.2. Yêu cầu

| # | Yêu cầu | Ưu tiên |
|---|---|---|
| R1 | Tồn kho theo thời gian thực: BV × chế phẩm × nhóm ABO/Rh × hạn dùng | Bắt buộc |
| R2 | Theo dõi **từng túi máu** (không chỉ số lượng) từ lúc xuất khỏi BTH đến lúc kết thúc vòng đời | Bắt buộc |
| R3 | Cảnh báo sắp hết hạn, dưới mức tồn tối thiểu, BV lâu không cập nhật | Bắt buộc |
| R4 | Hiển thị tồn kho khi BTH duyệt đơn đặt máu mới | Bắt buộc |
| R5 | Gợi ý điều phối máu sắp hết hạn giữa các BV | Nên có |
| R6 | Giám sát nhiệt độ tủ trữ máu (chuỗi lạnh) | Tuỳ chọn |
| R7 | Báo cáo: tỉ lệ sử dụng, tỉ lệ huỷ theo nguyên nhân, số ngày dự trữ | Bắt buộc |

---

## 2. Ý tưởng cốt lõi

> **Tồn kho không được "nhập tay" mà được tính ra từ sự kiện của từng túi máu.**

1. **Đơn vị quản lý = túi máu**, định danh bằng mã vạch trên nhãn (mã túi/DIN + mã chế phẩm + nhóm máu + hạn dùng; theo chuẩn ISBT 128 nếu BTH đang dùng, hoặc mã nội bộ hiện hành).
2. Khi BTH xuất máu, hệ thống **tự ghi nhận** túi máu vào kho "đang vận chuyển" của BV nhận → BV **không phải nhập lại** danh sách.
3. Mỗi thao tác tại BV chỉ là **quét mã túi + chọn sự kiện** (nhận, phát cho bệnh nhân, truyền xong, hoàn kho, huỷ, chuyển BV khác).
4. Tồn kho thực tế = các túi đang ở trạng thái *Trong kho BV* hoặc *Đã dự trù cho bệnh nhân*, chưa có sự kiện kết thúc.
5. Mọi sự kiện được đẩy ngay lên màn hình giám sát (SignalR) → **thời gian thực**.
6. Túi quá hạn dùng mà chưa có sự kiện kết thúc → hệ thống **tự đánh dấu "Quá hạn – chưa xử lý"** để không bị tính là tồn dùng được, và nhắc BV xác nhận huỷ.

### 2.1. Vòng đời một túi máu

```
 [BTH xuất kho] ──► ĐANG VẬN CHUYỂN ──(BV quét nhận)──► TRONG KHO BV
                         │                                   │
                         └─(BV từ chối/trả)──► TRẢ VỀ BTH    ├─(phát cho BN)──► ĐÃ PHÁT ──(truyền xong)──► ĐÃ TRUYỀN  ■
                                                             │                     │
                                                             │                     └─(hoàn kho đúng quy định)──► TRONG KHO BV
                                                             ├─(dự trù cho BN/đã phản ứng chéo)──► ĐÃ GIỮ CHỖ ──► (phát / nhả)
                                                             ├─(chuyển BV khác)──► ĐANG VẬN CHUYỂN (BV mới)
                                                             ├─(huỷ: hết hạn, vỡ, nhiễm, sai nhiệt độ…)──► ĐÃ HUỶ  ■
                                                             └─(quá hạn, chưa xử lý)──► QUÁ HẠN – CHỜ XÁC NHẬN
■ = trạng thái kết thúc
```

**Tồn dùng được** = TRONG KHO BV (+ ĐÃ GIỮ CHỖ, hiển thị riêng) có hạn dùng > hiện tại.

---

## 3. Thu thập dữ liệu từ BV – 3 mức kết nối

Các BV có mức độ tin học hoá khác nhau, nên giải pháp hỗ trợ cả 3 mức, BV có thể nâng dần:

| Mức | Cách kết nối | Độ trễ | Phù hợp |
|---|---|---|---|
| **M1 – Tích hợp** | Phần mềm ngân hàng máu/LIS/HIS của BV gọi API của BTH (REST/JSON, có thể theo HL7 FHIR) hoặc BTH nhận webhook khi BV phát/truyền/huỷ máu | Giây | BV lớn đã có phần mềm quản lý ngân hàng máu |
| **M2 – Ứng dụng của BTH** | BTH cấp ứng dụng web/PWA chạy trên điện thoại/máy tính tại khoa xét nghiệm – ngân hàng máu BV; quét mã vạch bằng camera hoặc súng quét | Giây | Đa số BV, không cần sửa phần mềm của BV |
| **M3 – Đối chiếu định kỳ** | BV tải file Excel/CSV theo mẫu (danh sách túi đã truyền/huỷ) hoặc kiểm kê cuối ngày bằng quét toàn bộ tủ | Giờ – ngày | BV nhỏ, giai đoạn chuyển tiếp |

Mỗi BV có **"độ tươi dữ liệu"** (thời điểm cập nhật gần nhất) hiển thị cạnh số tồn, để người xem biết số liệu đáng tin đến đâu.

### 3.1. Kiểm kê đối chiếu (bắt buộc với mọi mức)

- Định kỳ (VD: mỗi ngày với tiểu cầu, mỗi tuần với hồng cầu/huyết tương) BV quét toàn bộ túi trong tủ.
- Hệ thống so sánh: **khớp / thiếu** (hệ thống có, tủ không có → chưa khai báo truyền/huỷ) / **thừa** (tủ có, hệ thống không có → nhận không qua BTH hoặc chưa quét nhận).
- Chênh lệch phải được BV giải trình, tạo sự kiện bù. Đây là cơ chế giữ cho số tồn "thực tế" không bị trôi.
- Tái sử dụng logic kiểm kê bằng QR/mã vạch và chế độ quét khi mạng chập chờn đã có trong QLTB-CNTT (GĐ2, GĐ4).

---

## 4. Kiến trúc đề xuất

```
                 ┌──────────────────────────── BV Truyền máu Huyết học ───────────────────────────┐
                 │                                                                                 │
 Phần mềm quản lý│   ┌──────────────┐     ┌──────────────────────────────┐     ┌────────────────┐  │
 ngân hàng máu ──┼──►│ Bộ đồng bộ   │────►│  DỊCH VỤ TỒN KHO MÁU          │────►│ Màn hình giám  │  │
 BTH (xuất kho)  │   │ phiếu xuất   │     │  - Sổ sự kiện túi máu         │     │ sát (SignalR)  │  │
                 │   └──────────────┘     │  - Tính tồn (bảng tổng hợp)   │     │ Điều phối, duyệt│ │
                 │                        │  - Quy tắc cảnh báo           │     │ đơn, báo cáo   │  │
                 │                        │  - API /api/v1/mau (khoá API) │     └────────────────┘  │
                 │                        └───────▲───────────▲──────────┘                          │
                 └────────────────────────────────┼───────────┼─────────────────────────────────────┘
                                   HTTPS + khoá API│           │HTTPS + đăng nhập (2FA)
                       ┌───────────────────────────┘           └───────────────────────┐
              ┌────────┴─────────┐                                         ┌───────────┴──────────┐
              │ BV mức M1: HIS/  │                                         │ BV mức M2/M3: PWA     │
              │ LIS gọi API      │                                         │ quét mã, tải Excel    │
              └──────────────────┘                                         └──────────────────────┘
                     (Tuỳ chọn) Cảm biến nhiệt độ tủ máu ──MQTT/HTTP──► Dịch vụ tồn kho
```

### 4.1. Thành phần

| Thành phần | Mô tả | Tái sử dụng từ QLTB-CNTT |
|---|---|---|
| Bộ đồng bộ phiếu xuất | Đọc phiếu xuất máu từ phần mềm ngân hàng máu của BTH (API, view CSDL hoặc file) → tạo túi máu ở trạng thái ĐANG VẬN CHUYỂN | Mẫu webhook, nhập Excel |
| Sổ sự kiện (event log) | Bảng chỉ ghi thêm, không sửa/xoá; mỗi sự kiện có người thực hiện, thiết bị, IP, thời điểm quét, thời điểm nhận | Nhật ký không sửa/xoá (GĐ6.4) |
| Bảng tồn tổng hợp | Cập nhật ngay trong cùng giao dịch khi ghi sự kiện; truy vấn tồn tức thì không cần cộng dồn | Thẻ kho (GĐ3) |
| API cho BV | REST, khoá API theo BV, giới hạn IP, giới hạn tần suất, nhật ký gọi; gửi sự kiện theo lô, có khoá chống trùng (idempotency key) | API `/api/v1` (GĐ4) |
| PWA cho BV | Quét mã vạch camera/súng quét, chạy được khi mất mạng ngắn (lưu tạm, tự đồng bộ, giữ đúng giờ quét) | PWA + kiểm kê offline (GĐ4) |
| Cảnh báo | Chuông, email, Zalo OA, Telegram; quy tắc cấu hình được | Quy tắc cảnh báo (GĐ5) |
| Báo cáo | PDF đúng thể thức, Excel, gửi định kỳ | BC01–BC07 (GĐ5) |

### 4.2. Mô hình dữ liệu chính

| Bảng | Trường chính |
|---|---|
| `BenhVien` | Mã, tên, tuyến, mức kết nối (M1/M2/M3), đầu mối liên hệ, khoá API |
| `TuTruMau` | BV, tên tủ, loại (2–6 °C / ≤ −25 °C / 20–24 °C lắc), cảm biến |
| `ChePham` (danh mục) | Mã chế phẩm, tên (khối hồng cầu, huyết tương tươi đông lạnh, khối tiểu cầu, tủa lạnh…), thể tích, điều kiện bảo quản, hạn dùng chuẩn |
| `DonDatMau` | BV, ngày, người đặt, dòng (chế phẩm, nhóm máu, số lượng), trạng thái duyệt, **ảnh chụp tồn tại thời điểm duyệt** |
| `PhieuXuatMau` | Số phiếu BTH, đơn đặt, BV nhận, thời điểm xuất, người giao |
| `TuiMau` | Mã túi (DIN), mã chế phẩm, ABO, Rh, thể tích, ngày lấy, **hạn dùng**, phiếu xuất, BV hiện tại, tủ, **trạng thái hiện tại** |
| `SuKienTuiMau` | Túi, loại sự kiện, BV, thời điểm xảy ra, thời điểm ghi nhận, nguồn (API/PWA/Excel/Hệ thống), lý do huỷ, mã BN đã mã hoá (nếu cần), người thực hiện |
| `TonKhoTongHop` | BV × chế phẩm × ABO/Rh × nhóm hạn dùng → số lượng (cập nhật theo sự kiện) |
| `KiemKe`, `KiemKeChiTiet` | Phiên kiểm kê, túi quét được, kết quả khớp/thiếu/thừa, giải trình |
| `NhietDoTu` (tuỳ chọn) | Tủ, thời điểm, nhiệt độ, vượt ngưỡng |
| `MucTonToiThieu` | BV × chế phẩm × nhóm máu → tồn tối thiểu / tối đa |

---

## 5. Màn hình và chức năng

### 5.1. Phía BTH

1. **Bảng giám sát tồn kho toàn mạng lưới** (tự làm mới theo thời gian thực)
   - Ma trận: hàng = BV, cột = chế phẩm × nhóm máu (O+, A+, B+, AB+, Rh−); ô hiển thị số túi dùng được, tô màu theo **số ngày dự trữ** (tồn ÷ mức dùng bình quân/ngày).
   - Biểu tượng độ tươi dữ liệu (xanh < 1 giờ, vàng < 24 giờ, đỏ > 24 giờ).
   - Bấm vào ô → danh sách từng túi: mã, hạn dùng, tủ, trạng thái, lịch sử sự kiện.
2. **Máu sắp hết hạn**: danh sách theo BV, ngưỡng theo chế phẩm (VD: tiểu cầu ≤ 48 giờ, hồng cầu ≤ 7 ngày) → nút **đề xuất điều phối** sang BV có nhu cầu.
3. **Duyệt đơn đặt máu**: bên cạnh từng dòng đặt hiển thị tồn hiện tại của BV, mức dùng 7/30 ngày, tỉ lệ huỷ → căn cứ duyệt/điều chỉnh số lượng.
4. **Túi "mất dấu"**: túi đang vận chuyển quá X giờ chưa được nhận, túi quá hạn chưa xác nhận huỷ, chênh lệch kiểm kê chưa giải trình.
5. **Báo cáo**: tỉ lệ sử dụng/huỷ theo BV – chế phẩm – nguyên nhân, thời gian quay vòng, so sánh giữa các BV.

### 5.2. Phía BV nhận máu

1. **Nhận máu**: quét mã phiếu xuất → hệ thống liệt kê các túi; quét từng túi để xác nhận, ghi nhiệt độ khi nhận, chọn tủ.
2. **Phát máu / truyền máu**: quét túi → chọn *Phát cho BN* (mã BN nội bộ BV, không bắt buộc họ tên) → *Truyền xong* (hoặc *Hoàn kho*).
3. **Huỷ**: quét túi → chọn lý do (hết hạn, vỡ túi, sai nhiệt độ, tán huyết, nhiễm khuẩn, khác) → có thể đính kèm biên bản.
4. **Chuyển BV khác** (nếu BTH cho phép): túi chuyển sang ĐANG VẬN CHUYỂN của BV mới.
5. **Kiểm kê tủ**: quét liên tục tất cả túi trong tủ → xem khớp/thiếu/thừa → giải trình.
6. **Tồn kho của tôi** + đặt máu mới (đơn tự điền gợi ý theo mức tối thiểu và mức dùng).

---

## 6. Quy tắc cảnh báo gợi ý

| Cảnh báo | Điều kiện | Gửi cho |
|---|---|---|
| Sắp hết hạn | Hạn dùng còn ≤ ngưỡng theo chế phẩm | BV đang giữ túi; điều phối viên BTH |
| Quá hạn chưa xử lý | Quá hạn dùng, chưa có sự kiện kết thúc | BV; BTH (sau 24 giờ) |
| Dưới mức tối thiểu | Tồn dùng được < mức tối thiểu của BV × chế phẩm × nhóm | BV; điều phối viên BTH |
| Chưa xác nhận nhận máu | ĐANG VẬN CHUYỂN quá N giờ | BV; người giao BTH |
| BV im lặng | Không có sự kiện/đồng bộ quá 24 giờ trong khi còn tồn | Đầu mối BV; BTH |
| Chênh lệch kiểm kê | Có túi thiếu/thừa chưa giải trình sau 48 giờ | BV; BTH |
| Nhiệt độ tủ vượt ngưỡng (tuỳ chọn) | Ngoài khoảng cho phép quá X phút | BV (tức thì); BTH |
| Thiếu máu toàn mạng lưới | Tổng tồn nhóm máu X (vd O−) < ngưỡng | Lãnh đạo BTH |

---

## 7. Bảo mật, pháp lý

- Tuân thủ quy định chuyên môn về hoạt động truyền máu của Bộ Y tế hiện hành (lưu vết túi máu từ người hiến đến người nhận) — cần Khoa/Phòng chuyên môn BTH đối chiếu cụ thể.
- **Dữ liệu cá nhân (Nghị định 13/2023/NĐ-CP)**: BTH chỉ cần biết túi đã được truyền; nếu cần truy vết, chỉ lưu **mã BN của BV đã mã hoá (băm)**, họ tên/chẩn đoán ở lại hệ thống của BV.
- Mỗi BV chỉ thấy dữ liệu của mình; BTH thấy toàn mạng lưới theo vai trò.
- Bắt buộc HTTPS, xác thực 2 lớp cho tài khoản BV, khoá API theo BV, giới hạn IP, nhật ký mọi thao tác không sửa/xoá.
- Sự kiện đã ghi không được sửa; sai sót xử lý bằng **sự kiện điều chỉnh** có lý do và người duyệt.
- Hệ thống đặt tại BTH nhưng phải truy cập được từ Internet → đặt sau reverse proxy/WAF, tách khỏi mạng nội bộ HIS của BTH.

---

## 8. Chỉ số đo hiệu quả

| Chỉ số | Mục tiêu gợi ý |
|---|---|
| % túi đã xuất có vòng đời được đóng (truyền/huỷ/trả) | ≥ 98% sau 3 tháng |
| Độ trễ cập nhật trung vị (sự kiện xảy ra → hệ thống ghi nhận) | ≤ 15 phút (M1/M2) |
| % chênh lệch kiểm kê | ≤ 1% |
| Tỉ lệ huỷ do hết hạn tại BV | Giảm ≥ 30% so với trước triển khai |
| % đơn đặt máu được duyệt có xem tồn | 100% |

---

## 9. Lộ trình triển khai

| Giai đoạn | Thời gian (ước) | Nội dung |
|---|---|---|
| 0. Khảo sát | 2–3 tuần | Chuẩn mã vạch nhãn túi BTH; cách lấy phiếu xuất từ phần mềm ngân hàng máu BTH; khảo sát phần mềm và quy trình tại 5–10 BV nhận máu nhiều nhất; chốt danh mục chế phẩm, ngưỡng hạn, lý do huỷ |
| 1. MVP | 6–8 tuần | Đồng bộ phiếu xuất; PWA nhận – phát – truyền – huỷ – kiểm kê; bảng giám sát thời gian thực; cảnh báo sắp hết hạn/quá hạn/BV im lặng |
| 2. Thí điểm | 1–2 tháng | 3–5 BV; đo chỉ số mục 8; tinh chỉnh quy trình quét tại BV |
| 3. Mở rộng | 2–3 tháng | API tích hợp cho BV có phần mềm (M1); nhập Excel (M3); duyệt đơn có tồn kho; điều phối máu sắp hết hạn; báo cáo chuẩn |
| 4. Nâng cao | Tuỳ chọn | Cảm biến nhiệt độ tủ; dự báo nhu cầu theo mùa/ngày trong tuần; gợi ý số lượng đặt tự động |

---

## 10. Rủi ro và cách giảm thiểu

| Rủi ro | Giảm thiểu |
|---|---|
| BV không quét đủ sự kiện → tồn "ảo" | Kiểm kê định kỳ bắt buộc; tự đánh dấu quá hạn; chỉ số độ tươi dữ liệu; gắn việc duyệt đơn mới với việc BV cập nhật đầy đủ |
| Nhân viên BV quá tải | Mỗi thao tác chỉ 1 lần quét; quét liên tục nhiều túi; hỗ trợ súng quét USB; ưu tiên tích hợp M1 cho BV lớn |
| Nhãn túi không đọc được/không thống nhất | Chốt chuẩn mã vạch ở GĐ0; cho phép nhập tay mã túi có kiểm tra số kiểm (check digit) |
| BV nhận máu từ nguồn khác ngoài BTH | Cho phép khai báo túi ngoài nguồn (đánh dấu riêng), không tính vào số đã xuất của BTH |
| Mất mạng tại BV | PWA lưu tạm, đồng bộ lại, giữ thời điểm quét gốc |
| Lộ dữ liệu bệnh nhân | Không lưu định danh BN; chỉ mã băm |

---

## 11. Câu hỏi cần BTH xác nhận

1. BTH đang dùng phần mềm gì để quản lý ngân hàng máu/xuất máu? Có API hoặc CSDL để đọc phiếu xuất không?
2. Nhãn túi máu hiện theo chuẩn ISBT 128 hay mã nội bộ? Mã vạch 1D hay 2D?
3. Có bao nhiêu BV nhận máu, mức tin học hoá (bao nhiêu BV có phần mềm ngân hàng máu riêng)?
4. BTH có quyền/cơ chế yêu cầu BV báo cáo sử dụng máu không (văn bản, hợp đồng cung cấp máu)?
5. Có cho phép BV chuyển máu cho nhau không, hay phải trả về BTH?
6. Hệ thống sẽ là phân hệ trong ứng dụng hiện tại hay ứng dụng độc lập (khuyến nghị: **ứng dụng độc lập**, dùng chung nền tảng và thư viện, vì người dùng là bên ngoài BTH và cần đưa ra Internet)?
