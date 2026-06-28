## Prompt sau khi tối ưu

**Vai trò (Role):**

Bạn là một **Java Tech Lead và Java Debugger** có nhiều năm kinh nghiệm với Java 17, Spring Boot và lập trình hướng đối tượng (OOP).

---

**Bối cảnh (Context):**

Tôi đang chạy thử lớp `PaymentProcessor` và chương trình bị sập với lỗi `NullPointerException`.

### Mã nguồn

```java
import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {

        double rate = exchangeRates.get(currency);

        return amount * rate;

    }

}
```

### Stack Trace

```text
Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null

at PaymentProcessor.processPayment(PaymentProcessor.java:7)
at Main.main(Main.java:8)
```

---

**Yêu cầu (Task):**

1. Phân tích Stack Trace.
2. Xác định chính xác Root Cause của lỗi.
3. Giải thích vì sao lỗi xảy ra.
4. Đề xuất cách sửa an toàn nhất.
5. Không làm phá vỡ tính đóng gói (Encapsulation) của OOP.
6. Khởi tạo `exchangeRates` bằng `ConcurrentHashMap`.
7. Nếu cần, bổ sung constructor để khởi tạo dữ liệu ban đầu.
8. Không sử dụng setter public chỉ để sửa lỗi.

---

**Ràng buộc (Constraints):**

* Java 17.
* Giữ nguyên thiết kế OOP.
* Không đổi tên class và phương thức.
* Không sử dụng biến static.
* Mã nguồn phải biên dịch được.

---

**Đầu ra mong muốn (Output):**

1. Giải thích Root Cause.
2. Phân tích từng dòng của Stack Trace.
3. Mã nguồn Java đã sửa hoàn chỉnh.
4. Giải thích vì sao cách sửa này an toàn và đúng theo OOP.


Mã nguồn AI:
/*
========================
Giải thích lỗi
========================

Root Cause:
- exchangeRates chỉ được khai báo nhưng chưa được khởi tạo.
- Giá trị mặc định của biến tham chiếu là null.
- Khi gọi:
      exchangeRates.get(currency)
  chương trình thực chất gọi:
      null.get(currency)
  nên phát sinh NullPointerException.

Stack Trace:
Exception in thread "main"
=> Lỗi xảy ra trên luồng main.

Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null
=> Đối tượng Map chưa được khởi tạo.

at PaymentProcessor.processPayment(PaymentProcessor.java:7)
=> Lỗi phát sinh tại dòng gọi exchangeRates.get().

at Main.main(Main.java:8)
=> Hàm main là nơi gọi processPayment().

========================
Code đã sửa
========================
*/

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    // Được khởi tạo ngay khi tạo object
    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();

        // Dữ liệu mẫu
        exchangeRates.put("USD", 1.0);
        exchangeRates.put("EUR", 0.92);
        exchangeRates.put("JPY", 145.3);
    }

    public double processPayment(String currency, double amount) {

        Double rate = exchangeRates.get(currency);

        if (rate == null) {
            throw new IllegalArgumentException(
                    "Unsupported currency: " + currency);
        }

        return amount * rate;
    }
}

/*
========================
Vì sao cách sửa này an toàn?
========================

1. Khởi tạo ConcurrentHashMap trong constructor nên exchangeRates
   không bao giờ còn là null.

2. Giữ exchangeRates là private và final,
   không cần tạo setter public nên không phá vỡ Encapsulation.

3. ConcurrentHashMap an toàn khi nhiều luồng cùng truy cập.

4. Kiểm tra trường hợp currency không tồn tại,
   tránh NullPointerException khi unboxing Double sang double.

5. Thiết kế phù hợp với OOP và dễ mở rộng trong ứng dụng Spring Boot.
*/
