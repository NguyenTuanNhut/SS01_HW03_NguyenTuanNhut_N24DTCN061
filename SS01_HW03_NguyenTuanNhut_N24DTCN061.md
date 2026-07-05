**Câu hỏi của học viên (Prompt):**

Tôi đang kiểm tra logic nghiệp vụ của hàm Java dưới đây dùng để tính thuế VAT 10% cho hóa đơn. Hãy xem xét các trường hợp biên, đặc biệt khi `amount <= 0` (giá trị bằng 0 hoặc số âm), xác định xem có lỗi logic nghiệp vụ hay không và giải thích ngắn gọn. Sau đó, hãy sửa lại đoạn code Java để chỉ tính VAT khi `amount > 0`; nếu `amount <= 0` thì ném ra `IllegalArgumentException` với thông báo phù hợp.

```java
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be greater than 0.");
        }
        return amount * 0.1;
    }
}
```

---

**Phản hồi của AI (Response):**

**1. Đánh giá logic nghiệp vụ và trường hợp biên:**
*   **Trường hợp biên (`amount <= 0`):** Trong thực tế nghiệp vụ, một hóa đơn không thể có tổng giá trị là số âm hoặc bằng 0. Nếu tính thuế VAT 10% trên số âm, kết quả sẽ là một khoản thuế âm (vô lý). Nếu tính trên số 0, thuế sẽ bằng 0 nhưng về bản chất hóa đơn 0 đồng không hợp lệ để xuất.
*   **Có lỗi logic hay không?** Đoạn mã bạn cung cấp ở trên **không có lỗi logic nghiệp vụ**. Nó đã bắt đúng trường hợp biên (`amount <= 0`) và ném ra ngoại lệ ngay từ đầu để chặn việc tính toán sai lệch. 

**2. Đoạn mã Java đã chuẩn xác (đúng như yêu cầu của bạn):**
Đoạn code bạn gửi vốn dĩ đã thực hiện chính xác những gì bạn yêu cầu (chỉ tính VAT khi `amount > 0` và ném `IllegalArgumentException` nếu `amount <= 0`). Tôi xin trình bày lại đoạn code chuẩn xác đó:

```java
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        
        // Kiểm tra trường hợp biên: ném ngoại lệ nếu giá trị hóa đơn <= 0
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be greater than 0.");
        }

        // Chỉ tính VAT 10% khi giá trị hóa đơn hợp lệ (amount > 0)
        return amount * 0.1;
    }
}
```
