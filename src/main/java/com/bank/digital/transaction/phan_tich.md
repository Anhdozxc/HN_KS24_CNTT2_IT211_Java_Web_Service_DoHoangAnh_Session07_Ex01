Việc chèn code tính thời gian thủ công vào trong lớp service vi phạm nguyên tắc Đơn nhiệm (SRP - Single Responsibility Principle).
Nguyên nhân là vì lớp service vừa xử lý nghiệp vụ chính vừa đảm nhận thêm nhiệm vụ đo hiệu năng và ghi log thời gian thực thi. Điều này làm lớp có nhiều trách nhiệm, gây khó bảo trì khi cần thay đổi cách đo thời gian hoặc logging.

Ngoài ra, còn vi phạm nguyên tắc Phân tách mối bận tâm (Separation of Concerns - SoC) vì logic kỹ thuật đo hiệu năng bị chèn trực tiếp vào logic nghiệp vụ, làm mã nguồn khó đọc và khó mở rộng.