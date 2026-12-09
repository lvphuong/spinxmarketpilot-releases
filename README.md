# MarketPilot Desktop

Bản cài đặt MarketPilot cho máy tính. Mã nguồn không nằm ở đây; repository này chỉ chứa các bản phát hành.

## Tải về

| Hệ điều hành | Tệp |
|---|---|
| macOS (Apple Silicon: M1, M2, M3, M4…) | [MarketPilot-macOS-arm64.dmg](https://github.com/lvphuong/spinxmarketpilot-releases/releases/latest/download/MarketPilot-macOS-arm64.dmg) |
| macOS (Intel) | [MarketPilot-macOS-x64.dmg](https://github.com/lvphuong/spinxmarketpilot-releases/releases/latest/download/MarketPilot-macOS-x64.dmg) |
| Windows 10/11 (64-bit) | [MarketPilot-Windows-x64-setup.exe](https://github.com/lvphuong/spinxmarketpilot-releases/releases/latest/download/MarketPilot-Windows-x64-setup.exe) |

Không biết máy Mac dùng chip gì: menu Apple → Giới thiệu về máy Mac → dòng "Chip" (Apple M…) hoặc "Bộ xử lý" (Intel).

## Cài đặt

- **macOS**: mở tệp `.dmg`, kéo MarketPilot vào thư mục Applications. Bản macOS được ký bằng chứng chỉ Developer ID và
  đã được Apple kiểm tra (notarize).
- **Windows**: chạy `MarketPilot-Windows-x64-setup.exe`. Nếu Windows SmartScreen cảnh báo, chọn "Thông tin thêm" →
  "Vẫn chạy" (khi bộ cài chưa có chữ ký Authenticode).

Lần mở đầu, chọn **Tất cả trong máy này** (dữ liệu nằm trên máy) hoặc **Kết nối server MarketPilot** của công ty.

## Cập nhật

Ứng dụng tự kiểm tra bản mới (biểu tượng ở thanh menu → Kiểm tra cập nhật). Mỗi bản cập nhật được ký bằng khóa của
MarketPilot và gắn với số phiên bản; ứng dụng từ chối bản không có chữ ký hợp lệ. Dữ liệu và cài đặt được giữ nguyên.

Kiểm tra tệp tải về: so mã SHA-256 với `SHA256SUMS-macOS.txt` / `SHA256SUMS-Windows.txt` trong mỗi bản phát hành.
