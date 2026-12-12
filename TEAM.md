# TEAM — Danh sách thành viên nhóm

- **Tên nhóm:** `Nhom1ng` *(Do sĩ số lớp lẻ người nên bài lab được thực hiện độc lập bởi 1 thành viên kiêm nhiệm đầy đủ 4 vai trò chức năng: Điều phối, Thiết kế Workflow, Rà soát Bằng chứng/QA và Đo lường – Ra quyết định)*
- **Lớp:** `Track 1` (`K5 · L3 · Track 1`)
- **Nhóm trưởng:** Tạ Tiến Dũng (`2A202603526`) — GitHub: [`tiendung832005`](https://github.com/tiendung832005)

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Tạ Tiến Dũng | 2A202603526 | Nhóm trưởng *(kiêm Điều phối, Workflow, Bằng chứng/QA, Đo lường & Quyết định)* | Phụ trách toàn bộ bài làm end-to-end: khóa phạm vi tình huống thực tế và kiểm toán bằng chứng ẩn danh (`E1`–`E4`); quét 5 vùng chẩn đoán, xác định 2 nguyên nhân gốc (`A1`, `A2`) và áp dụng khung Mollick + Chuỗi kiểm soát tin cậy 3 thời điểm; thiết kế luồng AS-IS/TO-BE cho `W1`–`W3`, lộ trình 30–60–90 ngày và Khối A/B tại [`report/dashboard-v2.md`](report/dashboard-v2.md); soạn văn bản quyết định kèm 4 câu tự phản biện chéo tại [`report/decision-memo.md`](report/decision-memo.md) và đối chiếu [`RUBRIC.md`](RUBRIC.md). |

## INDIVIDUAL — Đóng góp của từng thành viên

### TaTienDung-2A202603526

- **Công việc đã làm:**
  1. **Khóa phạm vi và thu thập bằng chứng thực chứng đã ẩn danh:** Chọn tình huống thật sát quy trình hằng ngày của học viên `Track 1` khi dùng công cụ **Antigravity IDE Agent** trên 3 workflow (`W1` phát triển mã & vượt test tự động, `W2` phân tích định tính & đối chiếu Rubric, `W3` nghiệm thu quy cách, bảo mật & bàn giao repo nộp bài). Trực tiếp kiểm toán 23 thư mục CodeLab thực tế trên máy trạm để lọc ra `n = 15` ca hợp lệ có tệp `SUBMISSION.md` (`E1`), kết hợp dữ liệu ghi chép phỏng vấn và quan sát phiên thử nghiệm đã bỏ định danh `P1`, `P2` từ đợt khảo sát thực địa trong khóa (`E2`, `E3`, `E4`).
  2. **Quét 5 vùng chẩn đoán và bóc tách nguyên nhân gốc:** Đánh giá đầy đủ 5 vùng (*Sẵn sàng, Workflow, Con người, Tin cậy, Đo lường*), tách rõ phần đã có tín hiệu với phần chưa đủ dữ liệu; xác lập 2 nguyên nhân gốc `A1` (kiểm tra quy cách `W3` dựa trên đối chiếu văn bản tĩnh rời rạc thay vì cổng kiểm thực thi trên `git remote`/cây tệp thật, dẫn đến 7/15 ca = 46,7% lệch tên repo `origin`, riêng nhóm không có script sẵn lệch 7/11 = 63,6%) và `A2` (đầu ra xác nhận của AI ở `W2` thiếu bằng chứng gắn dòng tệp và cơ chế buộc người duyệt từng mục rủi ro, gây lưỡng cực dò tay ~25 phút hoặc bỏ lọt lỗi trích dẫn sai khi AI gom nhóm thu gọn).
  3. **Áp dụng framework để đổi thiết kế và lập lộ trình 30–60–90:** Dùng khung **Mollick (`Just Me / Delegated / Automated`)** và **Chuỗi kiểm soát tin cậy (Trước – Trong – Sau)** để tái cấu trúc AS-IS sang TO-BE (`I1`: cổng kiểm tự động `Pre-submit Gate` ở mức `Automated` cho `W3`; `I2`: Bản đồ Bằng chứng gắn `tệp#dòng` ở mức `Delegated` kết hợp người tự kiểm ở mức `Just Me` cho `W2`, cấm thu gọn mục AI tự xác nhận), thiết lập đường lui cho 3 kịch bản (ca chuẩn, ca thiếu dữ liệu, ca AI trả sai nghe hợp lý) và lộ trình 30–60–90 ngày.
  4. **Xây dựng Khối B (2 cấp chỉ số), luật quyết định và Memo:** Thiết kế 5 chỉ số gồm 2 chỉ số **cấp sản phẩm** (`M1` tỷ lệ thẻ bằng chứng AI thô đạt xác minh gốc, `M2` độ phủ bắt lỗi quy cách của `Pre-submit Gate`) và 3 chỉ số **cấp workflow** (`M3` tỷ lệ bài nộp đạt chuẩn ngay lần chốt đầu, `M4` tỷ lệ hoàn tất tự xác minh dòng gốc trước khi push, `M5` thời gian trung vị rà soát & đóng gói); đánh dấu trung thực `Chưa đo` kèm kế hoạch đo cho `M1, M2, M4, M5`; viết [`report/decision-memo.md`](report/decision-memo.md) chốt đề xuất có điều kiện **`SỬA`** và tự thực hiện 4 câu hỏi phản biện độc lập.
- **Minh chứng:**
  - Hồ sơ thành viên & liên kết bài nộp: [`TEAM.md`](TEAM.md), [`README.md`](README.md), [`report/README.md`](report/README.md)
  - Dashboard Hành Động v2 (Phạm vi, Quét 5 vùng, Khối A, AS-IS/TO-BE, Kiểm soát 3 thời điểm, Lộ trình 30–60–90, Khối B & Luật quyết định): [`report/dashboard-v2.md`](report/dashboard-v2.md)
  - Memo quyết định ngắn & khai báo sử dụng AI: [`report/decision-memo.md`](report/decision-memo.md)
- **Điều đã học:**
  - Phân biệt rõ ba mức: **đã cấp công cụ** (Antigravity IDE Agent có sẵn trên máy) và **có lượt dùng cao** (dùng trong mọi buổi lab để sinh code/bản nháp) hoàn toàn chưa phải là **adoption** nếu ở bước nghiệm thu cuối người dùng vẫn phải copy-paste thủ công dò mắt hoặc tin mù quáng vào kết luận tự xác nhận của AI làm lọt 46,7% lỗi đặt tên repo `origin`.
  - Hiểu cách chọn mức tự trị theo đặc tính rủi ro của từng bước thay vì "tự động hóa hết" hoặc "dò tay hết": bước quy cách hình thức có quy tắc tất định (`W3`) phải đẩy lên `Automated` bằng script kiểm trực tiếp trên trạng thái Git thật, trong khi bước lập luận định tính (`W2`) phải giữ ở `Delegated` có trích dẫn dòng gốc để con người duyệt `Just Me`, đồng thời luôn đặt ngưỡng chất lượng/an toàn (`M3`, `M1`) phủ quyết chỉ số tốc độ (`M5`).
