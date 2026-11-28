# BlueMoon – Quản lý chung cư

Bài tập lớn IT3180 của nhóm 12. BlueMoon là ứng dụng web phục vụ ban quản lý chung cư trong việc quản lý cư dân, lập khoản phải thu, ghi nhận thu tiền và lập báo cáo. Nhóm đã hoàn thành phần phân tích và đang thiết kế phần mềm. Kho này dùng để quản lý mã nguồn khi các thành viên bắt đầu lập trình.

## Phạm vi lập trình v1.0

| User Story | Chức năng |
| --- | --- |
| BM-US-001–005 | Đăng ký và duyệt tài khoản, đăng nhập, mật khẩu, hồ sơ và phân quyền |
| BM-US-006–010 | Quản lý hộ và căn hộ, nhân khẩu, biến động, tạm trú, tạm vắng và báo cáo dân cư |
| BM-US-011–016 | Quản lý biểu phí và đợt đóng góp, lập khoản phải thu theo tháng, phát hành thông báo, ghi nhận thu bắt buộc và tự nguyện |
| BM-US-017–020 | Tra cứu lịch sử thu, thống kê và xuất báo cáo |

Chức năng phương tiện và thu hộ dịch vụ (BM-US-021–022) được dự kiến cho v2.0. Backend sử dụng Java với Spring Boot. Dữ liệu được lưu trong MySQL.

## Thiết kế làm đầu vào cho lập trình

Xem người phụ trách và bản bàn giao mới nhất tại tab **Thiết kế** trong bảng dự án của nhóm. Mở [danh mục thiết kế](docs/thiet-ke/) hoặc bấm vào từng dòng để đến thư mục tương ứng.

| Phần thiết kế |
| --- |
| [Kiến trúc hệ thống, sơ đồ gói và tổng hợp tài liệu thiết kế (SDD)](docs/thiet-ke/01-kien-truc-va-sdd/) |
| [API cho các chức năng v1.0](docs/thiet-ke/02-api-backend/) |
| [ERD, bảng MySQL và ràng buộc dữ liệu](docs/thiet-ke/03-co-so-du-lieu/) |
| [Sơ đồ lớp, đặc tả phương thức và biểu đồ tuần tự](docs/thiet-ke/04-lop-va-tuong-tac/) |
| [Giao diện khoản thu và báo cáo cho BM-US-011–020](docs/thiet-ke/05-giao-dien-thu-phi-bao-cao/) |
| [Quy ước giao diện chung, màn hình tài khoản và dân cư cho BM-US-001–010](docs/thiet-ke/06-giao-dien-tai-khoan-dan-cu/) |

## Bắt đầu đóng góp

1. Xem [mục tiêu và danh sách công việc Sprint 1](docs/sprint-01.md). Nhóm xác nhận người làm, ước lượng và lịch trong Sprint Planning.
2. Bấm **Fork** để tạo bản sao trên tài khoản GitHub của bạn. Clone bản sao, tạo nhánh theo mã Story và push lên fork theo [hướng dẫn đóng góp](CONTRIBUTING.md).
3. Mở Pull Request từ nhánh của bạn vào `main` của kho BlueMoon. Dẫn Issue và ghi cách kiểm tra theo tiêu chí chấp nhận để người phụ trách rà soát.

[#1](https://github.com/tunglam08082006-bit/BlueMoon/issues/1) theo dõi việc dựng bộ khung Spring Boot, kết nối MySQL và chuẩn bị hướng dẫn chạy thử dùng chung. [Tất cả Issues](https://github.com/tunglam08082006-bit/BlueMoon/issues)
