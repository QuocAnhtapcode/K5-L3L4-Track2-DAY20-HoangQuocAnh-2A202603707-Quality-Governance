# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Sau khi đối chiếu `test_q01_unmatched_reference_is_violation`, truy vấn mẫu Q01 được thay bằng `LEFT JOIN` theo `(order_id, source_seq)` và điều kiện đánh dấu cả dòng thiếu ledger lẫn dòng lệch số tiền. Ca chẩn đoán xác nhận `q01-unmatched` nằm trong tập lỗi. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Detector ghi chú chỉ bao phủ định dạng email, điện thoại và CCCD đã định nghĩa trong lab. Nếu khách viết số bằng chữ trong ghi chú tự do, regex có thể bỏ sót và phần văn bản đó có thể còn xuất hiện trong view. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Codex đọc đề và rubric, gợi ý triển khai mã CP1–CP5, hướng dẫn chạy các phép kiểm CP0–CP6 và soạn hai tệp nộp. Kiểm chứng bằng `run.py test`, `run.py all`, `evaluate.py` và đối chiếu số đo, run ID, mã lý do với các tệp kết quả do chương trình sinh. |
