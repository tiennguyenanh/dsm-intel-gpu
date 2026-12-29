# Driver GPU Intel cho DSM (DVA3221 / denverton)

Giúp DSM nền **denverton** dùng được GPU tích hợp trong CPU Intel, thứ mà Synology không kèm driver. Dành cho máy Xpenology chạy DSM kiểu DVA3221.

[English](README.md)

> **Đọc trước khi cài.** Bạn tự chịu rủi ro khi dùng: driver chạy trong nhân hệ thống, có lỗi là NAS có thể treo. Đến nay mới chạy trên **một máy thật** (DSM 7.4.1, Core i5-8500T, UHD 630). Hãy sao lưu dữ liệu quan trọng trước, và đừng thử lúc đang sửa ổ RAID hay chép tệp lớn.

## Làm được gì
- Cho chương trình tính toán trên GPU Intel qua `/dev/dri/renderD*`
- Cho [NextSurveillance](https://github.com/tiennguyenanh/NextSurveillance) nhận dạng người, xe và vật nuôi bằng GPU. Đo trên máy kể trên: 108 ms mỗi hình thay vì 184 ms, CPU chỉ tốn khoảng một phần mười
- Cài như mọi gói khác, thử bằng một nút bấm
- Tự gỡ khi có sự cố (xem bên dưới)

Đây chỉ là driver. Ứng dụng muốn dùng GPU phải tự mang theo thư viện của Intel (OpenCL, OpenVINO…); NextSurveillance đã có sẵn.

## Chưa làm được gì
- **Không xuất hình ra màn hình.** Cổng HDMI hay DisplayPort vẫn tối, phần này được bỏ có chủ ý
- **Chuyển mã video** (Plex, Jellyfin, Synology Photos…) chưa thử, đừng trông vào nó
- Không chạy với Intel đời 11 trở lên (Rocket Lake, Alder Lake, N100…)
- Không chạy với Intel Arc và các card rời khác
- Không chạy trên nền khác denverton

## Tương thích với gì

| | |
|---|---|
| DSM | 7.2, 7.3 và 7.4, nhân 4.4.302+ |
| Nền | denverton (DVA3221) |
| CPU | Intel đời 5 đến 10 có GPU: Broadwell, Skylake, Kaby Lake, Coffee Lake, Comet Lake, và Apollo Lake, Gemini Lake. Phải bật trong BIOS (Internal Graphics) |
| Không cần cho | Máy Synology mà DSM đã có sẵn driver, như DS920+, DS423+, DS224+ |
| Không dùng được cho | DVA3221 chính hãng, vì CPU không có GPU |

Từng bản đã thử tới đâu:

| DSM | Biên dịch | Máy ảo, có gây lỗi thử | GPU thật |
|---|---|---|---|
| 7.4 | rồi | rồi | rồi, một máy |
| 7.2 | rồi | rồi | chưa |
| 7.3 | rồi | chưa | chưa |

Trên máy thật (DSM 7.4.1), gói đã cài được, cả bốn phần của GPU đều đạt phép kiểm, và driver tự nạp sau khi NAS khởi động lại. Các ca gây lỗi thì mới thử trong máy ảo.

## Cài đặt
Không cần SSH, không phải gõ lệnh.

1. Tải `IntelGPUDriver-denverton-….spk` ở [Releases](https://github.com/tiennguyenanh/dsm-intel-gpu/releases)
2. DSM → **Package Center** → **Manual Install** → chọn tệp vừa tải
3. Mở **Intel GPU Driver** từ menu chính rồi bấm **Thử driver**
4. Khoảng một phút sau, trang báo GPU chạy được. Xem qua DSM, thấy ổn thì bấm **Vẫn ổn, giữ lại**

Xong. Từ đó driver tự nạp, khoảng 2 phút sau khi NAS khởi động.

![Trang của gói](images/page.png)

Muốn tắt thì bấm **Tắt** ngay trên trang đó. Muốn gỡ thì gỡ gói như bình thường. Nếu còn ứng dụng đang dùng GPU, driver hết chạy sau lần khởi động lại tới.

## Khi có sự cố
Bạn không phải làm gì:

- Driver báo lỗi: tự gỡ ngay.
- Không bấm "giữ lại": tự gỡ sau 5 phút.
- NAS treo: tự khởi động lại, thường trong khoảng 2 phút, rồi trở về như cũ.
- Nếu NAS treo lúc nạp driver, mất điện đột ngột 2 lần liền, hoặc DSM được cập nhật: driver tự tắt. Trang của gói nói rõ lý do và có nút thử lại.

Quá 5 phút vẫn treo thì giữ nút nguồn để tắt rồi bật lại. Không vào được DSM thì thêm `gpu_intel=off` vào dòng lệnh nhân (cmdline) của loader.

Hãy mở Issue kèm phần **Chi tiết để báo lỗi** trên trang, kể cả khi chạy tốt, và cho biết CPU cùng bản DSM của bạn.

## Quyền root
Nạp driver cần quyền root, mà DSM 7 không cho gói thường quyền này. Vì vậy trong gói có một chương trình nhỏ chạy bằng root. Nó chỉ nhận chín yêu cầu cố định như "thử" hay "tắt", chỉ tài khoản riêng của gói gọi được, và driver nằm ngay bên trong nên không ai tráo được. Trang điều khiển chỉ dành cho quản trị viên DSM.

Synology không chính thức mở cách này cho gói của người khác. DSM 7.4.1 chạy được, bản DSM sau này có thể chặn.

## Bạn có cần driver này không?
Driver này dành cho người muốn giữ kiểu máy **DVA3221**. Nếu kiểu máy nào cũng được thì chạy DSM kiểu **SA6400** có thể dễ hơn: các loader như Arc đã kèm driver Intel cho nền đó, chạy được cả CPU đời mới hơn.

## Card NVIDIA
Gói này chỉ dành cho Intel. Máy kiểu DVA3221 có card NVIDIA thì xem [syno_nvidia_gpu_driver](https://github.com/pdbear/syno_nvidia_gpu_driver) của pdbear (driver 550). Đó không phải sản phẩm của chúng tôi và chúng tôi chưa thử. Một số người dùng báo AI của Surveillance Station không chạy với driver đó, nên nếu bạn cần phần này thì hãy hỏi họ trước.

## Dành cho người thích dùng SSH
```
sudo sh /usr/local/gpu-intel/gpu.sh try | keep | on | off | log
```

## Giấy phép
GPL-2.0, xem `LICENSE`. Driver dựng từ mã nguồn nhân mà Synology công bố theo GPL, có sửa đổi. `gpu_test` và `gpu-helper` có kèm thư viện C của GNU (LGPL-2.1).

**Mã nguồn:** trong ít nhất ba năm kể từ mỗi bản phát hành, ai yêu cầu cũng được nhận đầy đủ mã nguồn của các tệp này, chi phí không quá tiền gửi. Mở Issue để yêu cầu.

Không có bảo hành. Không liên kết với Synology Inc., Intel hay NVIDIA.
