# Memo quyết định · Antigravity IDE Agent trong rà soát & nộp bài CodeLab

- **Người viết / Người quyết định:** Tạ Tiến Dũng (`2A202603526`) — Nhóm trưởng `Nhom1ng` *(nhóm 1 người)*, lớp `Track 1`
- **Ngày:** `12/12/2026` · **Phân tích chi tiết:** [dashboard-v2.md](dashboard-v2.md)

## Quyết định: **SỬA** — đề xuất có điều kiện, chưa phải kết quả pilot

Tiếp tục dùng Antigravity IDE Agent nhưng **không giữ cách dùng hiện tại**. Bổ sung 2 can thiệp `I1` + `I2` và chạy pilot hẹp trong `Nhom1ng` 30–60 ngày. **Chưa mở rộng**: mới có 1/5 chỉ số có baseline đã đo (`M3 = 53,3%`); `M1`, `M2`, `M4`, `M5` đang ở trạng thái `Chưa đo`.

## 1 · Triệu chứng và nguyên nhân

Học viên `Track 1` dùng Agent rất nhiều để viết code và báo cáo (đã cấp công cụ + có lượt dùng), nhưng cách làm việc ở hai bước cuối chưa đổi:

- **`W3` – kiểm quy cách trước khi nộp:** vẫn copy `SUBMISSION.md` sang chat rồi dò bằng mắt → **7/15 repo (46,7%) sai tên `git remote origin`** so với mẫu bắt buộc.
- **`W2` – kiểm lập luận theo Rubric:** AI tự kết luận "đã đạt", người học hoặc dò lại tay (~25 phút) hoặc tin luôn và để lọt lỗi trích dẫn.

Nguyên nhân gốc đang xử lý:

- **`A1`:** bước kiểm quy cách ở `W3` dựa trên văn bản tĩnh, **không có cổng kiểm chạy trực tiếp trên trạng thái Git/cây tệp thật** trước `git push`.
- **`A2`:** đầu ra rà soát của AI ở `W2` **không gắn từng nhận định với `tệp#dòng`** và **không buộc người duyệt từng mục**; giao diện thu gọn còn khuyến khích tin mù quáng.

## 2 · Bằng chứng và framework

- **`E1` – kiểm toán 15 repo có `SUBMISSION.md`** (tháng 11–12/2026): repo có script kiểm sẵn của đề đúng tên **4/4**; repo không có script chỉ đúng **4/11** (sai 7/11 = 63,6%). Sai sót nằm đúng ở chỗ thiếu bước kiểm thực thi, không phải do bỏ dở bài → ủng hộ `A1`.
- **`E2` – phỏng vấn `P2`:** làm xong sớm trên lớp nhưng vẫn lo sai tên repo/thiếu tệp và dùng cách copy sang AI để dò → loại bỏ giải thích "do sát giờ".
- **`E3`, `E4` – phỏng vấn `P1`, `P3` và 2 phiên thử có gài lỗi trích sai dòng:** khi AI thu gọn mục "đã tự xác nhận", `P2` không phát hiện lỗi; khi mỗi nhận định có link tới dòng code/log và câu tự kiểm, `P1` bắt được lỗi và hoãn nộp → ủng hộ `A2`.
- **Giới hạn:** mẫu nhỏ (`n = 15` repo của một học viên; `n = 2` phiên thử); `~25 phút` là số người học tự kể, chưa bấm giờ.

Framework đã làm thay đổi thiết kế:

- **Mollick:** cho thấy hai bước đang đặt sai mức tự trị. Bước kiểm quy cách có quy tắc cố định → chuyển lên **`Automated`**. Bước kết luận theo Rubric → giữ ở **`Delegated`** (AI lập bản nháp), còn **`Just Me`** là người duyệt.
- **Chuỗi kiểm soát tin cậy 3 thời điểm:** thêm chốt *trước* (khóa danh sách `Đã đo / Chưa đo`), *trong* (không có căn cứ thì không được sang `W3`) và *sau* (kiểm tab ẩn danh, ghi nhật ký lỗi).

## 3 · Can thiệp chính *(khớp Khối A)*

| Mã | Thay đổi tại bước | Owner | Hoàn thành khi |
|---|---|---|---|
| **`I1`** ← `A1` | Đầu `W3`: chạy `Pre-submit Gate`, kiểm `git remote origin` so với mẫu trong `SUBMISSION.md`, kiểm `TEAM.md` và các tệp `report/`, dòng mẫu `…`, PII/API key; có `PASS` thì mới được push và nộp LMS. Nếu script lỗi thì dùng checklist tay 6 mục. | Nhóm trưởng `Nhom1ng` | Chạy dưới 5 giây, bắt đúng cả 7 ca lỗi tên trong 15 repo lịch sử (`M2 ≥ 95%`) |
| **`I2`** ← `A2` | Cuối `W2`: AI xuất **Evidence Map** gắn `tệp#dòng` cho từng tiêu chí, không thu gọn và không tự chốt "Đạt". Người nộp mở từng dòng gốc, sửa tay chỗ sai, trả lời 3 câu phản biện rồi mới sang `W3`. | Nhóm trưởng `Nhom1ng` | 100% ca pilot có Evidence Map không ẩn mục và tách rõ số đã đo / `Chưa đo` |

## 4 · Căn cứ quyết định *(dẫn Khối B)*

- **Hiện tại (Ngày 0):** `M3` baseline = **53,3%**, thấp hơn nhiều so với target ≥ 90%. Các chỉ số còn lại `Chưa đo`. Không có sự cố PII/khóa → không rơi vào nhánh **Dừng**. Chưa đủ dữ liệu → không thể **Tiếp tục/Mở rộng**. Vì vậy chọn **Sửa**.
- **Điều kiện đổi quyết định:**
  - **→ Dừng** (có hiệu lực ngay): ≥ 1 ca đưa PII/API key/số liệu bịa lên repo Public; hoặc `M1 < 70%` tại Ngày 60; hoặc `M4 < 60%` trong 2 kỳ liên tiếp. Khi đó tắt AI ở `W2` và giữ `I1` nếu `M2 ≥ 95%`.
  - **→ Tiếp tục trong pilot** (Ngày 30, đo trên ≥ 4 ca): `M2 ≥ 95%`, `M3 ≥ 90%`, `M1 ≥ 85%`, `M4 ≥ 80%`, `M5 ≤ 15 phút`.
  - **→ Mở rộng** (Ngày 60–90, đo trên ≥ 10 ca): `M3 ≥ 95%`, `M1 ≥ 90%`, `M4 ≥ 85%`, `M5` trong khoảng 5–12 phút, và có 1 bạn học dùng độc lập thành công.
- **Khi chỉ số trái chiều:** thứ tự ưu tiên là an toàn > chất lượng (`M3`, `M1`) > hành vi (`M4`) > tốc độ (`M5`). Nếu rà nhanh hơn nhưng `M3` hoặc `M4` tụt (phải làm lại nhiều hơn) thì vẫn **Sửa**, không lấy tốc độ để mở rộng.

## 5 · Việc tiếp theo

| Việc | Người làm | Hạn | Kiểm lại bằng |
|---|---|---|---|
| Đổi tên repo Day 26 trên GitHub về đúng `K5-L3-Track1-DAY26-Nhom1ng-AIAdoptionChangeManagement` (bỏ dấu `-` cuối) và cập nhật `git remote set-url` | Tạ Tiến Dũng | Trước 23:59 hôm nay (`12/12/2026`) | `git remote get-url origin` + mở link fork ở tab ẩn danh |
| Viết `Pre-submit Gate` v1 và chạy kiểm hồi quy trên 15 repo lịch sử | Tạ Tiến Dũng | Ngày 10 | `M2` (bắt 7/7 lỗi tên, báo giả ≤ 10%) |
| Bấm giờ và chấm Evidence Map thô trên 3–4 ca đầu để chốt baseline `M1`, `M5` | Tạ Tiến Dũng | Ngày 14 | `pilot-qa-log.csv` (timestamp + số thẻ hợp lệ) |
| Chạy `I1` + `I2` trên mọi ca nộp, ghi `M1`–`M5`; họp quyết định mốc 30 | Tạ Tiến Dũng | Ngày 30 | So với luật quyết định ở mục 4 |
| Mời 1 Peer QA Buddy trong `Track 1` kiểm chéo 25% số ca | Tạ Tiến Dũng + Peer QA | Ngày 31–60 | Tỷ lệ khớp giữa tự kiểm và kiểm chéo; `M4` |

---

### Tự phản biện chéo *(nhóm 1 người nên tự đóng vai người phản biện)*

1. **Vì sao là nguyên nhân chứ không chỉ là triệu chứng?** Nếu chỉ do "lười đọc đề" thì tỷ lệ sai phải như nhau giữa các bài. Thực tế bài có script kiểm đúng 4/4, bài không có script đúng 4/11 → biến khác nhau là việc có cổng kiểm thực thi hay không.
2. **Không có dữ liệu hoặc AI sai thì ca đi đâu?** Thiếu số liệu thì ghi `Chưa đo` kèm kế hoạch đo, không cho AI ước lượng. AI trích sai thì người nộp sửa tay từ tệp gốc, sai ≥ 2 mục thì tắt AI cho tệp đó. Script lỗi thì dùng checklist tay. Người duyệt cuối luôn là nhóm trưởng.
3. **Ngưỡng nào đổi quyết định, đo trên mẫu nào, lúc nào?** Xem mục 4: `M3 ≥ 90%` và `M2 ≥ 95%` trên ≥ 4 ca hợp lệ tại Ngày 30; mẫu số = 0 thì ghi `N/A`.
4. **Nhanh hơn nhưng làm lại nhiều hơn?** `M5 < 3 phút` đi kèm `M4 < 85%` hoặc `M3` tụt được coi là bấm lướt → **Sửa**: bắt viết giải thích cho từng `A#` trước khi mở Gate.

### Khai báo sử dụng AI

- **Đã dùng vào việc gì:** Dùng Antigravity (trợ lý AI trong IDE) để đọc đề/rubric, chạy lệnh PowerShell kiểm toán `git remote` của các repo CodeLab trên máy, gom ý từ ghi chú phỏng vấn/phiếu thử đã có mã `P1`–`P3` ở các buổi trước, và soạn nháp dashboard, memo.
- **Đã giữ hoặc sửa gì:** Giữ cấu trúc bảng. Sửa lại nguồn của con số "~25 phút" (đó là lời `P3`, không phải `P1`). Thêm hạn chế về cách so khớp `DAY`/`Day` và ca "tên gợi ý". Giữ nhãn `Chưa đo` cho `M1`, `M2`, `M4`, `M5`, không điền số ước lượng.
- **Kiểm lại bằng cách nào:** Tự đếm lại 15 URL `origin` so với dòng quy ước trong từng `SUBMISSION.md` (ra 8 đúng / 7 lệch; 4/4 repo có `kiem_nop_bai.py` đều đúng). Đối chiếu trích dẫn với phiếu gốc ngày 17/19. Rà để mọi mã `A#`/`I#`/`M#` trong memo đều có trong dashboard. Không đưa họ tên người được phỏng vấn vào repo.
