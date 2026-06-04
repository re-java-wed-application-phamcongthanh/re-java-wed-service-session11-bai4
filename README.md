# Phân tích tác động của các loại độ phủ mã nguồn (Code Coverage)

## Phần 1 - Phân tích logic

### 1. Tại sao một dự án đạt Line Coverage cao (ví dụ: 90%) nhưng vẫn tiềm ẩn nhiều bug logic?
Line Coverage (Độ phủ dòng) chỉ đo lường tỷ lệ các dòng code đã được thực thi (chạy qua) ít nhất một lần trong quá trình chạy test, so với tổng số dòng code của toàn bộ chương trình. 
Một dự án có thể đạt Line Coverage lên đến 90% hoặc thậm chí 100% nhưng vẫn tiềm ẩn lỗi logic vì:
- **Chỉ đi qua dòng code không có nghĩa là kiểm tra đúng tính đúng đắn của logic:** Bộ test có thể chỉ gọi hàm để các dòng code chạy qua mà không có câu lệnh `assert` chặt chẽ nào để kiểm chứng kết quả trả về hay trạng thái của hệ thống.
- **Bỏ sót các đường dẫn (paths) và các trường hợp biên:** Có những đoạn code có nhiều điều kiện logic phức tạp. Việc chạy qua dòng code đó một lần (thường là kịch bản Happy Path) đã đủ để được tính Line Coverage, nhưng chưa chắc đã kiểm thử hết các giá trị biên (edge cases) hoặc các kịch bản ngoại lệ (Unhappy Paths) trên cùng dòng code đó.
- **Bỏ qua điều kiện ẩn:** Các lỗi do giá trị `null`, chia cho `0`, lỗi do trạng thái đồng thời (concurrency) không phụ thuộc vào việc dòng code có được phủ hay không mà phụ thuộc vào dữ liệu đầu vào.

### 2. Sự khác biệt giữa Line Coverage và Branch Coverage
- **Line Coverage (Độ phủ dòng):** Tập trung vào việc **từng dòng mã** có được thực thi ít nhất một lần hay không. Nó giống như việc bạn bước qua tất cả các bậc thang, nhưng không kiểm tra xem bậc thang đó có chịu được trọng lượng tối đa hay không.
- **Branch Coverage (Độ phủ nhánh):** Tập trung vào việc **tất cả các nhánh phân nhánh** (của câu lệnh điều kiện như `if/else`, `switch/case`, `while`, `for`) có được thực thi cả trường hợp đúng (true) và sai (false) hay không. Nó buộc tester phải đi qua tất cả các ngã rẽ có thể xảy ra của luồng chương trình.

### 3. Tại sao Branch Coverage lại quan trọng hơn để tìm ra lỗi logic tiềm ẩn?
- Branch Coverage yêu cầu bộ test phải đánh giá tất cả các ngã rẽ logic có thể có của ứng dụng. Ngay cả khi một hàm chỉ có 5 dòng (Line Coverage dễ dàng đạt 100%), nếu nó chứa 1 câu lệnh `if` thì hệ thống có thể hoạt động theo 2 luồng khác nhau.
- Các lỗi logic thường nằm ở việc xử lý sai nhánh `false` của một điều kiện (ví dụ: quên xử lý khi dữ liệu không hợp lệ, không ném ngoại lệ khi `null`). Branch Coverage phát hiện ra các nhánh chưa được bao phủ này, buộc developer phải viết thêm test case cho các điều kiện biên và Unhappy Paths, từ đó giảm đáng kể lỗi trên Staging.

### 4. Ví dụ minh họa

#### Ví dụ 1: `if` không có `else` (Java)
```java
public void processOrder(Order order) {
    // Dòng 1
    double discount = 0;
    // Dòng 2
    if (order.isVipCustomer()) {
        // Dòng 3
        discount = 0.2; 
    }
    // Dòng 4
    order.applyDiscount(discount);
}
```
- **Kịch bản test:** Viết 1 test case với `order.isVipCustomer() = true`.
- **Line Coverage:** 100% (tất cả 4 dòng đều được chạy qua).
- **Điểm thiếu sót:** Nếu truyền một khách hàng không phải VIP (`isVipCustomer() = false`), liệu logic `discount = 0` có hoạt động đúng ở các nghiệp vụ tính toán sâu hơn không? Bộ test không hề kiểm tra trường hợp khách hàng thường. Branch Coverage ở đây chỉ đạt 50% (mới test nhánh True của IF, bỏ qua nhánh False (ẩn) của IF).
- **Cách Branch Coverage phát hiện:** Công cụ tính Branch Coverage sẽ báo rằng lệnh `if` chưa được bao phủ luồng rẽ `false`. Điều này buộc QA/Dev phải viết thêm test case cho khách hàng thường.

#### Ví dụ 2: Điều kiện logic gộp (Short-circuit evaluation) (JavaScript)
```javascript
function login(username, password) {
    // Dòng 1
    if (username === "admin" || password === "123456") {
        // Dòng 2
        grantAccess();
    } else {
        // Dòng 3
        denyAccess();
    }
}
```
- **Kịch bản test:** 
  1. `login("admin", "wrong_pass")` -> Cấp quyền (Truy cập nhánh IF)
  2. `login("user", "wrong_pass")` -> Từ chối (Truy cập nhánh ELSE)
- **Line Coverage:** 100% (Dòng 1, 2, 3 đều được thực thi).
- **Điểm thiếu sót:** Logic ở trên là lỗ hổng bảo mật nghiêm trọng (chỉ cần password là 123456 thì user nào cũng vào được admin). Bằng việc chỉ quan tâm Line Coverage, ta không phát hiện ra việc password chưa được đánh giá đúng. 
- **Cách Branch Coverage / Condition Coverage phát hiện:** Độ phủ nhánh và độ phủ điều kiện (Condition Coverage) sẽ yêu cầu ta kiểm thử tất cả tổ hợp đúng/sai của `username === "admin"` và `password === "123456"`. Qua đó, khi test case `login("hacker", "123456")` được viết ra, người phát triển sẽ nhanh chóng nhận thấy bug logic nguy hiểm này.

---

## Phần 2 - Thực thi
*(Để trống theo yêu cầu)*
