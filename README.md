# Bài 4: Bóc tách khiếu nại tự do thành dữ liệu có cấu trúc

Câu chat tự do của khách hàng thường chứa thời gian tương đối, cảm xúc chồng chéo và nhiều tầng yêu cầu - đây là lý do bóc tách máy móc rất dễ sai ở ba chỗ hiểm dù câu văn thoạt nhìn không quá phức tạp. Để thấy rõ từng chỗ, phần dưới lấy câu khiếu nại sau làm đối tượng phân tích.

```
Đơn hàng công nghệ mã #APP-9981 giao chậm quá. Tôi đặt từ thứ Hai mà tới giờ là thứ Sáu rồi vẫn chưa thấy tăm hơi đâu. Lúc mua nhân viên cam kết giao trong vòng 24 giờ. Trễ hẹn tới tận 4 ngày rồi! Tôi yêu cầu kiểm tra ngay, nếu do lỗi vận chuyển thì hoàn tiền lại cho tôi.
```

Record cần điền vào:

```java
public record ComplaintExtraction(String orderCode, String issueType, int delayHours, String customerDemand, boolean requiresUrgentEscalation) {}
```

## 1. Ba cái bẫy trong câu chat

Bẫy đầu tiên nằm ở trường delayHours. Câu chat chứa hai cách đo thời gian trễ hoàn toàn khác nhau: khách tự nói "trễ hẹn 4 ngày" (tương đương 96 giờ), nhưng nếu tính từ dữ kiện - đặt thứ Hai, cam kết giao trong 24 giờ tức hạn thứ Ba, nay thứ Sáu - thì ra 3 ngày (72 giờ). Mô hình không được chỉ dẫn sẽ tự chọn một trong hai cách tính hoặc trả về chuỗi "4 ngày" sai kiểu dữ liệu. Quy tắc đúng là ưu tiên con số khách tự tuyên bố khi nó có mặt trong câu.

Bẫy thứ hai là phân loại issueType. Khách nhắc đến hoàn tiền nên pipeline thiếu hướng dẫn sẽ nhận dạng từ khóa đó và gán REFUND_REQUEST. Cách phân loại này sai vì nó dựa vào yêu cầu giải quyết, không dựa vào bản chất sự cố. Khách bị giao trễ là sự kiện đã xảy ra; hoàn tiền là cách khách muốn được đền bù. Hai thứ này không thay thế được nhau trong việc phân loại, và kết quả đúng phải là LATE_DELIVERY.

Bẫy thứ ba liên quan đến requiresUrgentEscalation. Cờ này cần bật khi thỏa ít nhất một trong hai điều kiện: khách đòi hoàn tiền, hoặc ngôn từ thể hiện bức xúc mạnh. Ca này đáp ứng cả hai - có cụm "hoàn tiền lại cho tôi" và giọng văn bức xúc rõ qua các cụm "chưa thấy tăm hơi" cùng "tận 4 ngày rồi". Nếu prompt chỉ kiểm tra một điều kiện thì có nguy cơ bỏ sót tín hiệu khẩn ở những ca chỉ thỏa điều kiện còn lại.

## 2. Prompt hoàn chỉnh

```
VAI TRÒ:
Bạn là hệ thống bóc tách dữ liệu khiếu nại tự động phục vụ phần mềm CRM. Đầu ra của bạn được máy parse trực tiếp, không có bước xử lý thủ công nào sau đó. Sai một trường là toàn bộ record lỗi.

NGỮ CẢNH:
Câu khiếu nại của khách nằm giữa hai dấu phân cách <complaint> và </complaint> dưới đây. Đọc toàn bộ nội dung trước khi điền vào từng trường.

<complaint>
{complaint}
</complaint>

QUY TẮC BÓC TÁCH TỪNG TRƯỜNG:

- orderCode: Lấy mã đơn hàng trong câu khiếu nại. Nếu mã có ký tự "#" đứng đầu thì bỏ ký tự đó, chỉ giữ phần mã (ví dụ "#APP-9981" ghi thành "APP-9981"). Không tìm thấy mã nào thì trả về null.

- issueType: Bắt buộc chọn ĐÚNG MỘT giá trị trong danh sách sau, không thêm không bớt, không viết biến thể:
  LATE_DELIVERY - giao hàng trễ so với thời gian cam kết
  DAMAGED_GOODS - hàng bị hỏng, vỡ, méo mó khi khách nhận được
  WRONG_ITEM - giao sai mặt hàng so với đơn đặt
  REFUND_REQUEST - khách chỉ thuần yêu cầu hoàn tiền, không kèm sự cố giao nhận nào khác
  OTHER - không khớp bất kỳ loại nào ở trên
  Quy tắc vàng: phân loại theo BẢN CHẤT SỰ CỐ khách đang gặp phải, không theo yêu cầu giải quyết của khách. Khách bị giao trễ rồi yêu cầu hoàn tiền thì issueType vẫn là LATE_DELIVERY vì bản chất sự cố là giao trễ; hoàn tiền là cách khách muốn được đền bù, không phải tên loại sự cố. Cấm sáng tạo giá trị ngoài danh sách.

- delayHours: Quy đổi mọi cách diễn đạt thời gian trễ về số nguyên giờ (int). Quy ước: 1 ngày = 24 giờ, 1 tuần = 168 giờ. Nếu khách tự tuyên bố số ngày hoặc giờ trễ (ví dụ "trễ hẹn 4 ngày"), ưu tiên dùng con số đó và quy đổi (4 ngày = 96 giờ). Nếu khách không nói thẳng mà chỉ cho dữ kiện ngày đặt, cam kết giao và ngày hiện tại thì tự tính số ngày trễ rồi nhân 24. Không có thông tin nào thì trả về 0.

- customerDemand: Tóm tắt yêu cầu của khách thành một câu ngắn gọn, trung tính, không thêm suy diễn. Nếu có nhiều yêu cầu thì nối bằng dấu phẩy.

- requiresUrgentEscalation: Trả về true nếu thỏa MỘT TRONG HAI điều kiện sau, ngược lại false:
  (1) Khách yêu cầu hoàn tiền ở bất kỳ dạng diễn đạt nào (hoàn tiền, trả lại tiền, refund).
  (2) Ngôn từ thể hiện bức xúc mạnh: chữ in hoa bất thường, chấm than dồn dập, dọa khiếu nại lên cấp cao hơn, từ ngữ gay gắt. Ca thỏa cả hai điều kiện vẫn chỉ trả về true, không trả về giá trị nào khác.

RÀNG BUỘC ĐẦU RA:
Chỉ trả về đúng một đối tượng JSON hợp lệ. Ký tự đầu tiên là "{", ký tự cuối cùng là "}". Cấm thêm markdown code fence, cấm lời dẫn, cấm chú thích, cấm trường ngoài schema.

ĐỊNH DẠNG ĐẦU RA:
{formatInstructions}
```

## 3. Định dạng đầu ra mà BeanOutputConverter sinh cho record

BeanOutputConverter trong Spring AI tự động tạo chuỗi format instructions từ class hoặc record truyền vào, rồi nội suy chuỗi đó vào placeholder `{formatInstructions}` trong prompt. Với record ComplaintExtraction gồm năm trường, converter sinh ra nội dung tương tự như sau.

```
Your response should be in JSON format.
Do not include any explanations, only provide a RFC8259 compliant JSON response following this format without deviation.
Do not include markdown code blocks in your response.
Remove the ```json and ``` from the response.
Here is the JSON Schema instance your output must adhere to:
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "orderCode": {
      "type": "string",
      "description": "Mã đơn hàng trích xuất từ câu khiếu nại, không bao gồm ký tự # đứng đầu. Trả về null nếu không tìm thấy mã."
    },
    "issueType": {
      "type": "string",
      "description": "Loại sự cố theo bản chất khách gặp phải. Chỉ chọn một trong năm giá trị: LATE_DELIVERY, DAMAGED_GOODS, WRONG_ITEM, REFUND_REQUEST, OTHER."
    },
    "delayHours": {
      "type": "integer",
      "description": "Số giờ giao hàng trễ so với cam kết, đã quy đổi toàn bộ về giờ nguyên. Trả về 0 nếu không có thông tin."
    },
    "customerDemand": {
      "type": "string",
      "description": "Tóm tắt yêu cầu của khách hàng thành một câu ngắn gọn, trung tính."
    },
    "requiresUrgentEscalation": {
      "type": "boolean",
      "description": "True nếu khách yêu cầu hoàn tiền hoặc ngôn từ thể hiện bức xúc mạnh. False trong trường hợp còn lại."
    }
  }
}
```

## 4. Kết quả bóc tách

```json
{"orderCode": "APP-9981", "issueType": "LATE_DELIVERY", "delayHours": 96, "customerDemand": "Kiểm tra đơn hàng ngay, hoàn tiền nếu lỗi do vận chuyển", "requiresUrgentEscalation": true}
```

Ba cái bẫy đều được xử lý đúng trong record này. Giá trị 96 giờ đến từ quy tắc ưu tiên con số khách tự tuyên bố - khách nói rõ "trễ hẹn 4 ngày" nên lấy 4 nhân 24, không tính lại từ thứ Hai đến thứ Sáu (cách đó cho ra 72 giờ, thấp hơn và không khớp lời khách). LATE_DELIVERY thắng nhờ quy tắc phân loại theo bản chất sự cố: giao hàng trễ là điều xảy ra với khách; hoàn tiền chỉ là yêu cầu đền bù kèm theo, không đủ để thay đổi tên loại sự cố. requiresUrgentEscalation mang giá trị true vì ca này thỏa cả hai điều kiện khẩn - có yêu cầu hoàn tiền tường minh và giọng văn bức xúc rõ ràng qua các cụm "chưa thấy tăm hơi" và "tận 4 ngày rồi".
