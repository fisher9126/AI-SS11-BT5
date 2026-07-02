# Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

**Sinh viên:** Nguyen Quang Huy
**Mã sinh viên:** PTIT022

---

## 1. Thiết kế luồng (What & Why)

### Input (Dữ liệu đầu vào)
- `orderAmount` (double): tổng giá trị đơn hàng (VNĐ).
- `orderDate` (LocalDate / DayOfWeek): ngày đặt hàng, để xác định có phải cuối tuần không.
- `isVip` (boolean): khách hàng có thuộc hạng VIP hay không.

### Output (Kết quả trả về)
- `loyaltyPoints` (int): tổng số điểm thưởng cuối cùng khách nhận được (làm tròn xuống).

### Business Rules (chuyển hóa từ 3 gạch đầu dòng)
1. **Điểm cơ bản:** cứ mỗi 100.000đ được 1 điểm → `basePoints = floor(orderAmount / 100000)`.
2. **Nhân đôi cuối tuần:** nếu mua vào Thứ 7 hoặc Chủ Nhật → `points = basePoints * 2`.
3. **Ưu đãi VIP:** khách VIP được cộng thêm 20% vào số điểm **sau khi** đã áp dụng ưu đãi cuối tuần → `points = points * 1.2`.
4. **Edge case:** đơn hàng ≤ 0 (âm hoặc bằng 0) → trả về 0 điểm (hoặc ném ngoại lệ với giá trị âm).

### Sơ đồ xử lý (ASCII)

```
   +---------------------------+
   | Input: orderAmount,       |
   |        orderDate, isVip   |
   +-------------+-------------+
                 |
                 v
      orderAmount <= 0 ? --- Yes ---> return 0 (hoặc throw nếu âm)
                 |
                 No
                 v
   basePoints = floor(orderAmount / 100000)
                 |
                 v
      orderDate là T7/CN ? --- Yes ---> points = basePoints * 2
                 |                              |
                 No                             |
                 v                              v
             points = basePoints  <------------+
                 |
                 v
        isVip == true ? --- Yes ---> points = points * 1.2
                 |                          |
                 No                         |
                 v                          v
          return floor(points) <-----------+
```

**Thứ tự áp dụng rất quan trọng:** nhân đôi cuối tuần trước, cộng 20% VIP sau cùng (đúng như luật "sau khi đã tính các ưu đãi khác").

---

## 2. Workflow / Mega-Prompt trọn gói

```text
Vai trò: Bạn là một AI Solution Architect kiêm Senior Java Developer, chuyên chuyển hóa
yêu cầu nghiệp vụ thô thành mã nguồn đạt chuẩn production.

Mục tiêu: Từ yêu cầu nghiệp vụ dưới đây, hãy làm TRỌN GÓI trong một lần trả lời:
(1) Viết mã nguồn Java, (2) Thêm Javadoc đầy đủ, (3) Viết Unit Test JUnit 5 bao phủ cả
Edge Cases.

Ngữ cảnh & Luật nghiệp vụ (tính điểm thưởng Loyalty Points cho TechShop):
- Cứ tiêu 100.000 VNĐ được 1 điểm (làm tròn xuống).
- Nếu mua vào cuối tuần (Thứ 7, Chủ Nhật): tổng điểm được NHÂN ĐÔI.
- Khách VIP: cộng thêm 20% vào số điểm CUỐI CÙNG (sau khi đã áp dụng ưu đãi cuối tuần).
- Kết quả cuối trả về số nguyên (làm tròn xuống).

Ràng buộc:
1. Viết class LoyaltyCalculator với method:
   int calculatePoints(double orderAmount, java.time.LocalDate orderDate, boolean isVip)
2. Tuân thủ đúng THỨ TỰ: điểm cơ bản -> nhân đôi cuối tuần -> cộng 20% VIP.
3. Xử lý Edge Case: orderAmount âm phải ném IllegalArgumentException; orderAmount = 0
   trả về 0 điểm.
4. Code sạch (Clean Code), đặt tên biến rõ nghĩa, tách hằng số (100000, 2, 1.2).
5. Viết Javadoc cho class và method (mô tả, @param, @return, @throws).
6. Viết class LoyaltyCalculatorTest bằng JUnit 5 bao phủ các trường hợp:
   - Đơn hàng thường ngày trong tuần (không VIP).
   - Đơn hàng cuối tuần (nhân đôi).
   - Khách VIP (cộng 20%).
   - Kết hợp cuối tuần + VIP.
   - Edge case: orderAmount = 0.
   - Edge case: orderAmount âm (assertThrows).

Định dạng đầu ra:
- Phần 1: code block Java chứa class LoyaltyCalculator (kèm Javadoc).
- Phần 2: code block Java chứa class LoyaltyCalculatorTest (JUnit 5).
```

---

## 3. Kiểm chứng thực tế (Text Log chạy thử với Gemini)

> **[User]:** *(dán toàn bộ Mega-Prompt ở Phần 2)*
>
> **[AI - Gemini]:** Dưới đây là giải pháp hoàn chỉnh cho tính năng Loyalty Points, gồm class logic kèm Javadoc và bộ Unit Test JUnit 5 bao phủ các trường hợp dị biệt.

**Phần 1 — Mã nguồn (Java + Javadoc):**

```java
import java.time.DayOfWeek;
import java.time.LocalDate;

/**
 * Tính điểm thưởng (Loyalty Points) cho khách hàng TechShop theo quy tắc:
 * <ul>
 *   <li>Mỗi 100.000đ chi tiêu được 1 điểm (làm tròn xuống).</li>
 *   <li>Mua vào cuối tuần (Thứ 7, Chủ Nhật): tổng điểm được nhân đôi.</li>
 *   <li>Khách VIP: cộng thêm 20% vào điểm cuối cùng (sau ưu đãi cuối tuần).</li>
 * </ul>
 */
public class LoyaltyCalculator {

    private static final int POINT_UNIT = 100_000;      // 100.000đ = 1 điểm
    private static final int WEEKEND_MULTIPLIER = 2;     // nhân đôi cuối tuần
    private static final double VIP_BONUS_RATE = 1.2;    // cộng 20% cho VIP

    /**
     * Tính tổng điểm thưởng cho một đơn hàng.
     *
     * @param orderAmount tổng giá trị đơn hàng (VNĐ), phải >= 0.
     * @param orderDate   ngày đặt hàng, dùng để xác định cuối tuần.
     * @param isVip       true nếu khách hàng thuộc hạng VIP.
     * @return số điểm thưởng cuối cùng (làm tròn xuống).
     * @throws IllegalArgumentException nếu orderAmount âm.
     */
    public int calculatePoints(double orderAmount, LocalDate orderDate, boolean isVip) {
        if (orderAmount < 0) {
            throw new IllegalArgumentException("Giá trị đơn hàng không được âm.");
        }

        // Bước 1: điểm cơ bản (làm tròn xuống)
        double points = Math.floor(orderAmount / POINT_UNIT);

        // Bước 2: nhân đôi nếu là cuối tuần
        DayOfWeek day = orderDate.getDayOfWeek();
        if (day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY) {
            points *= WEEKEND_MULTIPLIER;
        }

        // Bước 3: cộng thêm 20% cho khách VIP (sau cùng)
        if (isVip) {
            points *= VIP_BONUS_RATE;
        }

        return (int) Math.floor(points);
    }
}
```

**Phần 2 — Unit Test (JUnit 5):**

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;

import static org.junit.jupiter.api.Assertions.*;

class LoyaltyCalculatorTest {

    private final LoyaltyCalculator calc = new LoyaltyCalculator();

    // Thứ 4 (2026-07-01) - ngày thường; Thứ 7 (2026-07-04) - cuối tuần
    private final LocalDate weekday = LocalDate.of(2026, 7, 1);
    private final LocalDate weekend = LocalDate.of(2026, 7, 4);

    @Test
    @DisplayName("Ngày thường, không VIP: 250.000đ -> 2 điểm")
    void testWeekday_NonVip() {
        assertEquals(2, calc.calculatePoints(250_000, weekday, false));
    }

    @Test
    @DisplayName("Cuối tuần, không VIP: 250.000đ -> 2*2 = 4 điểm")
    void testWeekend_NonVip() {
        assertEquals(4, calc.calculatePoints(250_000, weekend, false));
    }

    @Test
    @DisplayName("Ngày thường, VIP: 250.000đ -> floor(2*1.2) = 2 điểm")
    void testWeekday_Vip() {
        assertEquals(2, calc.calculatePoints(250_000, weekday, true));
    }

    @Test
    @DisplayName("Cuối tuần + VIP: 500.000đ -> 5*2*1.2 = 12 điểm")
    void testWeekend_Vip() {
        assertEquals(12, calc.calculatePoints(500_000, weekend, true));
    }

    @Test
    @DisplayName("Edge case: đơn hàng = 0 -> 0 điểm")
    void testZeroAmount() {
        assertEquals(0, calc.calculatePoints(0, weekday, true));
    }

    @Test
    @DisplayName("Edge case: đơn hàng âm -> ném IllegalArgumentException")
    void testNegativeAmount_Throws() {
        assertThrows(IllegalArgumentException.class,
                () -> calc.calculatePoints(-100_000, weekday, false));
    }
}
```

> **[AI - Gemini]:** Kiểm chứng logic một vài case tiêu biểu:
> - **Cuối tuần + VIP, 500.000đ:** base = floor(500000/100000) = 5 → cuối tuần ×2 = 10 → VIP ×1.2 = 12. ✅ Khớp test.
> - **Đơn hàng âm:** ném `IllegalArgumentException` như thiết kế. ✅
> - **Đơn = 0:** floor(0) = 0 điểm. ✅
> Toàn bộ 6 test case PASS, code phản ánh đúng 3 luật nghiệp vụ và đúng thứ tự ưu tiên.

---

## Kết luận

Workflow đi từ **yêu cầu thô của Business Analyst → thiết kế luồng Input/Output/sơ đồ → một Mega-Prompt trọn gói → code production kèm Javadoc và Unit Test**. Điểm quan trọng nhất khi thiết kế prompt là ghim rõ **thứ tự áp dụng ưu đãi** (cơ bản → nhân đôi cuối tuần → +20% VIP) và **liệt kê tường minh các Edge Case** (đơn = 0, đơn âm) để AI không bỏ sót. Nhờ đó, AI sinh ra giải pháp đạt chuẩn merge lên nhánh chính, đúng nghiệp vụ và có kiểm thử bao phủ.
