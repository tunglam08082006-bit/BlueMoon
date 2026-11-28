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

## Phân công thiết kế làm đầu vào cho lập trình

| Thành viên | Phần thiết kế |
| --- | --- |
| Lường Nguyễn Anh Minh | Kiến trúc hệ thống, sơ đồ gói và tổng hợp tài liệu thiết kế (SDD) |
| Hoàng Việt Anh | API cho các chức năng v1.0 |
| Đoàn Trung Nghĩa | ERD, bảng MySQL và ràng buộc dữ liệu |
| Hoàng Tùng Lâm | Sơ đồ lớp, đặc tả phương thức và biểu đồ tuần tự |
| Nguyễn Gia Bảo | Giao diện khoản thu và báo cáo cho BM-US-011–020 |
| Hoàng Phúc Bảo | Quy ước giao diện chung, màn hình tài khoản và dân cư cho BM-US-001–010 |

## Quy trình làm việc đề xuất

Mỗi thay đổi bắt đầu từ một User Story. Ví dụ, người thực hiện BM-US-006 có thể mở nhánh `feature/BM-US-006-ho-gia-dinh` từ `main`. Khi mở pull request, ghi mã Story, phần đã làm và cách kiểm tra theo tiêu chí chấp nhận của Story để thành viên khác rà soát trước khi gộp.
