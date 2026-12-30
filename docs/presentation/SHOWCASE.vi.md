<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Cloud GPU cho HostBill"></p>

# Showcase: HiTechCloud Cloud GPU cho HostBill

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Bán lại Cloud GPU của HiTechCloud ngay trong HostBill, từ đặt đơn đến huỷ.

Tải về: [PowerPoint](hitechcloud-hostbill-gpu-vi.pptx) · [PDF](hitechcloud-hostbill-gpu-vi.pdf)

## Một bảng điều khiển thay vì hai

| Trước đây | Với dự án này |
| --- | --- |
| Nhân viên đặt GPU bằng tay sau khi khách trả tiền | Create tự đặt đơn upstream và trả bằng số dư |
| Thanh toán lỗi dễ dẫn tới đặt trùng đơn | Chạy lại chỉ trả đúng hoá đơn cũ, không đặt đơn thứ hai |
| Khách phải gửi ticket để khởi động lại máy | Nút bật, tắt, khởi động lại ở trang dịch vụ |

## Module làm được gì

<img src="images/features-vi.png" alt="Đặt đơn tự động; Điều khiển nguồn; Luật tường lửa; Gia hạn; Nâng cấp; Thao tác được bảo vệ">

## Từ thanh toán đến GPU chạy được

<img src="images/flow-vi.png" alt="Khách trả tiền → Module đặt đơn → Trả hoá đơn → Giao GPU">

## Gói gồm những gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| hitechcloud_gpu | Module Hosting với các hàm vòng đời và option sản phẩm |
| Widget trang khách | Thông tin upstream và thao tác ở trang dịch vụ |
| hitechcloud-hostbill-core | Plugin lõi bắt buộc: thông tin đăng nhập, HTTP client, nhập sản phẩm, đồng bộ cron |

## Cài đặt trong ba bước

1. Cài và cấu hình hitechcloud-hostbill-core
2. Giải nén module vào thư mục gốc HostBill rồi kích hoạt
3. Thêm App connection, sau đó nhập sản phẩm GPU

```bash
unzip hitechcloud-hostbill-gpu-<version>.zip -d /path/to/hostbill

# Settings > Modules > Hosting Modules
#   activate hitechcloud_gpu
# Settings > Apps > add connection
#   host: api.hitechcloud.vn
```

## Điều cần biết

- **Bắt buộc có plugin lõi.** Module không chạy nếu thiếu hitechcloud-hostbill-core
- **Terminate là yêu cầu huỷ.** Yêu cầu được gửi lên upstream, huỷ cuối kỳ hoặc ngay, và được báo là đã gửi yêu cầu

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-hostbill-gpu-vi.pdf)
