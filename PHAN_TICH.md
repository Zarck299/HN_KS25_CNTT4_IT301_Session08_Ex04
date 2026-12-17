# Phân tích và thiết kế: lịch sử xem Galaxy Play

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem lịch sử** | Chọn `1` (`str`), rồi chọn `1` (mới nhất trước) hoặc `2` (cũ nhất trước) (`str`) | Chuỗi `A -> B -> ... -> None` (xuôi hoặc ngược) và `<n> mục` | Menu phụ hoặc menu chính sai (`x`, `0`, `9`, rỗng): `Lựa chọn không hợp lệ.` |
| **2. Xem một phim** | Chọn `2` (`str`), tên phim (`str`, `1..40` ký tự sau `.strip()`) | `Đã ghi <tên> vào lịch sử.` (và thông báo bỏ mục cũ nhất nếu vượt `6` mục) | Tên trống hoặc dài hơn 40 ký tự: `Lỗi: Tên phim phải có từ 1 đến 40 ký tự`<br>Vượt quá `6` mục: tự động bỏ mục ở `head` để giữ tối đa `6` mục |
| **3. Xóa mục vừa xem** | Chọn `3` (`str`) | `Đã xóa mục vừa xem: <tên>.` | Lịch sử rỗng (`size == 0`): `Lỗi: Lịch sử xem đang trống` (bên dưới `remove_last()` báo `IndexError("danh sách rỗng, không có phần tử để xóa")`)<br>Còn `1` node: đưa `head = None`, `tail = None`, `size = 0` |
| **4. Nhập mục cũ từ thiết bị khác** | Chọn `4` (`str`), tên phim (`str`, `1..40` ký tự sau `.strip()`) | `Đã nhập <tên> vào đầu lịch sử.` | Kiểm tra tên trước: sai tên báo `Lỗi: Tên phim phải có từ 1 đến 40 ký tự`<br>Đã đủ `6` mục (`size >= 6`): `Lỗi: Lịch sử đã đủ 6 mục, không nhập thêm mục cũ` |
| **5. Thoát** | Chọn `5` (`str`) | `Tạm biệt.` và thoát vòng lặp | Lựa chọn khác `1-5`: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Khởi tạo `history = make_history()` (danh sách liên kết đôi mẫu 4 mục: `head` là cũ nhất, `tail` là mới nhất, `size = 4`).
2. Vào vòng lặp chính:
   * Gọi `show_menu()` in menu `1..5`.
   * Đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   * Nếu `choice == "1"`:
     * In `1. Mới nhất trước  2. Cũ nhất trước`, đọc `order = input("Chọn thứ tự: ").strip()`.
     * Nếu `order == "1"`: in `history.to_text_backward()` và `<history.size> mục`.
     * Nếu `order == "2"`: in `history.to_text()` và `<history.size> mục`.
     * Nếu khác `"1"` và `"2"`: in `Lựa chọn không hợp lệ.`.
   * Nếu `choice == "2"`:
     * Đọc `title_text = input("Tên phim: ")`, gọi `watch(history, title_text)`; bắt `ValueError` in `Lỗi: <thông báo>`, nếu thành công in `Đã ghi <tên> vào lịch sử.` (và báo mục cũ nhất bị bỏ nếu có).
   * Nếu `choice == "3"`:
     * Gọi `undo_last(history)`; bắt `ValueError` in `Lỗi: <thông báo>`, nếu thành công in `Đã xóa mục vừa xem: <tên>.`.
   * Nếu `choice == "4"`:
     * Đọc `title_text = input("Tên phim: ")`, gọi `import_old(history, title_text)` (kiểm tra tên trước, sau đó kiểm tra đủ `6` mục); bắt `ValueError` in `Lỗi: <thông báo>`, nếu thành công in `Đã nhập <tên> vào đầu lịch sử.`.
   * Nếu `choice == "5"`:
     * In `Tạm biệt.` và thoát vòng lặp.
   * Nếu khác `"1".."5"`:
     * In `Lựa chọn không hợp lệ.`.

## 3. Sơ đồ prev, next

Quy ước: `head` trỏ tới mục cũ nhất (`head.prev` luôn là `None`), `tail` trỏ tới mục vừa xem (`tail.next` luôn là `None`).

### A. `remove_first` khi có 3 node (`[A] <-> [B] <-> [C]`, `head=A, tail=C, size=3`)
* **Trước:** `None <- [A] <-> [B] <-> [C] -> None` (`head=A`, `tail=C`, `size=3`).
* **Sau:** `None <- [B] <-> [C] -> None` (`head=B`, `B.prev=None`, `tail=C`, `A.prev=A.next=None`, `size=2`).

### B. `remove_first` khi có 1 node (`[A]`, `head=A, tail=A, size=1`)
* **Trước:** `None <- [A] -> None` (`head=A`, `tail=A`, `size=1`).
* **Sau:** `head=None`, `tail=None`, `size=0`.

### C. `remove_last` khi có 3 node (`[A] <-> [B] <-> [C]`, `head=A, tail=C, size=3`)
* **Trước:** `None <- [A] <-> [B] <-> [C] -> None` (`head=A`, `tail=C`, `size=3`).
* **Sau:** `None <- [A] <-> [B] -> None` (`head=A`, `tail=B`, `B.next=None`, `C.prev=C.next=None`, `size=2`).

### D. `remove_last` khi có 1 node (`[A]`, `head=A, tail=A, size=1`)
* **Trước:** `None <- [A] -> None` (`head=A`, `tail=A`, `size=1`).
* **Sau:** `head=None`, `tail=None`, `size=0`.

## 4. Danh sách đơn và danh sách đôi

| Thao tác | Danh sách đơn (Big-O) | Danh sách đôi (Big-O) | Ghi chú |
|---|---|---|---|
| `add_first` (thêm đầu) | O(1) | O(1) | Danh sách đôi không duyệt, nối `new.next = head`, `head.prev = new`, `head = new`, tăng `size` |
| `add_last` (thêm cuối) | O(1) nếu có `tail`; O(n) nếu không có `tail` | O(1) | Danh sách đôi nối `new.prev = tail`, `tail.next = new`, `tail = new`, tăng `size` |
| `remove_first` (xóa đầu) | O(1) | O(1) | Danh sách đôi dời `head = head.next`, đặt `head.prev = None` (nếu còn node), giảm `size` |
| `remove_last` (xóa cuối) | O(n) | O(1) | Danh sách đơn phải duyệt tìm node áp chót; danh sách đôi dùng trực tiếp `tail.prev` |
| In "mới nhất trước" | O(n) | O(n) | Danh sách đơn phải đảo hoặc đệ quy/duyệt ngược; danh sách đôi duyệt trực tiếp từ `tail` theo `prev` |

Bộ nhớ thêm mỗi node: Danh sách liên kết đơn chỉ tốn thêm **1 tham chiếu (`next`)** trên mỗi node, trong khi danh sách liên kết đôi tốn thêm **2 tham chiếu (`prev` và `next`)** trên mỗi node (đổi lại thao tác ở `tail` và duyệt ngược trở nên trực tiếp).