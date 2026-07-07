# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ - Fraud Detector)

## 1. Mô tả ngắn gọn ý đồ thiết kế quy trình 2 bước
Quy trình được thiết kế nhằm mục đích kiểm soát chất lượng mã nguồn thông qua vòng lặp phản hồi tăng dần:
* **Bước 1 (Sinh mã nguồn ban đầu):** Tập trung vào việc triển khai nhanh chóng toàn bộ nghiệp vụ phát hiện giao dịch đáng ngờ dựa trên các luật nghiệp vụ đề ra. Việc này kiểm tra xem AI có hiểu đúng luật và xử lý các giá trị biên tốt hay không.
* **Bước 2 (Kiểm toán chéo hiệu năng - Performance Audit):** Tập trung tối ưu hóa phi chức năng (non-functional requirements). Bằng cách đặt câu hỏi "What-if" với tải dữ liệu lớn (10,000 giao dịch), ta bắt AI đóng vai chuyên gia tối ưu để tìm ra điểm nghẽn của thuật toán $O(N^2)$ ở Bước 1 và đề xuất giải pháp có độ phức tạp thấp hơn là $O(N \log N)$ bằng cách gom nhóm và sắp xếp.

---

## 2. Nội dung các Prompt thiết kế

### Bước 1: Prompt sinh mã nguồn (Code Generation Prompt)
```text
Hãy đóng vai trò là một Java Backend Developer. Hãy viết một class Java có tên là FraudDetector để phát hiện các giao dịch đáng ngờ từ danh sách lịch sử giao dịch.

[Nghiệp vụ phát hiện giao dịch đáng ngờ]
Một giao dịch (Transaction) sẽ bị coi là đáng ngờ (Fraud) nếu:
1. Giá trị của giao dịch đơn lẻ vượt quá 100,000,000 VND.
2. Hoặc, xuất hiện hai giao dịch liên tiếp trên cùng một thẻ (cardId) được thực hiện tại hai vị trí địa lý khác nhau trong khoảng thời gian dưới 10 phút. Lúc này, cả hai giao dịch này đều bị gắn cờ đáng ngờ.

[Ràng buộc kỹ thuật]
- Viết phương thức public List<Transaction> detectFraud(List<Transaction> transactions).
- Sử dụng Java 8 Date Time API (LocalDateTime) để tính toán chênh lệch thời gian.
- Xử lý các trường hợp dữ liệu lỗi biên: danh sách input bị null, trống, hoặc giao dịch bị thiếu thông tin cardId, location, transactionTime.
- Trình bày mã nguồn đầy đủ của class Transaction và class FraudDetector.
```

### Bước 2: Prompt kiểm chứng chéo hiệu năng (Performance Audit Prompt)
```text
Hãy đóng vai trò là một chuyên gia tối ưu hiệu năng thuật toán Java. 
Mã nguồn phát hiện giao dịch đáng ngờ bạn vừa tạo ở Bước 1 đang sử dụng hai vòng lặp lồng nhau khiến độ phức tạp thời gian đạt O(N^2). Khi số lượng giao dịch trong danh sách lên tới 10,000 phần tử hoặc nhiều hơn, thuật toán này sẽ làm nghẽn hệ thống do số phép so sánh quá lớn.

Nhiệm vụ của bạn:
1. Phân tích chi tiết điểm nghẽn hiệu năng (Performance Bottleneck) của thuật toán O(N^2) hiện tại.
2. Đề xuất giải pháp tối ưu thuật toán đưa độ phức tạp thời gian về O(N log N) bằng cách phân nhóm giao dịch theo thẻ (cardId) và sắp xếp theo thời gian giao dịch để thực hiện so sánh lân cận.
3. Cung cấp mã nguồn Java FraudDetector hoàn chỉnh đã được tối ưu.
```

---

## 3. Minh chứng chạy thực tế (Prompt & Phản hồi của AI)

```markdown
### LƯỢT CHAT 1: SINH MÃ NGUỒN BAN ĐẦU (BƯỚC 1)

**User Prompt:**
[Nội dung Prompt sinh mã nguồn Bước 1 ở trên]

**AI Response:**
Chào bạn, tôi sẽ giúp bạn xây dựng lớp `Transaction` và lớp `FraudDetector` xử lý logic phát hiện giao dịch đáng ngờ bằng Java. Dưới đây là mã nguồn triển khai ban đầu:

#### 1. Lớp Transaction đại diện cho dữ liệu giao dịch:
```java
import java.time.LocalDateTime;

public class Transaction {
    private String id;
    private String cardId;
    private double amount;
    private String location;
    private LocalDateTime transactionTime;
    private boolean isSuspicious;

    public Transaction(String id, String cardId, double amount, String location, LocalDateTime transactionTime) {
        this.id = id;
        this.cardId = cardId;
        this.amount = amount;
        this.location = location;
        this.transactionTime = transactionTime;
        this.isSuspicious = false;
    }

    // Getters and Setters
    public String getId() { return id; }
    public String getCardId() { return cardId; }
    public double getAmount() { return amount; }
    public String getLocation() { return location; }
    public LocalDateTime getTransactionTime() { return transactionTime; }
    public boolean isSuspicious() { return isSuspicious; }
    public void setSuspicious(boolean suspicious) { isSuspicious = suspicious; }
}
```

#### 2. Lớp FraudDetector với thuật toán O(N^2):
```java
import java.time.Duration;
import java.util.ArrayList;
import java.util.List;

public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        // Xử lý trường hợp danh sách null hoặc trống
        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        List<Transaction> fraudTransactions = new ArrayList<>();

        // Vòng lặp thứ nhất duyệt qua toàn bộ giao dịch
        for (int i = 0; i < transactions.size(); i++) {
            Transaction t1 = transactions.get(i);

            // Kiểm tra dữ liệu biên hợp lệ
            if (t1 == null || t1.getCardId() == null || t1.getLocation() == null || t1.getTransactionTime() == null) {
                continue;
            }

            // Luật 1: Giá trị đơn lẻ > 100M VND
            if (t1.getAmount() > 100_000_000) {
                t1.setSuspicious(true);
            }

            // Luật 2: So sánh chéo với các giao dịch khác
            for (int j = 0; j < transactions.size(); j++) {
                if (i == j) continue; // Không tự so sánh với chính mình

                Transaction t2 = transactions.get(j);
                
                // Kiểm tra dữ liệu biên của giao dịch đối sánh
                if (t2 == null || t2.getCardId() == null || t2.getLocation() == null || t2.getTransactionTime() == null) {
                    continue;
                }

                // Cùng thẻ nhưng khác vị trí địa lý
                if (t1.getCardId().equals(t2.getCardId()) && !t1.getLocation().equals(t2.getLocation())) {
                    long minutesBetween = Math.abs(Duration.between(t1.getTransactionTime(), t2.getTransactionTime()).toMinutes());
                    // Khoảng thời gian dưới 10 phút
                    if (minutesBetween < 10) {
                        t1.setSuspicious(true);
                        t2.setSuspicious(true);
                    }
                }
            }
        }

        // Gom các giao dịch bị đánh dấu đáng ngờ vào danh sách kết quả
        for (Transaction t : transactions) {
            if (t != null && t.isSuspicious()) {
                fraudTransactions.add(t);
            }
        }

        return fraudTransactions;
    }
}
```

---

### LƯỢT CHAT 2: PHÂN TÍCH VÀ TỐI ƯU HÓA HIỆU NĂNG (BƯỚC 2)

**User Prompt:**
[Nội dung Prompt kiểm chứng chéo hiệu năng Bước 2 ở trên]

**AI Response:**
Chào bạn! Tôi là chuyên gia tối ưu thuật toán. Dưới đây là phân tích chi tiết và mã nguồn tối ưu hóa cho lớp `FraudDetector`:

#### 1. Phân tích điểm nghẽn hiệu năng (Performance Bottleneck)
Trong mã nguồn ở Bước 1, để kiểm tra điều kiện "hai giao dịch liên tiếp trên cùng một thẻ ở vị trí khác nhau trong dưới 10 phút", bạn sử dụng hai vòng lặp lồng nhau để so sánh cặp phần tử `(t1, t2)`:
* Số lượng phép so sánh là $N \times (N-1) \approx N^2$ phép so sánh.
* Với $N = 10,000$ giao dịch, số lần lặp sẽ lên tới $10,000 \times 10,000 = 100,000,000$ (100 triệu) phép tính. Điều này gây tốn CPU nghiêm trọng và gây nghẽn luồng xử lý API chính.

#### 2. Giải pháp tối ưu hóa O(N log N)
Chúng ta có thể loại bỏ hoàn toàn việc so sánh chéo $O(N^2)$ bằng cách:
1. **Phân nhóm theo CardId:** Gom tất cả giao dịch có cùng số thẻ vào một danh sách riêng bằng cách sử dụng `HashMap`.
2. **Sắp xếp theo thời gian:** Đối với mỗi nhóm giao dịch của một thẻ, ta tiến hành sắp xếp các giao dịch tăng dần theo `transactionTime`. Việc sắp xếp này tốn thời gian $O(K \log K)$ với $K$ là số giao dịch của thẻ đó.
3. **So sánh lân cận:** Khi danh sách giao dịch của thẻ đã được sắp xếp theo thời gian, ta chỉ cần duyệt qua danh sách này một lần duy nhất từ đầu đến cuối và so sánh phần tử thứ `i` với phần tử thứ `i + 1`. Nếu hai giao dịch liền kề này có vị trí khác nhau và thời gian cách nhau dưới 10 phút, ta đánh dấu cả hai là đáng ngờ. Độ phức tạp bước này chỉ là $O(K)$.

Tổng độ phức tạp thời gian lúc này giảm xuống còn **$O(N \log N)$** (chủ yếu do bước sắp xếp). Với $N = 10,000$, số phép tính tối đa chỉ rơi vào khoảng vài chục nghìn phép tính, thực thi dưới vài mili-giây.

#### 3. Mã nguồn Java FraudDetector tối ưu hoàn chỉnh

```java
import java.time.Duration;
import java.util.*;

public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        List<Transaction> fraudTransactions = new ArrayList<>();

        // Bước 1: Xử lý luật 1 (Giá trị đơn lẻ > 100M) và Phân nhóm giao dịch theo cardId
        Map<String, List<Transaction>> transactionsByCard = new HashMap<>();

        for (Transaction t : transactions) {
            if (t == null) continue;

            // Kiểm tra luật 1 độc lập
            if (t.getAmount() > 100_000_000) {
                t.setSuspicious(true);
            }

            // Bỏ qua các giao dịch thiếu dữ liệu để tránh NullPointerException khi so sánh
            if (t.getCardId() == null || t.getLocation() == null || t.getTransactionTime() == null) {
                continue;
            }

            // Thêm vào nhóm tương ứng với cardId
            transactionsByCard.computeIfAbsent(t.getCardId(), k -> new ArrayList<>()).add(t);
        }

        // Bước 2: Duyệt qua từng nhóm cardId để sắp xếp và so sánh lân cận
        for (List<Transaction> cardTxns : transactionsByCard.values()) {
            if (cardTxns.size() < 2) {
                continue; // Nếu thẻ chỉ có 1 giao dịch, không cần so sánh thời gian chênh lệch
            }

            // Sắp xếp các giao dịch của thẻ này theo thời gian tăng dần
            cardTxns.sort(Comparator.comparing(Transaction::getTransactionTime));

            // So sánh các giao dịch liền kề
            for (int i = 0; i < cardTxns.size() - 1; i++) {
                Transaction current = cardTxns.get(i);
                Transaction next = cardTxns.get(i + 1);

                // Khác vị trí địa lý
                if (!current.getLocation().equals(next.getLocation())) {
                    long minutesBetween = Duration.between(current.getTransactionTime(), next.getTransactionTime()).toMinutes();
                    
                    // Thời gian cách nhau dưới 10 phút (do đã sắp xếp nên next luôn sau hoặc bằng current)
                    if (minutesBetween < 10) {
                        current.setSuspicious(true);
                        next.setSuspicious(true);
                    }
                }
            }
        }

        // Thu thập kết quả
        for (Transaction t : transactions) {
            if (t != null && t.isSuspicious()) {
                fraudTransactions.add(t);
            }
        }

        return fraudTransactions;
    }
}
```
```
