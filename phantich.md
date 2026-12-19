# Phân tích và thiết kế: thiết bị dùng chung

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `shared_devices` | `logins`: list/iterable các tuple `(str, str)`, `limit`: `int` | `dict[str, list[str]]` các thiết bị có `>= limit` tài khoản duy nhất (giữ thứ tự xuất hiện lần đầu) | **Bẫy 1 (đăng nhập lại):** chỉ tính 1 lần. **Bẫy 2 (chữ thường/khoảng trắng):** chuẩn hóa `.strip().upper()` trước khi gộp. **Bẫy 4 (`limit < 2`):** báo `ValueError("Ngưỡng phải từ 2 trở lên")`; **`logins` rỗng:** trả `{}`. **Bẫy 5 (400k log):** xong < 3s. |
| `suspicious_accounts` | `logins`: list/iterable `(str, str)`, `limit`: `int` | `list[str]` tài khoản trên thiết bị đáng ngờ, không trùng, theo thứ tự từ `shared_devices` | **Bẫy 3 (1 tài khoản ở nhiều thiết bị):** chỉ xuất hiện 1 lần. **Bẫy 4 (`limit < 2`):** báo `ValueError`; **`logins` rỗng:** trả `[]`. |
| `alert_lines` | `logins`: list/iterable `(str, str)`, `limit`: `int` | `list[str]` mỗi dòng dạng `Thiết bị DEV-A1: 3 tài khoản (KH001, KH003, KH004)` | **Bẫy 4 (`limit < 2`):** báo `ValueError`; **không có thiết bị đáng ngờ / `logins` rỗng:** `["Không có thiết bị đáng ngờ"]`. |

## 2. Chạy tay shared_devices(logins, 3)

| Lượt | Cặp đã gặp (`seen_pairs`) | Tài khoản theo thiết bị (`device_accounts`) |
|---|---|---|
| 1. `("KH001", "dev-a1")` | `{("KH001", "DEV-A1")}` | `DEV-A1: [KH001]` |
| 2. `("KH002", "DEV-B7")` | thêm `("KH002", "DEV-B7")` | `DEV-A1: [KH001]`, `DEV-B7: [KH002]` |
| 3. `("KH003", "DEV-A1")` | thêm `("KH003", "DEV-A1")` | `DEV-A1: [KH001, KH003]`, `DEV-B7: [KH002]` |
| 4. `("KH001", "DEV-A1")` | đã có `("KH001", "DEV-A1")` → bỏ qua | giữ nguyên |
| 5. `("KH004", "DEV-A1 ")` | thêm `("KH004", "DEV-A1")` | `DEV-A1: [KH001, KH003, KH004]`, `DEV-B7: [KH002]` |
| 6. `("KH005", "DEV-C3")` | thêm `("KH005", "DEV-C3")` | thêm `DEV-C3: [KH005]` |
| 7. `("KH002", "DEV-C3")` | thêm `("KH002", "DEV-C3")` | `DEV-C3: [KH005, KH002]` |
| 8. `("kh006", "DEV-B7")` | thêm `("KH006", "DEV-B7")` | `DEV-B7: [KH002, KH006]` |
| 9. `("KH005", "DEV-B7")` | thêm `("KH005", "DEV-B7")` | `DEV-B7: [KH002, KH006, KH005]` |

Lọc `limit = 3`: `DEV-C3` chỉ có 2 tài khoản nên bị loại. Kết quả: `{"DEV-A1": ["KH001", "KH003", "KH004"], "DEV-B7": ["KH002", "KH006", "KH005"]}`.

## 3. Khóa tuple và kiểm tra đăng nhập lại

- Dùng `set` lưu các cặp `(account, device)` để kiểm tra "đã tính tài khoản này trên thiết bị này chưa" với chi phí trung bình **$O(1)$**.
- Khóa phải là `tuple` vì `tuple` là bất biến (**hashable**), còn `list` là khả biến (không hashable) nên không thể đưa vào `set`.

## 4. So sánh list và set các cặp

- `account in accounts_of[device]` (`list`): quét tuần tự nên tốn **$O(m)$** cho mỗi lần kiểm tra trên thiết bị có `m` tài khoản.
- Tra `(account, device)` trên `set`: dùng bảng băm nên tốn trung bình **$O(1)$** không phụ thuộc vào `m`.

## 5. Vị trí kiểm tra limit

Kiểm tra `if limit < 2:` phải đặt ở **đầu hàm** để fail-fast (báo `ValueError` ngay mà không tốn thời gian duyệt toàn bộ 400.000 lượt đăng nhập hay xử lý dữ liệu không hợp lệ).

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `LOGINS`, `limit=3` (kịch bản) | `{"DEV-A1": ["KH001", "KH003", "KH004"], "DEV-B7": ["KH002", "KH006", "KH005"]}` | Khớp |
| `[("KH1","D"), ("KH1","D"), ("KH1","d "), ("KH2","D")]`, `limit=3` (Bẫy 1 & 2) | `{}` | Khớp |
| `suspicious_accounts(LOGINS, 2)` (Bẫy 3) | `["KH001", "KH003", "KH004", "KH002", "KH006", "KH005"]` | Khớp |
| `[]`, `limit=2` (Bẫy 4 - rỗng) | `shared_devices={}`, `suspicious_accounts=[]`, `alert_lines=["Không có thiết bị đáng ngờ"]` | Khớp |
| `LOGINS`, `limit=1 / 0 / -3` (Bẫy 4 - ngưỡng sai) | `ValueError: Ngưỡng phải từ 2 trở lên` | Khớp |
| 400.000 lượt / 50.000 thiết bị, `limit=4` (Bẫy 5) | Xong < 3 giây, `len(result) == 50000` | Khớp |

## 7. Độ phức tạp

Gọi $N$ là số lượt đăng nhập, $U$ là số cặp `(tài khoản, thiết bị)` duy nhất, $D$ là số thiết bị duy nhất, $K$ là tổng số tài khoản trên các thiết bị đáng ngờ, $M$ là số tài khoản duy nhất đáng ngờ, $S$ là số thiết bị đáng ngờ.

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `shared_devices` | $O(N + D)$ trung bình (duyệt $N$ lượt với tra `set` $O(1)$, lọc $D$ thiết bị) | $O(U)$ cho `seen_pairs` và `device_accounts` |
| `suspicious_accounts` | $O(N + D + K)$ | $O(U + M)$ |
| `alert_lines` | $O(N + D + K)$ | $O(U + S)$ | 