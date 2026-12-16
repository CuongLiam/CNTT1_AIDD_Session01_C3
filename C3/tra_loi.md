# Bài C3: Bảng trường hợp cho bộ lọc sắp đến hạn

## Bảng trường hợp (`cases`)

| Tên hàng | Thời điểm | Mong đợi | Lý do chọn |
|---|---|---|---|
| `A 09:00 07/12` | `new Date(2026, 11, 7, 9, 0)` | `'T2,T4,T6'` | Kiểm tra đồng thời việc chưa xong hạn hôm nay (`T2`), việc chưa xong hạn ngày mai (`T4`, `T6`) và loại việc đã xong (`T5`), giúp bắt lỗi quên điều kiện `!t.done`, lỗi chỉ lọc hôm nay hoặc chỉ lọc ngày mai. |
| `B 06:30 08/12` | `new Date(2026, 11, 8, 6, 30)` | `'T4,T6'` | Kiểm tra thời điểm sáng sớm trước 07:00 giờ Việt Nam (khi giờ UTC vẫn là `2026-12-07`), giúp bắt bản sai lấy ngày theo giờ UTC khiến `T2` bị tính nhầm là hạn hôm nay. |
| `C 10:00 31/12` | `new Date(2026, 11, 31, 10, 0)` | `'T7'` | Kiểm tra ngày cuối tháng/cuối năm để bắt bản sai tính ngày mai bằng cách cộng `1` trực tiếp vào số ngày (`2026-12-32`) thay vì sang ngày `2027-01-01` của `T7`. |
| `D 09:00 09/12` | `new Date(2026, 11, 9, 9, 0)` | `''` | Kiểm tra ngày không có việc nào đến hạn trong hôm nay hoặc ngày mai để bắt lỗi lọt việc quá hạn (`T1`, `T2`, `T4`, `T6`), việc còn xa (`T7`) hoặc việc chưa có hạn (`T8` với `due: null`). |
