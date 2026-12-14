# Phân tích lỗi: gộp danh sách phát được chia sẻ

## 1. Hình vẽ hai danh sách sau lệnh target.tail.next = source.head
Sau khi thực hiện  target.tail.next = source.head :
- Danh sách  mine  có  head -> ZM001 -> ZM002 -> ZM003(1) -> ZM003(2) -> ZM004 -> ZM005 -> None .
- Danh sách  shared  có  head -> ZM003(2) -> ZM004 -> ZM005 -> None  (cùng trỏ tới  tail  là  ZM005 ).
- Các node  ZM003  thứ hai,  ZM004 ,  ZM005  nằm trên chuỗi liên kết chung của cả hai danh sách  mine  và  shared  (hai danh sách dùng chung các node này từ sau  ZM003(1)  trở đi).

## 2. Vì sao ZM006 xuất hiện trong danh sách của tôi?
Khi gọi  shared.add_last("ZM006") , phương thức  add_last  nối node mới  ZM006  vào  shared.tail.next  (node  ZM005 ) và cập nhật  shared.tail = node_ZM006 . Vì chuỗi node của  mine  đã nối thẳng vào  shared.head  ( ZM003(2) -> ZM004 -> ZM005 ), việc nối thêm vào sau  ZM005  làm  ZM006  xuất hiện ngay ở cuối chuỗi của  mine  luôn.

## 3. mine.tail trỏ tới đâu sau lệnh nối? Gọi mine.add_last("ZM007") thì hai danh sách ra sao?
- Sau lệnh  target.tail.next = source.head ,  mine.tail   vẫn trỏ tới node  ZM003  thứ nhất  (node cuối cũ của  mine ), không trỏ tới  ZM005 .
- Nếu gọi  mine.add_last("ZM007") ,  add_last  sẽ nối  ZM007  ngay sau  mine.tail  ( ZM003  thứ nhất), làm đứt/ghi đè liên kết  .next  của  ZM003  thứ nhất tới  ZM003  thứ hai — khiến các node  ZM003  (thứ hai),  ZM004 ,  ZM005  biến mất khỏi  mine , trong khi  shared  vẫn giữ chuỗi từ  ZM003  (thứ hai) tới  ZM005  (và  shared.tail  vẫn là  ZM005 ).

## 4. Cách đưa từng bài của source vào target để hai danh sách độc lập
Duyệt từng node của  source  từ  source.head  đến  None , tạo node mới cho mỗi bài chưa có bằng cách gọi phương thức có sẵn  target.add_last(current.value) .  add_last  tự khởi tạo  Node(value)  riêng biệt, tự cập nhật  head  (nếu rỗng),  tail  và  size  của  target , nên hai danh sách hoàn toàn độc lập.

## 5. Cách kiểm tra bài đã có; khi nào tăng biến đếm
- Gọi  target.find(current.value) : nếu trả về  None  nghĩa là bài chưa có trong  target  (nếu trả về vị trí  >= 0  thì bỏ qua).
- Chỉ khi  target.find(current.value) is None , ta gọi  target.add_last(current.value)  và tăng biến đếm  added_count += 1 .

## 6. Vì sao target rỗng báo AttributeError? Cách mới có cần xử lý riêng không?
- Khi  target  rỗng,  target.tail  là  None , nên biểu thức  target.tail.next  gọi thuộc tính  .next  trên  None  và gây  AttributeError: 'NoneType' object has no attribute 'next' .
- Cách mới duyệt  source  và gọi  target.add_last(...)  nên không chạm vào  target.tail.next  trực tiếp; khi  target  rỗng, lời gọi  add_last  đầu tiên tự gán  target.head = node  và  target.tail = node , không cần nhánh xử lý riêng cho  target.tail is None .

## 7. Chi phí của cách làm đúng theo n và m; phần tốn nhất
- Với  n  là số bài ban đầu của  target  và  m  là số bài của  source : mỗi bài trong  source  (tối đa  m  bài) gọi  target.find(...)  tốn tối đa  O(n + m)  bước so sánh, và gọi  add_last  tốn  O(1)  mỗi lần. Tổng thời gian là   O(m \cdot (n + m))   (tức  O(n \cdot m + m^2) ), bộ nhớ phụ là   O(1)   (chỉ dùng vài con trỏ và biến đếm, không tạo list/set phụ).
-  Phần tốn nhất:  Các lần gọi  target.find(...)  lặp qua danh sách  target  đang dài dần lên tới  n + m  phần tử.

## 8. Khi nào nối thẳng hai danh sách là chấp nhận được?
Nối thẳng  target.tail.next = source.head  chỉ chấp nhận được khi  không cần giữ tính độc lập giữa hai danh sách  (ví dụ:  source  bị hủy/không dùng tiếp sau khi gộp, không sửa thêm trên  source  hoặc phần nối chung của  target ),  không yêu cầu khử trùng lặp , và  đã xử lý trường hợp  target  rỗng  ( target.head is None ) cũng như cập nhật lại  target.tail  và  target.size .