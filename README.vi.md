<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="HiTechCloud Cloud GPU cho HostBill: Bán lại Cloud GPU của HiTechCloud ngay trong HostBill, từ đặt đơn đến huỷ"></p>

# HiTechCloud Cloud GPU cho HostBill

[English](README.md) · **Tiếng Việt**

Module Hosting HostBill `hitechcloud_gpu` dành cho đại lý. Module đặt, gia hạn, tạm ngưng và huỷ dịch vụ Cloud GPU qua User API công khai, và cho khách tự bật tắt máy, thêm luật tường lửa ngay ở trang dịch vụ HostBill.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechcloud-hostbill-gpu-vi.pptx), [PDF](docs/presentation/hitechcloud-hostbill-gpu-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Module làm được gì: Đặt đơn tự động; Điều khiển nguồn; Luật tường lửa; Gia hạn; Nâng cấp; Thao tác được bảo vệ"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Khách trả tiền → Module đặt đơn → Trả hoá đơn → Giao GPU"></p>

## Ánh xạ hàm

| Hàm HostBill | Việc xảy ra ở upstream |
|---|---|
| Create | `POST /order/{product}` (chu kỳ theo tài khoản, option map đã cấu hình), trả hoá đơn bằng số dư; mã dịch vụ upstream lưu ở chi tiết tài khoản "HiTechCloud service ID". Chạy lại sau khi thanh toán lỗi chỉ trả đúng hoá đơn cũ, không đặt đơn thứ hai |
| Suspend | Tạm ngưng có thể tắt máy upstream (thiết lập "On suspend" = poweroff). |
| Unsuspend | Đảo lại việc tạm ngưng đã làm |
| Terminate | `POST /service/{id}/cancel`: gửi yêu cầu huỷ (cuối kỳ hoặc ngay, option "On terminate"), báo là đã gửi yêu cầu |
| Renewal | `POST /service/{id}/renew`, trả bằng số dư, khi HostBill gia hạn tài khoản |
| ChangePackage | Chỉ khi `GET /service/{id}/upgrade` có sản phẩm mới; nếu không thì báo lỗi rõ ràng |
| testConnection | `GET /details` bằng token của App connection |
| Trang khách | Widget "HiTechCloud" ở trang dịch vụ: thông tin upstream (không hiển thị bí mật) và các thao tác bên dưới, có kiểm security token của HostBill |

Muốn liên kết dịch vụ upstream có sẵn: gõ mã vào chi tiết tài khoản "HiTechCloud service ID".

## Thao tác dịch vụ

Thao tác chỉ hiện khi `GET /service/{id}/methods` của dịch vụ đó có route tương ứng.

| Khoá | Thao tác | Ai dùng | Route upstream |
|---|---|---|---|
| `start` | Bật máy | khách | `PUT /service/@id/vms/start` or `POST /service/@id/shadeform/power` |
| `stop` | Tắt máy | khách | `PUT /service/@id/vms/stop` or `POST /service/@id/shadeform/power` |
| `reboot` | Khởi động lại | khách | `PUT /service/@id/vms/reboot` or `POST /service/@id/shadeform/power` or `POST /service/@id/instance/restart` |
| `sync` | Đồng bộ tài nguyên | khách | `POST /service/@id/instance/sync` |
| `firewall_add` | Thêm luật tường lửa | khách | `POST /service/@id/vms/firewall` |

## Cài đặt

1. Cài và cấu hình [hitechcloud-hostbill-core](https://github.com/hitechcloudvn/hitechcloud-hostbill-core) trước.
2. Giải nén `hitechcloud-hostbill-gpu-<version>.zip` vào thư mục gốc HostBill (`includes/modules/Hosting/hitechcloud_gpu`).
3. Settings → Modules → Hosting Modules → kích hoạt **hitechcloud_gpu**.
4. Settings → Apps → thêm kết nối loại đó: hostname `api.hitechcloud.vn` hoặc
   `ote.hitechcloud.vn`, mật khẩu = token (để trống = token của plugin lõi). Bấm Test connection.
5. Extras → HiTechCloud Reseller → Import sản phẩm của nhóm này (nhận theo từ khoá: gpu, nvidia, dgx, ai factory),
   hoặc tự tạo sản phẩm với module `hitechcloud_gpu` và điền "Upstream product ID".

## Option sản phẩm

| Option | Ý nghĩa |
|---|---|
| Upstream product ID | Mã sản phẩm HiTechCloud |
| Billing cycle | `auto` = theo chu kỳ tài khoản, hoặc cố định chu kỳ upstream |
| On suspend | `local` hoặc `poweroff` (chỉ khi dịch vụ hỗ trợ) |
| On terminate | `end` hoặc `immediate` |
| Auto-pay upstream | Trả hoá đơn upstream bằng số dư |
| Client actions | Hiện thao tác cho khách |
| Option map | `tên option HostBill = mã custom field upstream`, mỗi dòng một cặp |

## Phát triển

`git clone https://github.com/hitechcloudvn/hitechcloud-hostbill-core core && composer install --working-dir=core`,
rồi chạy `core/includes/modules/Other/hitechcloud_reseller/vendor/bin/phpunit`.

## Giấy phép

MIT, xem [LICENSE](LICENSE).

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.md)
