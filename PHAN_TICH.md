# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | str | Từng đầu sách kèm số thứ tự, sau đó in `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>` | Không có |
| 2 | str |mã sách (`str`); nếu mã đã có: số lượng nhập thêm (`str` -> `int` dương); nếu mã mới: tên sách (`str`), giá bán (`str` -> `int` dương), số lượng nhập (`str` -> `int` dương) | Mã đã có: in tên và số tồn, sau đó `Đã cộng thêm sách. Tồn mới: <tồn mới>.`; mã mới: `Đã thêm sách mới <mã>. Kho có <n> đầu sách.` | Bẫy 1 (số lượng/giá bán `0`, âm, số thực, chữ, bỏ trống): `Lỗi: Số lượng phải là số nguyên dương` (hoặc `Giá bán phải là số nguyên dương`), kho giữ nguyên; Bẫy 3 (mã trống, mã đã có khi thêm mới, tên trống): đúng thông báo trong docstring của `add_book`, kho giữ nguyên |
| 3 | Lựa chọn menu `3` (`str`), mã sách (`str`), số lượng bán (`str` -> `int` dương) | Trừ tồn và in số cuốn còn lại (bán đúng bằng số tồn thì còn `0` cuốn) | Bẫy 1 (số lượng bán không phải số nguyên dương): `Lỗi: Số lượng phải là số nguyên dương`, tồn giữ nguyên; Bẫy 2 (mã không có): `Lỗi: Mã sách <MÃ> không có trong kho`; Bẫy 2 (bán quá tồn): `Lỗi: Không đủ sách: còn <n> cuốn`, tồn giữ nguyên |
| 4 | str| In danh sách top 3 đầu sách tồn nhiều nhất (tồn nhiều trước, tồn bằng nhau giữ thứ tự trong kho; thứ tự kho không đổi) | Không có |
| 5 | str| `Đã đóng sổ kho. Hẹn gặp lại!` và thoát vòng lặp | Không có |
| Menu | Lựa chọn menu (`str` từ `input()`) | In menu `1-5` và gọi chức năng tương ứng | Bẫy 4: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại menu, chương trình không dừng |

## 2. Luồng chương trình

 Vòng lặp `while True`:
    In menu `1-5` và nhận lựa chọn từ bàn phím.
    Nếu lựa chọn không phải số nguyên từ `1` đến `5`: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại đầu vòng lặp.
   -Nếu chọn `1`: duyệt từng đầu sách kèm số thứ tự để in và tính tổng đầu sách, tổng số cuốn, tổng trị giá tồn kho; in `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>`.
    Nếu chọn `2`: nhập mã sách (chuẩn hóa không phân biệt hoa/thường và bỏ khoảng trắng hai đầu). Nếu mã đã có: in tên và số tồn hiện tại, nhập số lượng nhập thêm, kiểm tra hợp lệ và cộng dồn tồn, in thông báo tồn mới. Nếu mã mới: nhập tên sách, giá bán, số lượng nhập, kiểm tra hợp lệ và thêm vào cuối kho, in thông báo kho có bao nhiêu đầu sách. Nếu dữ liệu sai: báo lỗi và giữ nguyên kho.
    Nếu chọn `3`: nhập mã sách và số lượng bán. Kiểm tra số lượng hợp lệ, mã tồn tại và đủ tồn kho; nếu hợp lệ thì trừ tồn và in số cuốn còn lại; nếu sai thì in thông báo lỗi tương ứng và giữ nguyên tồn.
    Nếu chọn `4`: lấy top 3 đầu sách có số tồn cao nhất (giữ nguyên thứ tự khi bằng tồn) mà không làm đổi thứ tự của danh sách kho gốc, rồi in kết quả.
    Nếu chọn `5`: in `Đã đóng sổ kho. Hẹn gặp lại!` và thoát chương trình.
## 3. Top 3 và thứ tự của kho; bộ nhớ phụ
1.Vì sắp xếp trực tiếp in-place trên danh sách kho gốc sẽ làm xáo trộn thứ tự các đầu sách trong kho (ảnh hưởng đến thứ tự hiển thị ở Chức năng 1 cũng như thứ tự ổn định khi hòa số tồn ở các lần xem sau).
2.Nếu tạo một danh sách phụ/bản sao tham chiếu (hoặc danh sách khóa/chỉ số) gồm tối đa n phần tử để sắp xếp rồi cắt lấy 3 phần tử đầu, bộ nhớ phụ thêm là O(n) (hoặc O(1) nếu chỉ quét duy trì danh sách tối đa 3 phần tử tốt nhất).
## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho sách | O(n) | Duyệt qua toàn bộ n đầu sách để in và cộng dồn số đầu sách, tổng số cuốn, tổng trị giá tồn kho |
| 2. Nhập sách | O(n) | Tìm mã sách trong kho tốn tối đa $O(n)$ phép so sánh; nếu mã mới thì thêm vào cuối danh sách tốn thêm O(1) |
| 3. Bán sách | O(n) | Tìm kiếm đầu sách theo mã trong danh sách n phần tử tốn tối đa O(n) bước, cập nhật tồn kho tốn O(1) |
| 4. Top 3 sách tồn nhiều nhất | O(n log n) | Sắp xếp danh sách n phần tử theo tồn giảm dần |