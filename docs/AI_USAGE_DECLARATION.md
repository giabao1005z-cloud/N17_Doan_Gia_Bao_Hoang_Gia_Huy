# Khai báo sử dụng AI

> Ví dụ đã điền: [AI_USAGE_DECLARATION.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/AI_USAGE_DECLARATION.md)

Nếu không dùng, thay toàn bộ bảng bằng câu: "Không sử dụng công cụ AI tạo sinh khi thực hiện bài nộp này."

| Công cụ và phiên bản | Ngày | Mục đích | Phần bị ảnh hưởng | Cách kiểm chứng | Sai sót đã phát hiện |
|---|---|---|---|---|---|
| Claude (Anthropic), mô hình cấu hình `claude-sonnet-5-5` | 10/12/2026 | Điền biểu mẫu M1–M3 cho đề tài MI trên PTB-XL; viết mã làm sạch, thống kê và notebook; đọc các trang nguồn để lấy số liệu mô tả bộ dữ liệu | `docs/01`–`07`, `docs/AI_USAGE_DECLARATION.md`, `prompts/`, `README.md`, `reports/progress/M1-M3.md`, `project.yml`, `data/`, `notebooks/`, `src/ptbxl_utils.py` | Chạy chuỗi notebook trên dữ liệu giả lập cùng cấu trúc cột (môi trường soạn không tải được PhysioNet) và chạy `pytest`; số liệu về PTB-XL đối chiếu với trang PhysioNet và bài báo gốc do Claude mở; thành viên nhóm phải chạy lại trên dữ liệu thật, mở từng bài trong `docs/03` và đối chiếu DOI | DOI Circulation của Thygesen 2018 và DOI của Goldberger 2000 không xác minh được nên đã bỏ hoặc thay bằng DOI đã xác minh; số bản ghi khác nhau giữa v1.0.1 (21 837) và v1.0.3 (21 799) phải tách rõ; chưa có số liệu thật vì không truy cập được dữ liệu |

Chúng tôi chịu trách nhiệm hoàn toàn về bài nộp. Không đưa dữ liệu nhận diện được hoặc dữ liệu hạn chế truy cập vào công cụ AI.
