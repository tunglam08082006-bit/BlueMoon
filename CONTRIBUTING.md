# Đóng góp cho BlueMoon

Kho chính là `tunglam08082006-bit/BlueMoon`. Thành viên nhóm làm trên fork của mình, rồi gửi Pull Request để đề nghị gộp vào nhánh `main`.

## Nhận việc

1. Mở [danh sách Sprint 1](docs/sprint-01.md), đọc Issue và xem công việc phụ thuộc.
2. Thống nhất người làm và phạm vi với nhóm. Ghi việc đang nhận trong Issue để cả nhóm theo dõi.
3. Đọc Use Case, các tiêu chí chấp nhận và phần SDD liên quan trong bộ tài liệu nhóm.

## Tạo fork và nhánh

Bấm **Fork** trên trang [BlueMoon](https://github.com/tunglam08082006-bit/BlueMoon). Thay `TEN_GITHUB` bằng username GitHub của bạn trong lệnh clone. Dùng thư mục mới `BlueMoon-work` để tách khỏi các bản sao đã có.

```bash
git clone https://github.com/TEN_GITHUB/BlueMoon.git BlueMoon-work
cd BlueMoon-work
git remote add upstream https://github.com/tunglam08082006-bit/BlueMoon.git
git fetch upstream
git switch main
git merge --ff-only upstream/main
git switch -c feature/BM-US-006-ho-gia-dinh
```

Ví dụ dùng nhánh `feature/BM-US-006-ho-gia-dinh`. Khi làm Issue khác, đổi tên nhánh theo mã Story và nội dung công việc.

## Gửi Pull Request

1. Kiểm tra `git status`, chọn các tệp thuộc Issue, commit và push nhánh lên `origin` là fork của bạn.
2. Trên GitHub, mở Pull Request vào `tunglam08082006-bit/BlueMoon:main`. Chọn nhánh bạn vừa push làm nhánh so sánh.
3. Điền nội dung đã làm, tiêu chí chấp nhận đã kiểm tra và kết quả. Ví dụ, ghi `Closes #7` nếu PR hoàn thành trọn Issue quản lý hộ và căn hộ. Nếu chỉ làm một phần, dẫn `#7` trong mô tả PR.
4. Cập nhật cùng nhánh khi cần sửa theo góp ý. Người có quyền gộp xác nhận kết quả rà soát và kiểm thử trước khi gộp.

## Trước khi bàn giao

- Nhánh đã cập nhật từ `upstream/main` và các thay đổi xem được trong PR.
- Các tiêu chí chấp nhận tương ứng có kết quả kiểm thử. Ghi rõ phụ thuộc hoặc phần cần kiểm tra ở Sprint sau.
- Tài liệu chạy hoặc thay đổi dữ liệu đi kèm khi ảnh hưởng tới người khác.
- Dùng dữ liệu demo giả lập. Giữ thông tin thật của cư dân, mật khẩu, token, tệp `.env` và bản sao CSDL thật trong môi trường riêng.
