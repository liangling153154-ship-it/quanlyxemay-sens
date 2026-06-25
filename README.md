# Sổ thuê xe — Sens homestay

Ứng dụng quản lý thuê xe máy cho **Sens homestay** (người dùng: Linh). Theo dõi lượt thuê, công nợ với công ty Minh Quý, kho xe, và xuất báo cáo dạng ảnh.

Bản này dùng **chung một Google Apps Script Web App** với cơ sở KS Hòa An, nhưng ghi vào **tab dữ liệu riêng** trên Google Sheets:

- Mã cơ sở: `BASE = 'sens'` (xem trong `index.html`)
- Tab dữ liệu trên Sheets: `Rentals_Sens`
- Dữ liệu hai cơ sở hoàn toàn cách ly (khác tab).

Code logic giống hệt bản gốc; chỉ khác `BASE`, tên homestay mặc định và tiêu đề.
Web App / Apps Script: xem `google-apps-script.gs` (chỉ cần deploy một lần, phục vụ cả hai cơ sở).
