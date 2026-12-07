# Trả lời N1

Chọn **No, keep planning** ở bước 1. Gọi `sort` trực tiếp trên danh sách hiện có sẽ sắp xếp tại chỗ, làm thay đổi thứ tự danh sách gốc mà màn hình lịch sử cần giữ. Kế hoạch cần được sửa để sắp xếp trên bản sao và trả về một mảng mới.

Kế hoạch cũng chưa nêu rõ cách xử lý các trường hợp biên: việc không có hạn (`due: null`) phải đứng sau mọi việc có hạn; các việc cùng hạn phải giữ nguyên thứ tự đầu vào; và những việc đã xong vẫn cần được xếp theo hạn, kể cả việc đã xong nhưng không có hạn (nằm cuối nhóm đã xong). Hàm cũng cần xử lý danh sách rỗng.
