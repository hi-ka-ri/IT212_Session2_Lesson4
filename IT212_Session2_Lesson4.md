# BÀI 4: Phân tích & Lựa chọn (Liêm chính học thuật và Kiểm chứng đầu ra)

## Đáp án lựa chọn

**Chọn: Phương án B**

## Phân tích lý do lựa chọn

Phương án B thể hiện đúng trách nhiệm học thuật và vai trò của người học trong thời đại AI. Theo Lesson 5, AI chỉ là công cụ hỗ trợ sinh ý tưởng và mã nguồn ban đầu, còn người học phải đóng vai trò **kiểm duyệt viên (Verifier)** để đánh giá tính chính xác, độ tin cậy và sự phù hợp của kết quả trước khi sử dụng.

Trong bài toán tính toán tài chính, việc sử dụng kiểu dữ liệu `double` có thể tạo ra sai số do cách biểu diễn số thực trong hệ nhị phân. Những sai số nhỏ này có thể tích lũy qua nhiều lần tính lãi và dẫn đến kết quả không chính xác. Vì vậy, người học cần chủ động tra cứu tài liệu Java chính thức, nhận biết rằng `BigDecimal` là giải pháp tiêu chuẩn cho các phép tính tiền tệ, đồng thời yêu cầu AI tối ưu lại thuật toán theo hướng đúng kỹ thuật.

Ngoài việc cải thiện mã nguồn, phương án B còn yêu cầu tự xây dựng các trường hợp kiểm thử với dữ liệu biên như:

* Số tiền gửi rất lớn.
* Lãi suất rất nhỏ.
* Thời gian gửi kéo dài nhiều tháng hoặc nhiều năm.

Điều này giúp xác minh kết quả thực tế thay vì tin tưởng hoàn toàn vào đầu ra của AI. Đây chính là biểu hiện của tư duy phản biện, kiểm chứng và liêm chính học thuật.

## Nhược điểm của phương án A

Phương án A vi phạm nguyên tắc kiểm chứng đầu ra của AI. Sinh viên sao chép nguyên văn mã nguồn do AI tạo ra mà không đánh giá rủi ro kỹ thuật của kiểu dữ liệu `double`.

Mặc dù các bộ kiểm thử đơn giản có thể cho kết quả đúng, nhưng điều đó không chứng minh rằng chương trình phù hợp với bài toán tài chính thực tế. Việc tin tưởng hoàn toàn vào AI và bỏ qua bước kiểm chứng là hành vi thiếu trách nhiệm học thuật và tiềm ẩn nguy cơ tạo ra kết quả sai lệch.

## Nhược điểm của phương án C

Phương án C không giải quyết được vấn đề mà còn làm tình hình tệ hơn. Kiểu dữ liệu `float` có độ chính xác thấp hơn `double`, do đó sai số làm tròn sẽ lớn hơn.

Việc thay đổi từ `double` sang `float` chỉ nhằm tiết kiệm bộ nhớ nhưng không phù hợp với yêu cầu của các phép tính tài chính. Đồng thời, phương án này vẫn bỏ qua bước tra cứu tài liệu và kiểm chứng kết quả, thể hiện sự phụ thuộc quá mức vào AI thay vì áp dụng tư duy kỹ thuật và trách nhiệm của người học.

## Kết luận

**Phương án B là lựa chọn đúng nhất** vì thể hiện đầy đủ vai trò của người học trong thời đại AI: sử dụng AI như công cụ hỗ trợ, nhưng vẫn chủ động kiểm chứng, tra cứu tài liệu chính thống, đánh giá rủi ro kỹ thuật và xác nhận tính chính xác của kết quả trước khi đưa vào bài nộp hoặc sử dụng trong thực tế.
