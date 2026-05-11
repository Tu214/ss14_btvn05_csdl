Phần A: Bản vẽ thiết kế kiến trúc
1. Luồng xử lý dữ liệu (Flowchart)
    Bắt đầu: Nhận thông tin (BN, Bác sĩ, Ngày, Khoa).

    Chốt chặn 1 (Kiểm tra nội trú): Truy vấn bảng Beds. Nếu patient_id đã tồn tại ở bất kỳ giường nào -> Báo lỗi ngay.

    Mốc khởi tạo Giao dịch: START TRANSACTION.

    Truy vấn phụ: Gọi FindAvailableBed.

    Chốt chặn 2 (Hết giường): Nếu kết quả trả về NULL -> ROLLBACK và báo lỗi "Khoa đã hết giường".

    Thực thi đồng bộ:

    Tự động tính appointment_id mới (Max + 1).

    INSERT vào bảng Appointments.

    UPDATE bảng Beds để gán patient_id.

    Xác nhận: COMMIT giao dịch.

2. Thiết kế giao tiếp
    Cơ chế: Master Procedure sử dụng một biến local (v_bed_id) để nhận giá trị từ tham số OUT của Sub-procedure.

    Logic trả về: Nếu tìm thấy, trả về ID giường (INT). Nếu không, trả về NULL.