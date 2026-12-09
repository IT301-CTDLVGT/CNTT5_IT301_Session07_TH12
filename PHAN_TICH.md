# Phân tích và thiết kế: bỏ mọi bài của một ca sĩ

## 1. Input / Output

| Chức năng | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_song(code, title, artist)` | `code: str`, `title: str`, `artist: str` | Chuỗi `str` dạng `"Đã thêm: MÃ_BÀI - TÊN_BÀI - CA_SĨ"` sau khi nối bài vào cuối danh sách và tăng `size`. | **Bẫy 1 (dư khoảng trắng, sai hoa/thường):** tự động `strip()` cả 3 trường, `upper()` mã bài và `title()` tên ca sĩ rồi trả về chuỗi đã chuẩn hóa (ví dụ `"Đã thêm: ZM002 - Mưa đêm - Hoàng Lan"`). **Bẫy 3 & 4 (sau khi bỏ bài cuối hoặc bỏ hết danh sách):** vẫn nối đúng vào sau `tail` mới (hoặc khởi tạo lại `head = tail = new_node` khi danh sách rỗng). |
| `count_by_artist(artist)` | `artist: str` | Số nguyên `int` là số bài của ca sĩ đó trong danh sách phát (ví dụ `3`). | **Bẫy 1 (tên viết hoa/thường hoặc thừa khoảng trắng):** chuẩn hóa tên trước khi so sánh nên `" HOÀNG LAN "` hay `"hoàng lan"` đều khớp với `"Hoàng Lan"`. **Bẫy 5 / danh sách rỗng:** trả về `0`. |
| `remove_by_artist(artist)` | `artist: str` | Chuỗi `str` dạng `"Đã bỏ k bài của <Tên Ca Sĩ>."` (với `k > 0` là số bài đã gỡ và tên ca sĩ đã chuẩn hóa). | **Bẫy 1:** dùng tên đã chuẩn hóa để so sánh và in thông báo. **Bẫy 2 (nhiều bài liền nhau, kể cả ở đầu):** gỡ hết không sót, cập nhật `head`. **Bẫy 3 (bài bị bỏ ở cuối):** lùi `tail` về node cuối mới và đảm bảo `tail.next` là `None`. **Bẫy 4 (bỏ hết mọi bài):** trả về `"Đã bỏ k bài của <Tên Ca Sĩ>."`, đặt `head = None`, `tail = None`, `size = 0`, không báo lỗi. **Bẫy 5 (không có bài nào hoặc danh sách rỗng):** giữ nguyên danh sách và trả về `"Không có bài nào của <Tên Ca Sĩ>."`. |
| `to_lines()` | Không có tham số | `list[str]` gồm các dòng đánh số từ 1, dạng `["1. MÃ_BÀI - TÊN_BÀI - CA_SĨ", ...]`. | **Danh sách trống (ban đầu hoặc sau Bẫy 4):** trả về `list[str]` gồm đúng 1 phần tử `["Danh sách phát đang trống."]`. |

## 2. Giải pháp cho remove_by_artist

- **Node cần giữ khi duyệt:** giữ node đứng ngay trước node đang xét (biến `current`, dùng để kiểm tra và gỡ `current.next`). Vì danh sách liên kết đơn chỉ có liên kết một chiều `.next`, muốn gỡ một node ở giữa hoặc cuối danh sách thì bắt buộc phải cập nhật liên kết `.next` của node đứng ngay trước nó (`current.next = current.next.next`).
- **Sau khi gỡ một node, con trỏ duyệt có bước tiếp không? Vì sao?** **Không** bước `current = current.next`. Vì ngay khi gán `current.next = current.next.next`, vị trí `current.next` đã trỏ sang một node mới chưa từng được kiểm tra. Nếu bước `current` ngay sang node đó thì bài nằm liền sau bài vừa bỏ sẽ bị nhảy qua và còn sót lại (Bẫy 2). Ta chỉ bước `current = current.next` khi node `current.next` được giữ lại.
- **Cách xử lý các bài ở đầu danh sách:** các node nằm ở đầu danh sách không có node đứng trước nên xử lý riêng bằng một vòng lặp `while` trước khi duyệt phần thân: chừng nào `self.head is not None` và ca sĩ của `self.head` khớp với ca sĩ cần bỏ, ta dời `self.head = self.head.next`, giảm `self.size -= 1` và tăng biến đếm `removed_count += 1`.
- **Nơi xác định lại `tail`:**
  - Nếu sau vòng lặp gỡ ở đầu danh sách mà `self.head is None` (danh sách ban đầu trống hoặc đã bỏ hết mọi bài — Bẫy 4), gán `self.tail = None`.
  - Ngược lại, sau khi vòng lặp `while current.next is not None:` kết thúc, `current.next` chắc chắn là `None`, nghĩa là `current` đang đứng đúng tại node cuối cùng còn lại của danh sách (kể cả khi các bài cuối cũ bị gỡ — Bẫy 3), nên gán `self.tail = current`.

## 3. Chạy tay: bỏ các bài của Hoàng Lan trên ví dụ sáu bài

Danh sách ban đầu (`size = 6`, `head = ZM001`, `tail = ZM006`):
`ZM001 (Hoàng Lan) -> ZM002 (Hoàng Lan) -> ZM003 (Minh Khôi) -> ZM004 (Hoàng Lan) -> ZM005 (Thu An) -> ZM006 (Thu An) -> None`

| Bước | Con trỏ duyệt đang ở | Node đang xét | Gỡ hay giữ | Danh sách sau bước này |
|---|---|---|---|---|
| 1 | `head = ZM001` (vòng lặp gỡ đầu) | `ZM001` (Hoàng Lan) | Gỡ (`head = ZM002`, `size = 5`, `removed = 1`) | `ZM002 -> ZM003 -> ZM004 -> ZM005 -> ZM006 -> None` |
| 2 | `head = ZM002` (vòng lặp gỡ đầu) | `ZM002` (Hoàng Lan) | Gỡ (`head = ZM003`, `size = 4`, `removed = 2`) | `ZM003 -> ZM004 -> ZM005 -> ZM006 -> None` |
| 3 | `head = ZM003` (dừng vòng lặp đầu, gán `current = ZM003`) | `ZM003` (Minh Khôi) | Giữ | `ZM003 -> ZM004 -> ZM005 -> ZM006 -> None` |
| 4 | `current = ZM003` | `current.next = ZM004` (Hoàng Lan) | Gỡ (`ZM003.next = ZM005`, `size = 3`, `removed = 3`; giữ nguyên `current = ZM003`) | `ZM003 -> ZM005 -> ZM006 -> None` |
| 5 | `current = ZM003` | `current.next = ZM005` (Thu An) | Giữ (bước `current = ZM005`) | `ZM003 -> ZM005 -> ZM006 -> None` |
| 6 | `current = ZM005` | `current.next = ZM006` (Thu An) | Giữ (bước `current = ZM006`) | `ZM003 -> ZM005 -> ZM006 -> None` |

Kết thúc vòng lặp vì `current.next` là `None`. Cập nhật `tail = current = ZM006` (`tail.next` là `None`, `size = 3`). Trả về: `"Đã bỏ 3 bài của Hoàng Lan."`.

## 4. Mã giả của remove_by_artist

```text
HÀM remove_by_artist(artist):
    target_artist ← chuẩn_hóa(artist)   // strip() rồi title()
    removed_count ← 0

    // Bước 1: Gỡ mọi node ở đầu danh sách có ca sĩ là target_artist
    TRONG KHI head ≠ None VÀ lấy_ca_sĩ(head) == target_artist:
        head ← head.next
        size ← size - 1
        removed_count ← removed_count + 1

    // Bước 2: Kiểm tra danh sách có rỗng không; nếu không thì duyệt phần còn lại
    NẾU head == None:
        tail ← None
    NGƯỢC LẠI:
        current ← head
        TRONG KHI current.next ≠ None:
            NẾU lấy_ca_sĩ(current.next) == target_artist:
                current.next ← current.next.next   // nối tắt để gỡ node, không bước current
                size ← size - 1
                removed_count ← removed_count + 1
            NGƯỢC LẠI:
                current ← current.next             // giữ node, bước tiếp
        tail ← current                             // current đang là node cuối cùng

    // Bước 3: Trả về thông báo kết quả
    NẾU removed_count == 0:
        TRẢ VỀ "Không có bài nào của " + target_artist + "."
    TRẢ VỀ "Đã bỏ " + removed_count + " bài của " + target_artist + "."
```

## 5. Big-O thời gian (n là số bài)

| Chức năng | Big-O | Lý do |
|---|---|---|
| `add_song` | **O(1)** | Có con trỏ `tail` trỏ sẵn tới bài cuối nên chỉ cần tạo node mới, nối vào `tail.next` và cập nhật `tail`, không phải duyệt danh sách. |
| `count_by_artist` | **O(n)** | Phải duyệt qua toàn bộ `n` node từ `head` đến `None` một lần để kiểm tra và đếm từng bài. |
| `remove_by_artist` | **O(n)** | Chỉ duyệt danh sách đúng một lần từ `head` đến `None`; ở mỗi bước lặp hoặc gỡ một node hoặc tiến con trỏ thêm một node, nên tổng số bước tỷ lệ tuyến tính với `n`. |
| `to_lines` | **O(n)** | Duyệt qua tất cả `n` node từ `head` đến `None` để định dạng và ghép thành danh sách các dòng hiển thị. |

Cách "tìm và bỏ một bài" lặp lại nhiều lần tốn **O(n²)** trong trường hợp xấu nhất, vì nếu có `k` bài cần bỏ (với `k` tỷ lệ theo `n`, ví dụ nửa sau danh sách đều là bài của ca sĩ cần bỏ), mỗi lần gọi thao tác tìm từ `head` phải đi qua nhiều node đã giữ ở đầu (tốn tới `O(n)` bước) rồi lặp lại tới `O(n)` lần, khiến tổng chi phí lên tới bậc `n²` thay vì `O(n)` khi gỡ tất cả trong một lần duyệt.
