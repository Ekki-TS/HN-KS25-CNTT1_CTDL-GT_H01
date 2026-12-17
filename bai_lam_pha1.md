# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Lê Trung Sơn
- **Lớp:** HN_KS25_CNTT1
- **Link repository:**: https://github.com/Ekki-TS/HN-KS25-CNTT1_CTDL-GT_H01
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):** 3.14.5

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_khach_tiem | O(n) | Tìm tuyến tính; xấu nhất (mã ở cuối hoặc không có) phải duyệt cả n khách tiêm. |
| loc_trung | O(n2) | Vòng for chạy n lần, mỗi lần not in ket_qua lại duyệt list tối đa n phần tử. |
| goi_het | O(n2) | Vòng while chạy n lần, mỗi lần pop(0) phải dời các phần tử còn lại, tốn O(n). |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [ x ] enqueue
- [ x ] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [ x ] size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [ x ] huy_tiem
- [ x ] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [ x ] hoan_tac đẩy thao tác vào _lam_lai
- [ x ] lam_lai
- [ x ] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
la_doi_xung("VV")    

```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

len(ma) == 1 thiếu trg hợp chuỗi rỗng, ví dụ "VV" cắt hai đầu còn "" thì ma[0] ko tồn tại => báo lỗi 