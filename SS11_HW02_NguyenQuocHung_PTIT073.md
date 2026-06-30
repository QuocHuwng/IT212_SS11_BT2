# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

## 1. Phân tích lỗ hổng của prompt thô sơ hiện tại
Prompt thô sơ: *"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"*

**Các lỗ hổng cốt lõi:**
*   **Thiếu Ngữ cảnh (Context):** Không cung cấp thông tin về nghiệp vụ (tính chiết khấu) hay ý nghĩa của các biến (`a, b, c`). Do đó, AI chỉ có thể giải thích logic theo nghĩa đen dựa trên các phép toán (ví dụ: "nếu b bằng 1 thì nhân a với 0.95"), hoàn toàn không giúp đội ngũ hiểu được nghiệp vụ thực tế là gì (b=1 là Silver, b=2 là Gold).
*   **Thiếu Vai trò (Role) & Mục tiêu rõ ràng (Task):** Không định vị AI là một chuyên gia để tạo ra code chuẩn xác và an toàn để bảo trì. AI có thể trả về một lời giải thích dài dòng như văn xuôi thay vì tập trung vào việc tạo Javadoc chất lượng.
*   **Thiếu Ràng buộc (Constraint):** Không yêu cầu tuân thủ chuẩn Javadoc hay cách viết inline comment, dẫn đến việc comment được tạo ra có thể lộn xộn, không chuyên nghiệp và không tích hợp tốt với các công cụ tạo tài liệu.
*   **Thiếu Định dạng (Format):** Không chỉ định rõ cấu trúc đầu ra mong muốn (ví dụ: chỉ trả về mã nguồn đã comment), dẫn đến output có thể lẫn lộn giữa giải thích bằng chữ và code block, gây khó khăn cho việc copy/paste.

## 2. Prompt Tối Ưu (Áp dụng cấu trúc 5 thành phần)

```text
Đóng vai là một Senior Java Developer chuyên về Refactoring và Maintainability. 
Nhiệm vụ của bạn là dịch ngược (reverse engineer) logic, đổi tên biến và sinh chuẩn Javadoc/Inline comments cho đoạn mã nguồn tính toán chiết khấu (hàm cD) dưới đây để phục vụ cho việc bảo trì dự án.

Ngữ cảnh: 
- Đây là hàm tính toán tổng tiền thanh toán cuối cùng của đơn hàng sau khi áp dụng các chiết khấu. 
- Mapping nghiệp vụ của các biến như sau: biến `a` là tổng giá trị đơn hàng (orderTotal), biến `b` là hạng thành viên (với b=1 là Silver, b=2 là Gold), và biến `c` là cờ xác nhận có voucher miễn phí vận chuyển (freeship voucher) hay không.

Ràng buộc: 
- Giữ nguyên cấu trúc logic tính toán, tuyệt đối KHÔNG làm thay đổi luồng thực thi để tránh regression bug.
- Phải đổi tên các biến `a, b, c` và tên hàm `cD` thành các tên có ý nghĩa theo đúng ngữ cảnh nghiệp vụ đã cung cấp (ví dụ: calculateDiscount...).
- Thêm Javadoc chuẩn (mô tả, @param, @return) ở đầu hàm.
- Thêm inline comments ngắn gọn, dễ hiểu ở các dòng logic if/else phức tạp.

Định dạng: 
Chỉ trả về đoạn mã nguồn Java đã được tối ưu và thêm comments đầy đủ bên trong một khối code markdown duy nhất. Không thêm bất kỳ lời giải thích văn xuôi nào khác.

Đoạn code cần xử lý:
[Dán đoạn code cũ vào đây]
```

## 3. Kết quả đầu ra của AI (Đã chạy mô phỏng nghiệm thu)

*(Giả sử đoạn code cũ là một hàm nhận vào `a`, `b`, `c` và tính toán giảm giá 5% cho b=1, 10% cho b=2, sau đó trừ thêm phí ship nếu c=true)*

```java
/**
 * Calculates the final total amount for an order after applying membership discounts and free shipping vouchers.
 * 
 * @param orderTotal      The initial total amount of the order before any discount.
 * @param membershipType  The membership tier of the customer (1 for Silver, 2 for Gold).
 * @param hasFreeShipping A boolean flag indicating whether a free shipping voucher is applied.
 * @return The final total amount to be paid by the customer, ensuring it does not drop below 0.
 */
public double calculateFinalAmount(double orderTotal, int membershipType, boolean hasFreeShipping) {
    double finalAmount = orderTotal;
    
    // Apply discount based on customer's membership tier
    if (membershipType == 1) {
        // Silver members get a 5% discount
        finalAmount = orderTotal * 0.95;
    } else if (membershipType == 2) {
        // Gold members get a 10% discount
        finalAmount = orderTotal * 0.90;
    }
    
    // Deduct shipping fee if a free shipping voucher is used
    if (hasFreeShipping) {
        finalAmount = finalAmount - 15000; // Assuming 15,000 is the standard shipping fee
    }
    
    // Ensure the final payable amount is never negative
    return Math.max(finalAmount, 0);
}
```
