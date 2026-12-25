# Giải Cầu Lông Sinh Viên Khoa QLTN 2026

Trang web theo dõi **lịch thi đấu, bảng xếp hạng, sơ đồ Knockout và chi tiết người tham gia** cho từng trận đấu.

- **Thời gian:** Ngày 26/12/2026 và 27/12/2026
- **Địa điểm:** Nhà thi đấu Trường Đại học Nông Lâm Thái Nguyên

## Hai chế độ sử dụng

1. **Người tham gia / Người xem (chỉ đọc):**
   - `https://cau-long-qltn-2026.anhh6686zzz.workers.dev/`
   - Xem lịch đấu, BXH, Knockout, bấm vào từng trận xem VĐV. Tự động làm mới tỉ số mỗi 30 giây.
2. **Ban Tổ Chức / Admin (có quyền sửa & xuất bản):**
   - `https://cau-long-qltn-2026.anhh6686zzz.workers.dev/admin.html` (hoặc bấm nút **🔒 BTC** ở góc phải).
   - Nạp file Excel/CSV cục bộ, sửa nhanh tỉ số từng trận, xuất Excel sao lưu.
   - Bấm **☁️ Xuất bản lên Web** (dùng **GitHub Fine-grained Token** quyền `Contents: Read and write` chỉ trên repo này — token chỉ lưu trên máy BTC, không lưu trên web) để ghi thẳng tỉ số lên GitHub cho toàn bộ người xem thấy sau ~30–60 giây.

## Cách tạo Token BTC (chỉ làm 1 lần trên máy BTC)

1. Vào GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. **Repository access:** chọn **Only select repositories** → `anhh6686zzz-sys/cau-long-qltn-2026`.
3. **Permissions → Repository permissions → Contents:** chọn **Read and write**.
4. Bấm **Generate token**, copy và dán vào ô **Token BTC (GitHub)** trên trang `/admin.html` → bấm **Lưu token**.
