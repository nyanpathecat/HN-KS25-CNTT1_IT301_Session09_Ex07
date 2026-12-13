# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản (mã hiện tại)

`self.waiting = deque()`, `self.recent = deque(maxlen=3)`.
Mã hiện tại: `add` dùng `append`, `add_urgent` dùng `append`, `serve` dùng `pop`.
Cột "recent" ghi từ phải sang trái là cũ → mới, tức là đọc từ trái sang phải là mới nhất trước.

| Thao tác | waiting (trái → phải) | recent | Trả về |
|---|---|---|---|
| `add("YC01")` | `YC01` | `[]` | — |
| `add("YC02")` | `YC01, YC02` | `[]` | — |
| `add("YC03")` | `YC01, YC02, YC03` | `[]` | — |
| `add_urgent("GAP1")` | `YC01, YC02, YC03, GAP1` | `[]` | — |
| `serve()` | `YC01, YC02, YC03` | `[GAP1]` | `GAP1` |
| `serve()` | `YC01, YC02` | `[YC03, GAP1]` | `YC03` |
| `serve()` | `YC01` | `[YC02, YC03, GAP1]` | `YC02` |
| `add("YC04")` | `YC01, YC04` | `[YC02, YC03, GAP1]` | — |
| `serve()` | `YC04` | `[YC01, YC02, YC03]` | `YC01` |
| `serve()` | `()` (rỗng) | `[YC04, YC01, YC02]` | `YC04` |
| `serve()` | `()` (rỗng) | không đổi | `IndexError: pop from an empty deque` |

Kết quả ba lượt phục vụ đầu: `['GAP1', 'YC03', 'YC02']`.

**Hàng đang hoạt động như ADT nào:** như **ngăn xếp (Stack)**, LIFO. `add` thêm vào bên phải (`append`), `serve` lấy ra cũng ở bên phải (`pop`). Thêm một đầu, lấy cùng đầu đó. Với hàng đợi phải dùng `append` và `popleft` (thêm một đầu, lấy đầu kia).

## 2. Vì sao GAP1 vẫn ra đầu tiên

Vì `serve` lấy phần tử **cuối** deque, mà GAP1 là phần tử vào **sau cùng**. GAP1 ra đầu chỉ do tình cờ thứ tự vào, không phải do `add_urgent` đưa lên đầu hàng: `add_urgent` đang dùng `append`, giống hệt `add`.

Nếu sau GAP1 thêm một yêu cầu thường, ví dụ `add("YC04")`, thì deque thành `YC01, YC02, YC03, GAP1, YC04`. Lượt phục vụ kế tiếp trả `YC04`, tức là yêu cầu thường chen trước yêu cầu gấp. Như vậy yêu cầu gấp vẫn phải chờ, đúng như trưởng ca phản ánh.

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

```python
def add(self, code):
    self.waiting.append(code)          # thường: cuối hàng

def add_urgent(self, code):
    self.waiting.appendleft(code)      # gấp: đầu hàng

def serve(self):
    if not self.waiting:               # hàng rỗng
        return None
    code = self.waiting.popleft()      # lấy đầu hàng
    self.recent.appendleft(code)
    return code
```

`add_urgent` dùng `appendleft` để đưa yêu cầu gấp lên đầu hàng. `serve` dùng `popleft` để lấy đúng đầu hàng. Như vậy mới đúng bảng "dùng deque làm Queue": `append` + `popleft`.

**Hai yêu cầu gấp G1 rồi G2:** G2 được phục vụ trước, rồi G1, rồi mới đến các yêu cầu thường. Đúng đặc tả: "nhiều yêu cầu gấp thì cái đến sau đứng trước". Vì mỗi lần `appendleft` đẩy yêu cầu mới vào sát đầu, yêu cầu gấp đến sau nằm trước yêu cầu gấp đến trước.

## 4. Hàng rỗng

`serve` kiểm tra `if not self.waiting: return None` **trước** khi gọi `popleft()`. Nhờ vậy không còn `IndexError`, màn hình chỉ hiện "Không còn yêu cầu" (giá trị `None`).

**Không ghi `None` vào `recent`.** `None` không phải mã yêu cầu, không có khách nào được phục vụ. Ghi vào sẽ đẩy mất một mã thật khỏi `deque(maxlen=3)` và làm sai bảng kiểm tra của trưởng ca. Vì vậy lệnh `self.recent.appendleft(code)` chỉ chạy khi đã lấy được mã thật.

## 5. recent với maxlen

`recent = deque(maxlen=3)` và `appendleft`: mã mới nhất luôn nằm bên trái. Khi đã đủ 3 mã, `appendleft` thêm mã mới vào trái và **mã cũ nhất ở bên phải tự bị bỏ**. Ví dụ `[B, C, D]` rồi thêm `E` thành `[E, B, C]`: `D` bị bỏ.

Nếu đổi sang `append` (mã mới nhất nằm bên phải) thì mã cũ nhất ở bên trái bị bỏ, và `recent_list` phải đảo thứ tự:

```python
def recent_list(self):
    return list(reversed(self.recent))
```

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng: `serve()` | `None`, `recent_list() == []` | đúng |
| Chỉ yêu cầu gấp: `add_urgent("G1")`, `add_urgent("G2")`, `serve()` ×3 | `G2`, `G1`, `None`; `recent_list() == ["G1", "G2"]` | đúng |
| Phục vụ 5 lượt: `add` A,B,C,D,E rồi `serve()` ×5, `recent_list()` | `["E", "D", "C"]` | đúng |
| Xen kẽ: `add("A")`, `serve()`, `add_urgent("G1")`, `add("B")`, `serve()` ×3 | `A`, `G1`, `B`, `None`; `recent_list() == ["B", "G1", "A"]` | đúng |

Chạy tay bộ xen kẽ:

| Thao tác | waiting | recent (mới nhất trước) |
|---|---|---|
| `add("A")` | `A` | `[]` |
| `serve()` → `A` | rỗng | `[A]` |
| `add_urgent("G1")` | `G1` | `[A]` |
| `add("B")` | `G1, B` | `[A]` |
| `serve()` → `G1` | `B` | `[G1, A]` |
| `serve()` → `B` | rỗng | `[B, G1, A]` |
| `serve()` → `None` | rỗng | `[B, G1, A]` |

## 7. Big-O sau khi sửa

Với `n` là số yêu cầu đang chờ và `k = 3` là `maxlen` của `recent`:

| Thao tác | Big-O | Lý do |
|---|---|---|
| `add(code)` | O(1) | `append` ở đầu phải deque |
| `add_urgent(code)` | O(1) | `appendleft` ở đầu trái deque |
| `serve()` | O(1) | kiểm tra rỗng O(1), `popleft` O(1) |
| `recent_list()` | O(k) = O(1) | `list(self.recent)` chỉ chép tối đa 3 phần tử |

Cả bốn thao tác ở hai đầu deque đều O(1), nên tổng đài xử lý hàng nghìn cuộc gọi mỗi ngày mà không chậm dần.
