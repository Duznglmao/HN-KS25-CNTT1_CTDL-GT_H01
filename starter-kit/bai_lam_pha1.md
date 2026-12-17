# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Đặng Việt Dũng
- **Lớp:** CNTT1
- **Link repository:** [github.com/Duznglmao/HN-KS25-CNTT1_CTDL-GT_H01](https://github.com/Duznglmao/HN-KS25-CNTT1_CTDL-GT_H01)
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):** Python 3.15.2

## 4.1. Phân tích độ phức tạp

| Hàm           | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                                                                                  |
| -------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| tim_khach_tiem | O(n)                                    | Duyệt qua list, đen nhất là khách cần tìm ở cuối hoặc không có trog list nên phải duyệt hết list. |
| loc_trung      | O(n²)                                  | Lặp n lần và do mỗi lần lại phải quét list để xem mã đã có chưa nên thành n²                     |
| goi_het        | O(n²)                                  | pop(0) trên list phải dồn các phần tử và vòng while lặp lại việc đó n lần nên thành n²          |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X] enqueue
- [X] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X] size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [X] huy_tiem
- [X] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [X] hoan_tac đẩy thao tác vào _lam_lai
- [X] lam_lai
- [X] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
la_doi_xung("ABBA")
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

Bài cho hàm dừng khi chuỗi còn đúng 1 ký tự nhưng mỗi lần gọi lại mất đi 2 ký tự nên mã đối xứng độ dài chẵn biến về chuỗi rỗng mà không kịp dừng. Kết quả là hàm vẫn lấy ký tự đầu của một chuỗi trống và báo IndexError.

Ta đổi điều kiện dừng thành len(ma) <= 1
