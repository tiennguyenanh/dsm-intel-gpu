# Driver GPU Intel cho DSM (DVA3221 / denverton) — bản thử nghiệm

Giúp DSM nền **denverton** dùng được GPU tích hợp trong CPU Intel, thứ mà Synology không kèm driver. Dành cho máy Xpenology chạy DSM kiểu DVA3221.

[English](README.md)

> **Đây là bản thử nghiệm, bạn tự chịu rủi ro.** Driver chạy trong nhân hệ thống, có lỗi là NAS có thể treo. Đến nay mới chạy trên **một máy thật** (DSM 7.4.1, Core i5-8500T, UHD 630). Hãy sao lưu dữ liệu quan trọng trước, và đừng thử lúc đang sửa ổ RAID hay chép tệp lớn.

## Làm được gì
- Cho chương trình tính toán trên GPU Intel qua `/dev/dri/renderD*`
- Cho [NextSurveillance](https://github.com/tiennguyenanh/NextSurveillance) nhận dạng người, xe và vật nuôi bằng GPU. Đo trên máy kể trên: 108 ms mỗi hình thay vì 184 ms, CPU chỉ tốn khoảng một phần mười
- Thử được mà không cài gì: khởi động lại NAS là hết
- Tự gỡ khi có sự cố (xem bên dưới)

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

## Cách dùng
Tải tệp nén ở Releases, giải nén vào một thư mục chia sẻ trên `/volume1`. Vào SSH, tới thư mục đó rồi chạy:

```
sudo sh gpu.sh try        nạp và thử GPU, không cài gì
sudo sh gpu.sh keep       chạy trong vòng 5 phút nếu NAS vẫn ổn
sudo sh gpu.sh enable     tự nạp mỗi lần khởi động, chỉ bật được sau "keep"
sudo sh gpu.sh disable    thôi tự nạp
sudo sh gpu.sh status     xem tình trạng và nhật ký
sudo sh gpu.sh remove     gỡ và xoá hết
```

## Khi có sự cố
- Driver báo lỗi: tự gỡ ngay.
- Không chạy `keep`: tự gỡ sau 5 phút.
- NAS treo: tự khởi động lại, thường trong khoảng 2 phút, rồi trở về như cũ.
- Quá 5 phút vẫn treo: giữ nút nguồn để tắt rồi bật lại. Driver không tự nạp.
- Khi đã `enable`: tự tắt nếu NAS treo lúc nạp, mất điện đột ngột 2 lần liền, hoặc DSM được cập nhật.
- Không vào được DSM: thêm `gpu_intel=off` vào dòng lệnh nhân (cmdline) của loader.

Hãy mở Issue kèm tệp `state/log.txt`, kể cả khi chạy tốt, và cho biết CPU cùng bản DSM của bạn.

## Sắp ra mắt: driver NVIDIA 550
Dành cho máy DVA3221 có card NVIDIA, sẽ nằm ở kho riêng.

**Để làm gì.** DSM của DVA3221 kèm driver NVIDIA 440. Card mới không chạy với bản đó, phần mềm cần CUDA mới cũng vậy. Bản 550.163.01 là nhánh cuối còn hỗ trợ nhân cũ 4.4 của DSM.

**Dự kiến mang lại**
- Dùng được card RTX 30 và RTX 40, thứ driver 440 không nhận, bên cạnh các card cũ hơn
- CUDA tới 12.4 cho phần mềm AI và container
- Nền tảng để NextSurveillance nhận dạng bằng card NVIDIA

**Đang tới đâu.** Đã biên dịch được cho DSM 7.2 và 7.3. **Chưa từng nạp trên máy có card thật**, nên chưa hứa được điều gì và chưa có tệp tải. Card RTX 50 cần driver 570 trở lên, mà bản đó không hỗ trợ nhân này.

## Giấy phép
GPL-2.0, xem `LICENSE`. Driver dựng từ mã nguồn nhân mà Synology công bố theo GPL, có sửa đổi. `gpu_test` có kèm thư viện C của GNU (LGPL-2.1).

**Mã nguồn:** trong ít nhất ba năm kể từ mỗi bản phát hành, ai yêu cầu cũng được nhận đầy đủ mã nguồn của các tệp này, chi phí không quá tiền gửi. Mở Issue để yêu cầu.

Không có bảo hành. Không liên kết với Synology Inc., Intel hay NVIDIA.
