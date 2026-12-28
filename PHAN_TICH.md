# Phân tích lỗi bộ đối chiếu ghép dịch vụ

## 1. Vét cạn ở bộ 2

Với [480] và ngân sách 960, vòng ngoài chạy i = 0 và vòng trong cũ chạy j = 0 vì bắt đầu ở range(i, len(prices)). Kết quả là (0, 0) do 480 + 480 = 960. Sửa thành range(i + 1, len(prices)) để luôn ghép hai vị trí khác nhau. Bản đối chiếu sai có thể chấp nhận hàm sai và loại nhầm cả hàm đúng, khiến kết quả kiểm thử của nhiều hàm thiếu tin cậy.

## 2. Hai cặp đúng ở bộ 5

Với [400, 100, 500, 200] và ngân sách 600, brute trả (0, 3) do 400 + 200 = 600. find_hash gặp (1, 2) sớm hơn khi duyệt đến giá 500, vì 100 + 500 = 600. Dòng return result == brute(prices, budget) loại nhầm find_hash vì hai tuple khác nhau.

## 3. Ba điều kiện của cặp hợp lệ

| Điều kiện | Ví dụ sai bị loại với bộ 5 |
|---|---|
| Hai chỉ số nguyên trong phạm vi từ 0 đến len(prices) − 1 | (1, 4) có chỉ số 4 ngoài phạm vi |
| i nhỏ hơn j | (3, 0) sai thứ tự, (0, 0) dùng lại một vị trí |
| Hai giá cộng lại bằng ngân sách | (0, 1) chỉ có tổng 500 |

## 4. Trường hợp không có cặp

Khi hàm trả None, cần brute để phân biệt không có cặp thật với bỏ sót. Kết quả (0, 1) trên list rỗng đi vào nhánh kiểm tra cặp và bị loại ở điều kiện phạm vi trước khi truy cập list.

## 5. Hàm chỉ xét cặp liền kề

Bộ 4 có cặp (2, 3) với 480 + 250 = 730. Bộ 5 có cặp (1, 2) với 100 + 500 = 600. Cả hai cặp đều liền kề nên hàm qua được. Bộ 6 có cặp (0, 3) với 100 + 400 = 500 và không có cặp liền kề đúng. Nếu bỏ bộ 6, hàm vượt qua bộ kiểm tra mẫu dù có thể bỏ sót cặp.

## 6. Hai bộ bổ sung

- [150, 250], ngân sách 400. Đáp án duy nhất là (0, 1). Nếu trả (1, 0) thì loại.
- [300], ngân sách 600. Đáp án phải là None. Nếu trả (0, 0) thì loại do ghép cùng vị trí.

## 7. Chi phí

Với m bộ, mỗi bộ n giá, xác thực một cặp tốn O(1). Xác thực None có thể cần vét cạn tới O(n²). Với các hàm mẫu, tổng chi phí xấu nhất là O(mn²), tính cả việc gọi hàm được kiểm tra. Dữ liệu nhỏ giữ thời gian chạy thấp và thuận tiện để kiểm chứng bằng tay.

## 8. Kết quả chạy đối chiếu

| Hàm | Danh sách bộ sai thực tế |
|---|---|
| find_hash | [] |
| adjacent_only | [6] |
| Hàm luôn trả None | [3, 4, 5, 6] |

Kịch bản mẫu in đúng hai dòng. pytest đạt 5/5.
