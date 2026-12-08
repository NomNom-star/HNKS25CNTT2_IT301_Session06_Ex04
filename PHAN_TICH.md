# PHAN TICH - AHAMOVE ROUTE CLI

## 1. Phân tích Input / Output

| Chức năng | Input | Output khi hợp lệ | Trường hợp lỗi / biên |
|---|---|---|---|
| `make_route()` | Không có | Trả về list gồm 5 điểm mẫu theo đúng thứ tự | Mỗi lần gọi trả về một list mới, sửa list không làm đổi `SAMPLE` |
| Xem lộ trình | List điểm dừng | In dạng `1. Kho Quận 1 -> 2. Chợ Bến Thành -> ...` | Nếu list rỗng, thông báo lộ trình trống |
| `insert_stop(route, pos, name)` | List, vị trí 1..n+1, tên điểm | Chèn tên đã bỏ khoảng trắng; trả số điểm dịch sang phải | Vị trí sai/không phải số nguyên: `Vị trí phải từ 1 đến n+1`; tên rỗng hoặc quá 40 ký tự: `Tên điểm dừng phải có từ 1 đến 40 ký tự`. Chèn đầu dịch n điểm; chèn cuối dịch 0 điểm |
| `remove_stop(route, pos)` | List, vị trí 1..n | Xóa điểm tại vị trí; trả `(tên điểm, số điểm dịch sang trái)` | List rỗng hoặc vị trí sai: `Vị trí phải từ 1 đến n`. Xóa cuối dịch 0 điểm |
| `reverse_range(route, i, j)` | List và hai chỉ số 0-based, tính cả hai đầu | Đảo đoạn tại chỗ; trả số lần đổi chỗ | Đoạn có 0 hoặc 1 phần tử thì không đổi chỗ |
| `reverse_route(route)` | List | Đảo toàn bộ tại chỗ; trả số lần đổi chỗ | List rỗng hoặc 1 phần tử trả 0 |
| `rotate_route(route, k)` | List, điểm bắt đầu k từ 1..n | Đưa điểm k lên đầu, giữ nguyên thứ tự vòng; trả số lần đổi chỗ | Vị trí sai: `Vị trí phải từ 1 đến n`; k=1 giữ nguyên; k=n đưa điểm cuối lên đầu |
| Menu chính | Lựa chọn 1..5 | Thực hiện chức năng tương ứng | Sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |
| Menu phụ | 1 hoặc 2 | 1 đảo ngược; 2 nhập k và xoay | Sai: `Lựa chọn không hợp lệ.` |

Tên điểm được kiểm tra bằng hàm có sẵn `check_name`; hàm nghiệp vụ không đọc bàn phím và không in màn hình. Chương trình menu bắt lỗi `ValueError` để tiếp tục nhận thao tác tiếp theo.

## 2. Luồng chương trình (mã giả)

```text
Tạo route bằng make_route
Lặp vô hạn:
    In menu chính, đọc lựa chọn
    Nếu 1: đánh số và hiển thị các điểm theo thứ tự
    Nếu 2:
        đọc vị trí, đọc tên
        gọi insert_stop, in số điểm dịch
        nếu lỗi thì in "Lỗi: ..." và quay lại menu
    Nếu 3:
        đọc vị trí
        gọi remove_stop, in tên điểm đã xóa và số điểm dịch
        nếu lỗi thì in "Lỗi: ..." và quay lại menu
    Nếu 4:
        in menu phụ
        nếu chọn 1: gọi reverse_route và in số lần đổi chỗ
        nếu chọn 2: đọc k, gọi rotate_route và in số lần đổi chỗ
        lựa chọn phụ sai thì thông báo lỗi
    Nếu 5: in lời chào và kết thúc
    Nếu lựa chọn chính sai: thông báo lỗi
```

## 3. Số điểm phải dịch khi chèn và xóa

Gọi n là số điểm trước thao tác, i là vị trí tính từ 1.

| Thao tác | Vị trí 1 | Vị trí giữa i | Vị trí cuối | Độ phức tạp |
|---|---:|---:|---:|---|
| Chèn | n điểm | n - i + 1 điểm | 0 điểm | O(n) thời gian, O(1) phụ trợ (không tính ô mới của list) |
| Xóa | n - 1 điểm | n - i điểm | 0 điểm | O(n) thời gian, O(1) phụ trợ |

- Chèn: mở rộng list thêm một ô ở cuối, sau đó duyệt từ cuối về vị trí chèn để không ghi đè dữ liệu chưa dịch.
- Xóa: lưu tên cần xóa, dịch các phần tử phía sau từ trái sang phải, cuối cùng bỏ ô thừa ở cuối list.
- Xem lộ trình và đếm/duyệt toàn bộ list đều O(n).

## 4. Xoay lộ trình bằng ba lần đảo đoạn

Với list mẫu ban đầu và k = 3:

| Bước | Thao tác | Lộ trình sau bước |
|---|---|---|
| Ban đầu | — | `[Kho Quận 1, Chợ Bến Thành, Nhà thờ Đức Bà, Landmark 81, Thảo Điền]` |
| Đảo đoạn đầu | Đảo chỉ số 0..1 | `[Chợ Bến Thành, Kho Quận 1, Nhà thờ Đức Bà, Landmark 81, Thảo Điền]` |
| Đảo đoạn sau | Đảo chỉ số 2..4 | `[Chợ Bến Thành, Kho Quận 1, Thảo Điền, Landmark 81, Nhà thờ Đức Bà]` |
| Đảo cả list | Đảo chỉ số 0..4 | `[Nhà thờ Đức Bà, Landmark 81, Thảo Điền, Kho Quận 1, Chợ Bến Thành]` |

Vì đảo đoạn đầu làm thứ tự nhóm đứng trước k bị đảo, đảo đoạn sau làm thứ tự nhóm từ k đến cuối bị đảo; đảo toàn bộ lần cuối vừa đổi vị trí hai nhóm, vừa đảo lại thứ tự bên trong từng nhóm. Kết quả là nhóm từ k đến cuối đứng trước, nhóm đầu chuyển xuống cuối, và thứ tự bên trong mỗi nhóm được khôi phục.

Số lần đổi chỗ chính xác:

`floor((k - 1) / 2) + floor((n - k + 1) / 2) + floor(n / 2)`.

Mỗi lần đảo đoạn dài m đổi chỗ `floor(m/2)` cặp. Tổng thời gian O(n), bộ nhớ phụ O(1), vì chỉ hoán đổi trực tiếp hai phần tử theo chỉ số. Cách cắt lát như `route[k-1:] + route[:k-1]` tạo list mới và cần O(n) bộ nhớ phụ.

Với n = 200.000 và k = 100.001: ba lần đảo lần lượt đổi 50.000, 50.000 và 100.000 cặp, tổng 200.000 lần đổi chỗ.
