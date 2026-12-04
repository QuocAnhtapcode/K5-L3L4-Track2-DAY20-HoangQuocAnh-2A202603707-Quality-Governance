# Báo cáo công bố orders

## R1 · Chất lượng và đối soát

Nguồn số liệu gồm `results/quality.json` (`integration`), `results/integration.json` và `results/gate.json` (`hold.order_diffs`).

Trên dữ liệu tích hợp, Q01 có 32/4.054 đơn vị lỗi và Q02 có 8/2.000, đều `HOLD`. Q03 có 9/4.252 và Q04 có 27/4.252, đều `QUARANTINE`, còn Q05 có 162/4.090 (`WARN`) và Q06 có 60/4.252 (`PASS` ở ngưỡng 95%, kèm thông báo trễ `WARN`). Nếu đổi action khi vi phạm thành `HOLD`, Q05 sẽ tự chặn lô có replay mà Silver có thể khử trùng, còn Q06 sẽ chặn lô dưới ngưỡng 95% và vẫn đạt ở lượt này. Gold so số hàng và tổng tiền theo cutoff, ngày đơn, vùng và tiền tệ để chênh lệch trái dấu giữa các nhóm không triệt tiêu trong tổng lô. O-1042 là 240.000 VND ở Silver và 480.000 VND trong ứng viên, lệch 240.000 VND nên con trỏ giữ `gold-prev`.

## R2 · Nguồn đối chứng

Nguồn số liệu gồm `results/quarantine.jsonl`, `data/integration/order_events.jsonl` và `data/integration/payments_ledger.csv`.

Q01 cách ly đơn `O-00141`, `source_seq=2`, lần nhận `orders:0:816`, tại `order_events.jsonl#L817`. Dòng sự kiện mang trạng thái `paid` và số tiền nguyên không âm 261.500 VND nên qua Q04, nhưng ledger ở cùng khóa ghi 261.000 VND. Q04 kiểm kiểu và miền giá trị, còn Q01 kiểm số tiền có khớp giao dịch đã ghi sổ hay không. Trong hệ vận hành, cần đối soát với sổ thanh toán có thẩm quyền qua khóa giao dịch hoặc ánh xạ đơn và phiên bản nguồn đã được xác minh.

## R3 · Hợp đồng và RACI

Nguồn số liệu gồm `results/ci/results.xml`, `results/ci/summary.json` và `contracts/ownership.yaml`.

JUnit ghi `BREAKING_REQUIRES_MAJOR` ở bản 1.5.0 vì đổi tên trực tiếp làm mất cột `status` và thêm cột bắt buộc `order_status`. Bản 2.0.0 thiếu phê duyệt nhận `MISSING_CONSUMER_APPROVAL`, còn ca `MIGRATION_VERIFIED` có đủ phê duyệt khớp phiên bản và SHA-256, alias hợp lệ và fixture đạt. Đề xuất phát hành 1.5.0 với `order_status` là cột tùy chọn, giữ song song hai cột ít nhất 14 ngày và chỉ bỏ `status` ở 2.0.0 sau khi `revenue_dashboard`, `cancel_training_set` và `orders_agent` chuyển đổi thành công và duyệt đúng SHA-256. RACI cho thay đổi gồm A `orders_owner`, R `orders_steward` và `platform_custodian`, C `privacy_officer` cùng ba consumer kể trên.

## R4 · Lineage và độ phủ

Nguồn số liệu gồm `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json` và `results/lineage/full/impact.json`.

Trong ca deck, `normalize_orders` có run ID `7924f02e-8cad-5692-bb04-7b3993fccb16`. Đường tác động đi từ `source.orders/status` → `bronze.order_events/after.status` → `silver.orders/status` → `serving.orders_agent/order_status`. Độ phủ `2/3` xác nhận đường từ Bronze tới view, trong khi tác động từ nguồn mới ở mức `POSSIBLE_IMPACT`. Ca full có cặp `START` và `COMPLETE` của `ingest_orders`, với ánh xạ cột nguồn sang Bronze trong `COMPLETE`, nên đạt `3/3` và `CONFIRMED_IMPACT` từ nguồn tới view.

## R5 · Quyền đọc và lưu giữ

Nguồn số liệu gồm `results/audit.jsonl`, `results/access.json`, `results/pii.json` và [ghi chú pháp lý của lab](../docs/LEGAL_NOTES.md).

`req-01` nhận `ALLOW_REGION` cho NORTH và trả một hàng qua một truy vấn theo vùng từ registry, còn `req-03` yêu cầu SOUTH nên nhận `REGION_DENIED` và chạy 0 truy vấn. Corpus công khai có 78 span đúng, 0 báo nhầm, 0 bỏ sót và `errors=[]`. Hợp đồng gắn `restricted` cho họ tên, email, điện thoại, CCCD và `internal` cho `customer_id`, giúp xác định các trường thô mà projection loại khỏi đầu ra ngay cả khi detector bỏ sót. Các trường đó cùng thông tin nhận dạng trong ghi chú cần được bảo vệ theo Luật 91/2025/QH15 Điều 2 khoản 1, 11 và Nghị định 356/2025/NĐ-CP Điều 3 khoản 1, 7, 11. View lọc vùng, che email và thay span trong ghi chú, song email đã che và mã đơn vẫn có thể liên kết với cá nhân. Đề xuất giữ quarantine tối đa 30 ngày để đối soát và phát lại, xóa sớm khi xong và ghi căn cứ cùng người duyệt nếu có ngoại lệ lưu giữ bắt buộc, theo Luật 91 Điều 3 khoản 4, Điều 14 và Nghị định 356 Điều 9 khoản 2 điểm b–c. [Luật 91/2025/QH15](https://congbao.cdnchinhphu.vn/CongBaoCP/VanBan/2025/6/45578/57730-1-2025971-97291-2025-qh15.pdf) · [Nghị định 356/2025/NĐ-CP](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/01/356-nd.signed.pdf)
