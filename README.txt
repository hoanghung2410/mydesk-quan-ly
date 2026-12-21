MYDESK – WEBSITE QUẢN LÝ CÁ NHÂN

CÁCH CHẠY
1. Giải nén file ZIP.
2. Mở thư mục quan_ly_ca_nhan.
3. Nhấp đúp index.html để mở bằng Chrome, Edge hoặc Firefox.
   Hoặc mở thư mục bằng VS Code và chạy Live Server.

CHỨC NĂNG
- Sổ cho vay: danh sách khoản vay đã lấy từ So_theo_doi_tien_cho_vay.xlsx; thêm, sửa, xóa; theo dõi đã trả và còn phải thu.
- Lịch học: dữ liệu tuần học được lấy từ Lich_hoc_tuan_sau.xlsx; chỉnh sửa lịch theo từng ngày.
- Chấm lương: dữ liệu các tháng và ca làm được lấy từ CHẤM LƯƠNG.xlsx; bấm ô để đánh dấu/bỏ đánh dấu, sửa mức lương/ca, tự tính công và tiền lương.
- Nhập lại từng file Excel để cập nhật dữ liệu từ file khác.
- Xuất từng bảng hoặc xuất chung thành Excel; sao lưu dữ liệu dạng JSON.

LƯU Ý
- Dữ liệu chỉnh sửa tự lưu trong localStorage của trình duyệt đang sử dụng.
- Nên dùng nút “Sao lưu JSON” định kỳ. Nếu xóa dữ liệu trình duyệt hoặc đổi máy/trình duyệt, dữ liệu local có thể mất.
- Thư viện đọc/ghi Excel được tải từ CDN nên cần Internet khi dùng chức năng nhập/xuất Excel.
- File Excel xuất ra là bảng dữ liệu gọn theo cấu trúc quản lý, không giữ nguyên định dạng trang trí của file gốc.
