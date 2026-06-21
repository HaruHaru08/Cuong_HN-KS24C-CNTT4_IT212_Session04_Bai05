## **1\. Ý đồ thiết kế quy trình 2 bước**

**Quy trình được thiết kế dựa trên triết lý "Chia để trị" (Separation of Concerns) và Tối ưu hóa tịnh tiến (Iterative Optimization):**

**Bước 1 \- Tập trung vào Tính đúng đắn (Correctness): Mục tiêu tối thượng của bước này là ép AI hiện thực hóa chính xác 100% các quy tắc nghiệp vụ (Business Rules) phức tạp của hệ thống Fraud Detection và xử lý triệt để các trường hợp dữ liệu biên lỗi (Edge Cases). Ở bước này, cấu trúc dữ liệu thô sơ (như duyệt $O(N^2)$) được chấp nhận miễn là logic nghiệp vụ không bị sót.**

**Bước 2 \- Tập trung vào Hiệu năng (Scale & Performance): Sau khi đã có một bộ khung logic chuẩn, ta chuyển sang bước kiểm toán chéo. Việc tách rời giúp AI không bị quá tải khi vừa phải nghĩ logic nghiệp vụ vừa phải tối ưu cấu trúc dữ liệu phức tạp ngay từ đầu. Bước này ép AI tự phân tích điểm nghẽn (Bottleneck) khi dữ liệu tăng lên $10,000$ phần tử và chuyển đổi giải thuật sang hướng Gom nhóm \+ Sắp xếp ($O(N \\log N)$).**

## **2\. Nội dung Prompt sinh mã nguồn (Bước 1\)**

**Plaintext**

**Vai trò: Bạn là một Kỹ sư phần mềm cao cấp tại FinTech "SmartCheck", chịu trách nhiệm viết module lõi cho hệ thống bảo mật.**

**Nhiệm vụ: Hãy tạo ra lớp \`FraudDetector\` trong Java chứa phương thức:**

**\`public static List\<Transaction\> detectFraud(List\<Transaction\> transactions)\`**

**Cấu trúc lớp Transaction giả định đã có sẵn các getter/setter:**

**\- id: String**

**\- cardId: String**

**\- amount: double**

**\- location: String**

**\- timestamp: java.time.LocalDateTime**

**Quy tắc nghiệp vụ phát hiện gian lận cần thực hiện:**

**1\. Quy tắc số tiền: Bất kỳ giao dịch đơn lẻ nào có amount \> 100,000,000 VND phải lập tức được gắn cờ là đáng ngờ.**

**2\. Quy tắc vị trí (Vận tốc bất khả thi): Nếu xuất hiện hai giao dịch liên tiếp trên cùng một thẻ (cùng cardId) được thực hiện tại hai vị trí địa lý khác nhau (location khác nhau) trong khoảng thời gian ĐƯỚI 10 phút, CẢ HAI giao dịch này đều bị gắn cờ là đáng ngờ. Sử dụng \`java.time.Duration.between\` để tính toán chênh lệch thời gian.**

**Ràng buộc xử lý dữ liệu lỗi biên (Edge Cases):**

**\- Nếu danh sách \`transactions\` là null hoặc rỗng, trả về một danh sách rỗng thay vì ném ra Exception.**

**\- Nếu một giao dịch bị thiếu dữ liệu quan trọng (ví dụ: cardId null, location null hoặc trống, timestamp null), hãy bỏ qua giao dịch đó và không xử lý để tránh lỗi Runtime.**

**Yêu cầu đầu ra: Hãy viết mã nguồn Java hoàn chỉnh cho lớp \`FraudDetector\`. Trả về danh sách chứa các đối tượng Transaction bị gắn cờ gian lận (không trùng lặp phần tử).**

## **3\. Nội dung Prompt kiểm chứng chéo hiệu năng (Bước 2\)**

**Plaintext**

**Vai trò: Bạn là một Chuyên gia tối ưu hóa thuật toán kiêm Kiến trúc sư hệ thống (Performance Engineer).**

**Ngữ cảnh: Mã nguồn ở Bước 1 hiện đang chạy tốt với lượng dữ liệu nhỏ. Tuy nhiên, hệ thống "SmartCheck" chuẩn bị nâng cấp lên quy mô lớn hơn. Khi danh sách giao dịch đầu vào lên tới 10,000 phần tử, việc sử dụng hai vòng lặp lồng nhau duyệt thủ công để so sánh từng cặp giao dịch (độ phức tạp O(N^2)) sẽ gây nghẽn nghiêm trọng cho luồng xử lý giao dịch thời gian thực (Real-time).**

**Nhiệm vụ của bạn:**

**1\. Hãy phân tích điểm nghẽn hiệu năng của thuật toán duyệt lồng O(N^2) ở Bước 1 khi N \= 10,000.**

**2\. Hãy tối ưu lại toàn bộ phương thức \`detectFraud\` bằng cách thay đổi chiến lược giải thuật:**

   **\- Sử dụng cơ chế Gom nhóm (Grouping) các giao dịch theo từng \`cardId\` (ví dụ dùng Map).**

   **\- Trong mỗi nhóm của cùng một \`cardId\`, thực hiện Sắp xếp (Sorting) các giao dịch tăng dần theo \`timestamp\`.**

   **\- Tiến hành so sánh lân cận (chỉ so sánh giao dịch liền kề nhau sau khi đã sắp xếp thời gian) để phát hiện quy tắc vị trí bất hợp lý.**

**3\. Mục tiêu: Đưa độ phức tạp thời gian từ O(N^2) xuống O(N log N) để xử lý mượt mà 10,000 phần tử. Giữ nguyên toàn bộ các quy tắc nghiệp vụ và ràng buộc xử lý lỗi biên ở Bước 1\.**

## **4\. Minh chứng thực tế: Nội dung Log Chat dạng Markdown**

**Dưới đây là toàn bộ log chat ghi lại quá trình làm việc thực tế với AI qua 2 lượt tương tác liên tiếp.**

### **LƯỢT CHAT 1: SINH MÃ NGUỒN BAN ĐẦU (BƯỚC 1\)**

**User:**

***(Chèn nội dung Prompt sinh mã nguồn ở Mục 2 vào đây)***

**AI:**

**Chào bạn, dưới đây là mã nguồn Java cho lớp FraudDetector thực hiện đúng các quy tắc nghiệp vụ và ràng buộc dữ liệu biên mà bạn yêu cầu. Trong phiên bản ban đầu này, tôi sử dụng giải thuật duyệt lặp lồng nhau để đảm bảo kiểm tra chính xác mọi cặp giao dịch của cùng một thẻ.**

**Java**

**import java.time.Duration;**

**import java.time.LocalDateTime;**

**import java.util.ArrayList;**

**import java.util.HashSet;**

**import java.util.List;**

**import java.util.Set;**

**public class FraudDetector {**

    **public static List\<Transaction\> detectFraud(List\<Transaction\> transactions) {**

        **// Xử lý lỗi biên: Danh sách null hoặc rỗng**

        **if (transactions \== null || transactions.isEmpty()) {**

            **return new ArrayList\<\>();**

        **}**

        **// Sử dụng Set để tránh trùng lặp các giao dịch bị gắn cờ**

        **Set\<Transaction\> fraudSet \= new HashSet\<\>();**

        **int n \= transactions.size();**

        **// Vòng lặp thứ nhất kiểm tra từng giao dịch**

        **for (int i \= 0; i \< n; i++) {**

            **Transaction t1 \= transactions.get(i);**

            **// Kiểm tra dữ liệu hợp lệ (Edge Cases)**

            **if (t1 \== null || t1.getCardId() \== null || t1.getLocation() \== null** 

                **|| t1.getLocation().trim().isEmpty() || t1.getTimestamp() \== null) {**

                **continue; // Bỏ qua giao dịch thiếu dữ liệu**

            **}**

            **// Quy tắc 1: Giao dịch có giá trị vượt quá 100,000,000 VND**

            **if (t1.getAmount() \> 100000000\) {**

                **fraudSet.add(t1);**

            **}**

            **// Vòng lặp thứ hai để so sánh cặp giao dịch phát hiện quy tắc vị trí**

            **for (int j \= i \+ 1; j \< n; j++) {**

                **Transaction t2 \= transactions.get(j);**

                **// Kiểm tra dữ liệu hợp lệ cho giao dịch thứ hai**

                **if (t2 \== null || t2.getCardId() \== null || t2.getLocation() \== null** 

                    **|| t2.getLocation().trim().isEmpty() || t2.getTimestamp() \== null) {**

                    **continue;**

                **}**

                **// Quy tắc 2: Cùng cardId, khác vị trí địa lý**

                **if (t1.getCardId().equals(t2.getCardId()) && \!t1.getLocation().equals(t2.getLocation())) {**

                    **// Tính khoảng cách thời gian giữa 2 giao dịch**

                    **long minutesBetween \= Math.abs(Duration.between(t1.getTimestamp(), t2.getTimestamp()).toMinutes());**

                    

                    **// Nếu dưới 10 phút, gắn cờ cả hai**

                    **if (minutesBetween \< 10\) {**

                        **fraudSet.add(t1);**

                        **fraudSet.add(t2);**

                    **}**

                **}**

            **}**

        **}**

        **return new ArrayList\<\>(fraudSet);**

    **}**

**}**

### **LƯỢT CHAT 2: KIỂM CHỨNG CHÉO VÀ TỐI ƯU HIỆU NĂNG (BƯỚC 2\)**

**User:**

***(Chèn nội dung Prompt kiểm chứng chéo hiệu năng ở Mục 3 vào đây)***

**AI:**

**Chào bạn, với tư cách là một Performance Engineer, tôi đã tiến hành phân tích mã nguồn ở Bước 1 và nhận thấy những điểm nghẽn nghiêm trọng khi hệ thống mở rộng quy mô lên $10,000$ phần tử. Dưới đây là phần phân tích chi tiết và giải pháp tối ưu mã nguồn.**

### **1\. Phân tích điểm nghẽn hiệu năng (O(N^2))**

**Vấn đề: Ở cấu trúc cũ, việc lồng 2 vòng lặp (for i và for j) để tìm kiếm cặp giao dịch vi phạm vị trí địa lý khiến số lần so sánh tối đa lên tới $\\frac{N \\times (N-1)}{2}$.**

**Tác động khi N \= 10,000: Số phép tính so sánh sẽ là khoảng $\\frac{10000^2}{2} \= 50,000,000$ (50 triệu) phép tính cho mỗi lượt quét. Nếu chạy thời gian thực trên luồng xử lý giao dịch của ứng dụng FinTech, điều này sẽ tiêu tốn tài nguyên CPU, gây nghẽn hàng đợi (thread starvation) và làm treo ứng dụng.**

### **2\. Giải pháp tối ưu (O(N log N))**

**Bước 1: Ta dùng một Map\<String, List\<Transaction\>\> để Gom nhóm tất cả giao dịch theo cardId chỉ với một lần duyệt duy nhất $O(N)$.**

**Bước 2: Với danh sách giao dịch của từng cardId, ta tiến hành Sắp xếp tăng dần theo timestamp. Độ phức tạp của việc sắp xếp toàn bộ dữ liệu này sẽ là $O(N \\log N)$.**

**Bước 3: Sau khi sắp xếp theo thời gian, nếu có 2 giao dịch vi phạm khoảng cách dưới 10 phút, chúng bắt buộc phải nằm cạnh nhau trong danh sách đã sắp xếp. Ta chỉ cần so sánh các phần tử liên kề (index và index \+ 1), đưa thời gian quét nội bộ về tuyến tính $O(N)$.**

**Tổng độ phức tạp thời gian được giảm đáng kể từ $O(N^2)$ xuống còn $O(N \\log N)$, hoàn toàn đáp ứng xử lý mượt mà $10,000$ hay thậm chí hàng trăm ngàn phần tử.**

### **3\. Mã nguồn Java tối ưu hoàn chỉnh**

**Java**

**import java.time.Duration;**

**import java.util.\*;**

**public class FraudDetector {**

    **public static List\<Transaction\> detectFraud(List\<Transaction\> transactions) {**

        **// Xử lý lỗi biên: Danh sách null hoặc rỗng**

        **if (transactions \== null || transactions.isEmpty()) {**

            **return new ArrayList\<\>();**

        **}**

        **Set\<Transaction\> fraudSet \= new HashSet\<\>();**

        **Map\<String, List\<Transaction\>\> groupMap \= new HashMap\<\>();**

        **// BƯỚC 1: Lọc dữ liệu lỗi biên, kiểm tra Quy tắc 1 (Số tiền) và Gom nhóm theo cardId**

        **for (Transaction t : transactions) {**

            **// Loại bỏ dữ liệu lỗi/thiếu thông tin cấu thành nghiệp vụ**

            **if (t \== null || t.getCardId() \== null || t.getLocation() \== null** 

                **|| t.getLocation().trim().isEmpty() || t.getTimestamp() \== null) {**

                **continue;**

            **}**

            **// Quy tắc 1: Kiểm tra số tiền vượt ngưỡng 100M VND**

            **if (t.getAmount() \> 100000000\) {**

                **fraudSet.add(t);**

            **}**

            **// Gom nhóm theo mã thẻ CardId**

            **groupMap.computeIfAbsent(t.getCardId(), k \-\> new ArrayList\<\>()).add(t);**

        **}**

        **// BƯỚC 2 & 3: Sắp xếp theo thời gian và Kiểm tra so sánh lân cận cho Quy tắc 2 (Vị trí)**

        **for (Map.Entry\<String, List\<Transaction\>\> entry : groupMap.entrySet()) {**

            **List\<Transaction\> cardTxns \= entry.getValue();**

            **// Nếu thẻ này chỉ có 1 giao dịch hợp lệ, không thể vi phạm quy tắc vị trí liên tiếp**

            **if (cardTxns.size() \< 2\) {**

                **continue;**

            **}**

            **// Sắp xếp các giao dịch của thẻ này theo thứ tự thời gian tăng dần**

            **cardTxns.sort(Comparator.comparing(Transaction.getTimestamp));**

            **// So sánh các giao dịch liên kề nhau**

            **for (int i \= 0; i \< cardTxns.size() \- 1; i++) {**

                **Transaction current \= cardTxns.get(i);**

                **Transaction next \= cardTxns.get(i \+ 1);**

                **// Nếu khác vị trí địa lý**

                **if (\!current.getLocation().equals(next.getLocation())) {**

                    **// Tính độ lệch thời gian giữa 2 giao dịch liên kề**

                    **long minutesBetween \= Duration.between(current.getTimestamp(), next.getTimestamp()).toMinutes();**

                    **// Nếu khoảng thời gian dưới 10 phút, cả hai đều đáng ngờ**

                    **if (minutesBetween \< 10\) {**

                        **fraudSet.add(current);**

                        **fraudSet.add(next);**

                    **}**

                **}**

            **}**

        **}**

        **// Chuyển kết quả Set sang List để trả về cho hệ thống SmartCheck**

        **return new ArrayList\<\>(fraudSet);**

    **}**

**}**

