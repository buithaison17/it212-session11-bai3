# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Giải thích lý do Prompt cũ thất bại

**Prompt cũ:**

> "Tìm lỗi và sửa code giúp tôi."

### Lý do thất bại

Prompt trên không cung cấp **ngữ cảnh nghiệp vụ (Business Context)** nên AI chỉ có thể phân tích dựa trên cú pháp và cấu trúc mã nguồn. AI không biết điều kiện đúng của chương trình là:

> **Đơn hàng từ 500.000 VNĐ trở lên (>= 500000) sẽ được miễn phí vận chuyển.**

Do không có luật nghiệp vụ để đối chiếu, AI thường:

- Không phát hiện lỗi logic của toán tử `>` thay vì `>=`.
- Chỉ tập trung tối ưu cú pháp hoặc refactor theo Clean Code.
- Có xu hướng thay khối `if-else` bằng toán tử ba ngôi (`?:`) mà vẫn giữ nguyên điều kiện sai.
- Không nhận biết đây là lỗi nghiệp vụ (Business Logic Bug) mà chỉ coi là đoạn mã hợp lệ về mặt cú pháp.

Điều này cho thấy AI không thể tự suy luận chính xác các quy tắc kinh doanh nếu người dùng không cung cấp đầy đủ ngữ cảnh.

---

# 2. Prompt nâng cao

```text
Đóng vai Senior Java Developer có kinh nghiệm review code và phân tích Business Rule.

Nhiệm vụ:
Đọc đoạn mã Java dưới đây, đối chiếu với luật nghiệp vụ để tìm lỗi logic và thực hiện Refactor theo nguyên tắc Clean Code.

Ngữ cảnh:
Đây là tính năng kiểm tra điều kiện miễn phí vận chuyển (Freeship) của hệ thống TechShop.

Business Rule:
- Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên (>= 500000) sẽ được miễn phí vận chuyển.
- Đơn hàng dưới 500.000 VNĐ sẽ phải trả phí vận chuyển.

Ràng buộc:
- Kiểm tra xem mã nguồn có vi phạm Business Rule hay không.
- Chỉ rõ nguyên nhân gây lỗi.
- Sửa lỗi đúng theo Business Rule.
- Refactor toàn bộ hàm theo Clean Code.
- Loại bỏ các khối if-else dư thừa nếu có.
- Không thay đổi nghiệp vụ ngoài yêu cầu.

Định dạng đầu ra:
1. Giải thích lỗi.
2. Chỉ ra dòng sai.
3. Mã nguồn Java sau khi Refactor.

Đoạn code:

public boolean isFreeShip(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
```

---

# 3. Kết quả AI Refactor

## Giải thích

AI xác định đoạn mã hiện tại có lỗi nghiệp vụ.

Business Rule quy định:

- Tổng tiền **từ 500.000 VNĐ trở lên (>= 500000)** sẽ được miễn phí vận chuyển.

Trong khi đó mã nguồn lại sử dụng:

```java
order.getTotalAmount() > 500000
```

Điều này khiến những đơn hàng đúng **500.000 VNĐ** không được miễn phí vận chuyển, gây sai lệch so với yêu cầu nghiệp vụ.

Ngoài ra, hàm sử dụng `if-else` để trả về `true` hoặc `false` là không cần thiết và có thể rút gọn.

---

## Mã nguồn Java sau khi Refactor

```java
/**
 * Kiểm tra đơn hàng có đủ điều kiện miễn phí vận chuyển hay không.
 *
 * Business Rule:
 * - Đơn hàng từ 500.000 VNĐ trở lên sẽ được miễn phí vận chuyển.
 *
 * @param order Đơn hàng cần kiểm tra.
 * @return true nếu đủ điều kiện freeship, ngược lại trả về false.
 */
public boolean isFreeShip(Order order) {

    // Freeship khi tổng tiền lớn hơn hoặc bằng 500.000 VNĐ
    return order.getTotalAmount() >= 500000;
}
```

---

# 4. Kết luận

Prompt mới đã áp dụng đầy đủ **5 thành phần của Prompt hiệu quả**, bao gồm:

- **Role (Vai trò):** Senior Java Developer.
- **Task (Mục tiêu):** Phân tích lỗi logic và Refactor mã nguồn.
- **Context (Ngữ cảnh):** Tính năng kiểm tra Freeship của hệ thống TechShop.
- **Constraint (Ràng buộc):** Đối chiếu Business Rule, chỉ ra lỗi toán tử, giữ nguyên nghiệp vụ và refactor theo Clean Code.
- **Output Format (Định dạng đầu ra):** Giải thích lỗi, chỉ ra dòng sai và cung cấp mã nguồn Java sau khi Refactor.

Nhờ bổ sung đầy đủ ngữ cảnh và luật nghiệp vụ, AI có thể phát hiện đúng lỗi logic (`>` thay vì `>=`) và tạo ra mã nguồn ngắn gọn, chính xác, tuân thủ nguyên tắc Clean Code.