# Sprint 1 · Tài khoản, phân quyền và hồ sơ hộ

**Mục tiêu Sprint.** Đăng nhập có quyền và tra cứu được thông tin hộ tối thiểu.

Đây là danh sách dự kiến theo WBS `P2.1` và Product Backlog v1.0. Nhóm chốt người thực hiện, Story Points và lịch thực tế trong Sprint Planning.

## Công việc

| Mã | Công việc | Issue | Phụ thuộc chính |
| --- | --- | --- | --- |
| Chuẩn bị | Khởi tạo bộ khung Spring Boot và MySQL | [#1](https://github.com/tunglam08082006-bit/BlueMoon/issues/1) | SDD và quyết định nền tảng |
| BM-US-001 | Đăng ký và duyệt tài khoản | [#2](https://github.com/tunglam08082006-bit/BlueMoon/issues/2) | [#1](https://github.com/tunglam08082006-bit/BlueMoon/issues/1) |
| BM-US-002 | Đăng nhập và đăng xuất | [#3](https://github.com/tunglam08082006-bit/BlueMoon/issues/3) | [#1](https://github.com/tunglam08082006-bit/BlueMoon/issues/1), [#2](https://github.com/tunglam08082006-bit/BlueMoon/issues/2) |
| BM-US-003 | Đổi mật khẩu | [#4](https://github.com/tunglam08082006-bit/BlueMoon/issues/4) | [#1](https://github.com/tunglam08082006-bit/BlueMoon/issues/1), [#3](https://github.com/tunglam08082006-bit/BlueMoon/issues/3) |
| BM-US-004 | Quản lý thông tin cá nhân | [#5](https://github.com/tunglam08082006-bit/BlueMoon/issues/5) | [#1](https://github.com/tunglam08082006-bit/BlueMoon/issues/1), [#3](https://github.com/tunglam08082006-bit/BlueMoon/issues/3) |
| BM-US-005 | Phân quyền | [#6](https://github.com/tunglam08082006-bit/BlueMoon/issues/6) | [#1](https://github.com/tunglam08082006-bit/BlueMoon/issues/1), [#2](https://github.com/tunglam08082006-bit/BlueMoon/issues/2), [#3](https://github.com/tunglam08082006-bit/BlueMoon/issues/3) |
| BM-US-006 | Quản lý hộ và căn hộ | [#7](https://github.com/tunglam08082006-bit/BlueMoon/issues/7) | [#1](https://github.com/tunglam08082006-bit/BlueMoon/issues/1), [#3](https://github.com/tunglam08082006-bit/BlueMoon/issues/3), [#6](https://github.com/tunglam08082006-bit/BlueMoon/issues/6) |

## Chuẩn bị trước khi lập trình

- Chốt phiên bản JDK, Spring Boot, MySQL, công cụ build, cách chạy demo và lựa chọn frontend trong Issue dựng khung.
- Đối chiếu phần SDD cho tài khoản, phân quyền và hộ/căn hộ. Thống nhất dữ liệu giữa API, CSDL và giao diện cho các luồng đầu tiên.
- Làm rõ quy tắc còn mở trong các Issue, nhất là quản trị đầu tiên, trường tài khoản, phiên đăng nhập, ma trận quyền và ngày hiệu lực của hồ sơ hộ.
- Ước lượng các Story được chọn và điều chỉnh khối lượng theo năng lực Sprint.

## Rà soát phần tích hợp

- Dùng một tài khoản demo để đăng ký, duyệt và đăng nhập với quyền phù hợp.
- Kiểm tra trường hợp thiếu quyền và thao tác sau khi đăng xuất.
- Tạo và tra cứu một hộ gắn với căn hộ bằng dữ liệu giả lập. Kiểm tra dữ liệu trùng và diện tích bất hợp lệ.
- Gắn kết quả chạy và bằng chứng kiểm thử vào Issue hoặc PR tương ứng. Giữ theo dõi những kịch bản phụ thuộc chức năng thu phí cho đến khi tích hợp.

## Tài liệu đối chiếu

- Bảng dự án BlueMoon, tab **Phân tích yêu cầu** và **Thiết kế** để mở SRS và phần SDD của nhóm.
- `08_Acceptance_Criteria`, `09_Product_Backlog`, `10_Traceability_Matrix` và `12_WBS_Gantt_BlueMoon` trong bộ tài liệu nhóm.
- [Hướng dẫn đóng góp](../CONTRIBUTING.md) để lấy mã nguồn và gửi Pull Request.
