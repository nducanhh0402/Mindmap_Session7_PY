# 📌 HỆ THỐNG KIẾN THỨC: SESSION 07 - STRING (CHUỖI TRONG PYTHON)

Tài liệu này được biên soạn chi tiết theo cấu trúc sơ đồ tư duy (Mindmap) giúp sinh viên dễ dàng import hoặc tự vẽ lại trên các công cụ như Xmind, GitMind, Canva,...

---

## 🌳 BANNER CHÍNH: SESSION 07 - STRING

### 1. Lesson 01: Tổng quan về String (Overview)
* **Định nghĩa (Definition)**
    * Là chuỗi các ký tự (characters) được đặt trong các dấu bao bọc.
    * Sử dụng dấu nháy đơn: `'đây là string'`
    * Sử dụng dấu nháy kép: `"đây là string"`
    * Sử dụng ba dấu nháy (đơn hoặc kép) cho chuỗi nhiều dòng (Multiline string):
      ```python
      '''Dòng 1
      Dòng 2
      Dòng 3'''
      ```
* **Tính chất đặc trưng (Immutability)**
    * Chuỗi trong Python là **Bất biến (Immutable)**.
    * Không thể thay đổi, thêm hoặc xóa trực tiếp từng ký tự tại một vị trí sau khi chuỗi đã được tạo.
    * *Ví dụ:* `s = "Python"`; lệnh `s[0] = "J"` sẽ gây lỗi `TypeError`.
* **Hàm đo độ dài (Length)**
    * Cú pháp: `len(string)`
    * Trả về: Tổng số lượng ký tự có trong chuỗi (bao gồm cả khoảng trắng và ký tự đặc biệt).
* **Hệ thống Chỉ mục (Indexing)**
    * Giúp truy cập vào một ký tự cụ thể tại vị trí mong muốn: `string[index]`
    * **Chỉ mục dương (Positive Indexing):** Đi từ trái sang phải, bắt đầu từ `0` đến `len(s) - 1`.
    * **Chỉ mục âm (Negative Indexing):** Đi từ phải sang trái, bắt đầu từ `-1` đến `-len(s)`.

### 2. Lesson 02: Slicing + Toán tử chuỗi (Slicing & Operators)
* **Toán tử chuỗi (String Operators)**
    * **Phép cộng chuỗi (`+`):** Dùng để nối (concatenate) các chuỗi lại với nhau.
        * *Ví dụ:* `"Hello " + "World"` $ightarrow$ `"Hello World"`
    * **Phép nhân chuỗi (`*`):** Dùng để lặp lại (replicate) chuỗi nhiều lần với một số nguyên.
        * *Ví dụ:* `"Abc" * 3` $ightarrow$ `"AbcAbcAbc"`
    * **Toán tử thành viên (`in` / `not in`):** Kiểm tra một chuỗi con (substring) có xuất hiện trong chuỗi mẹ hay không. Kết quả trả về kiểu Boolean (`True`/`False`).
        * *Ví dụ:* `"Py" in "Python"` $ightarrow$ `True`
* **Kỹ thuật Cắt chuỗi (Slicing)**
    * Cú pháp tổng quát: `string[start:stop:step]`
    * **`start`:** Vị trí chỉ mục bắt đầu lấy (bao gồm ký tự tại vị trí này). Nếu bỏ trống, mặc định là `0`.
    * **`stop`:** Vị trí chỉ mục kết thúc (không bao gồm ký tự tại vị trí này - lấy đến `stop - 1`). Nếu bỏ trống, mặc định là cuối chuỗi.
    * **`step`:** Bước nhảy giữa các ký tự khi cắt.
        * `step > 0`: Cắt từ trái sang phải.
        * `step < 0`: Cắt từ phải sang trái.
        * *Mẹo đảo ngược chuỗi:* `string[::-1]` (Lấy toàn bộ chuỗi với bước nhảy `-1`).

### 3. Lesson 03: Các phương thức của Chuỗi (String Methods)
* **Biến đổi chữ hoa / chữ thường**
    * `.upper()`: Chuyển đổi toàn bộ các ký tự trong chuỗi thành chữ IN HOA.
    * `.lower()`: Chuyển đổi toàn bộ các ký tự trong chuỗi thành chữ in thường.
    * `.capitalize()`: Chỉ viết hoa ký tự đầu tiên của chuỗi, các ký tự còn lại viết thường.
    * `.title()`: Viết hoa ký tự đầu tiên của **mỗi từ** trong chuỗi.
* **Tìm kiếm và Đếm**
    * `.find(sub)`: Tìm vị trí xuất hiện đầu tiên của chuỗi con `sub`. Trả về chỉ mục của phần tử đầu tiên nếu tìm thấy, trả về `-1` nếu không tìm thấy.
    * `.index(sub)`: Tương tự như `.find()`, nhưng sẽ ném ra lỗi `ValueError` nếu không tìm thấy chuỗi con.
    * `.count(sub)`: Đếm số lần xuất hiện không chồng lấn của chuỗi con `sub` trong chuỗi mẹ.
* **Tách và Nối chuỗi**
    * `.split(separator)`: Tách chuỗi thành một danh sách (List) các chuỗi con dựa trên ký tự phân tách `separator` (mặc định là khoảng trắng).
        * *Ví dụ:* `"A-B-C".split("-")` $ightarrow$ `['A', 'B', 'C']`
    * `.join(iterable)`: Ngược lại với `.split()`, dùng để nối các phần tử của một danh sách/tập hợp các chuỗi lại với nhau bằng chuỗi hiện tại làm ký tự nối.
        * *Ví dụ:* `"-".join(['A', 'B', 'C'])` $ightarrow$ `"A-B-C"`
* **Xử lý khoảng trắng thừa (Trimming)**
    * `.strip()`: Loại bỏ toàn bộ khoảng trắng thừa (hoặc ký tự chỉ định) ở cả hai đầu chuỗi (đầu và cuối).
    * `.lstrip()`: Chỉ loại bỏ khoảng trắng ở phía bên trái (đầu chuỗi).
    * `.rstrip()`: Chỉ loại bỏ khoảng trắng ở phía bên phải (cuối chuỗi).
* **Thay thế (Replacement)**
    * `.replace(old, new)`: Thay thế tất cả các chuỗi con `old` bằng chuỗi con `new` trong chuỗi hiện tại.

### 4. Lesson 04: Định dạng chuỗi (String Formatting)
* **Toán tử `%` (Old Style Formatting)**
    * Sử dụng các bộ định dạng kiểu ngôn ngữ C để giữ chỗ.
    * `%s`: Định dạng cho chuỗi (String).
    * `%d`: Định dạng cho số nguyên (Integer).
    * `%f`: Định dạng cho số thực (Float) – có thể giới hạn chữ số thập phân, ví dụ `%.2f`.
    * *Ví dụ:* `"Tên: %s, Tuổi: %d" % ("An", 20)`
* **Phương thức `.format()` (New Style)**
    * Sử dụng cặp dấu ngoặc nhọn `{}` làm vị trí giữ chỗ (placeholder).
    * Có thể truyền tham số theo thứ tự tự nhiên hoặc theo chỉ mục/tên biến.
    * *Ví dụ:* `"Chào {}, bạn {} tuổi.".format("Bình", 21)`
* **f-string (Formatted String Literals - Khuyên dùng)**
    * Xuất hiện từ bản Python 3.6, là cách định dạng chuỗi nhanh, trực quan và tối ưu nhất hiện nay.
    * Cú pháp: Đặt chữ `f` hoặc `F` ngay trước dấu nháy mở chuỗi. Truyền trực tiếp tên biến hoặc biểu thức tính toán vào trong dấu cặp ngoặc nhọn `{}`.
    * *Ví dụ:*
      ```python
      name = "Cường"
      age = 22
      print(f"Sinh viên {name} năm nay {age} tuổi.")
      ```

---
💡 **Hướng dẫn sử dụng file này để tạo nhanh sơ đồ tư duy trên Xmind / GitMind:**
1. Copy toàn bộ nội dung văn bản trong file `.md` này.
2. Mở phần mềm **Xmind**, chọn tạo mới một mindmap trống.
3. Nhấp chọn ô Trung tâm (Central Topic) rồi nhấn tổ hợp phím **Ctrl + V** (hoặc chọn *File* -> *Import* -> *Markdown*).
4. Xmind sẽ tự động phân tích các thẻ tiêu đề (`#`, `##`, `###`) và dấu gạch đầu dòng (`*`) để tự động tạo thành các nhánh con tương ứng vô cùng nhanh chóng!
