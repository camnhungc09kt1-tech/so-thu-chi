# Sổ thu chi

App ghi thu chi cá nhân, lưu ngay trong trình duyệt của máy, dùng được khi không có mạng.

Mở app: https://camnhungc09kt1-tech.github.io/so-thu-chi/

- iPhone: mở bằng Safari, bấm Chia sẻ, chọn "Thêm vào Màn hình chính" rồi ghi sổ trong app đó.
- Android: mở bằng Chrome, bấm "Cài vào máy" ở cuối trang.

Dữ liệu chỉ nằm trên máy của người dùng. Dùng nút "Sao lưu" thường xuyên và đừng đưa tệp sao lưu lên kho này, vì kho là công khai.

Ba ví: Tiền mặt, Tài khoản, Tiết kiệm. Ô ghi nhanh hiểu `tm`, `ck`, `rút tiền 1tr`, `gửi tiết kiệm 2tr`.

Mã PIN (tùy chọn) mã hóa sổ và tệp sao lưu bằng AES-GCM, khóa tạo từ mã bằng PBKDF2. Quên mã thì không lấy lại được sổ. Tệp CSV không được mã hóa.

Khi sửa app, đổi số phiên bản `V` trong `sw.js` để các máy tải bản mới.
