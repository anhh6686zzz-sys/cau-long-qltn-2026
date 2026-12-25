# Giải Cầu Lông Sinh Viên Khoa QLTN 2026

Trang web theo dõi **lịch thi đấu, bảng xếp hạng, sơ đồ Knockout và chi tiết người tham gia** cho từng trận đấu.

- **Thời gian:** Ngày 26/12/2026 và 27/12/2026
- **Địa điểm:** Nhà thi đấu Trường Đại học Nông Lâm Thái Nguyên

## Cách cập nhật tỉ số

1. **Cập nhật trực tuyến cho mọi người cùng xem:** Mở file `lich-thi-dau-qltn-2026.csv` ngay trên GitHub, nhập `Tỉ số đội 1`, `Tỉ số đội 2`, `Chi tiết set / Ghi chú` rồi bấm **Commit changes**. Cloudflare Pages / GitHub Pages sẽ tự động cập nhật trang web.
2. **Cập nhật từ file Excel cục bộ (trong nhà thi đấu):** Mở trang web → bấm **Nạp file Excel / CSV** → chọn file Excel/CSV của bạn → bật **Tự động cập nhật (5s)** hoặc bấm **Tải lại** sau mỗi lần lưu.
3. **Sửa nhanh trên trình duyệt:** Bấm vào bất kỳ trận nào để xem chi tiết VĐV và nhập tỉ số tạm thời, sau đó bấm **Xuất Excel tỉ số** để tải file về.

## Triển khai trên Cloudflare Pages

- Kết nối repository này trong Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
- **Framework preset:** `None`
- **Build command:** *(để trống)*
- **Build output directory:** `/`
