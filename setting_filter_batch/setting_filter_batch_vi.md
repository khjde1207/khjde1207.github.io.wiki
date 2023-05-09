
# TTS Text Viewer Bộ lọc TTS / Chức năng sửa đổi lô văn bản

## Danh sách

---

[Chức năng bộ lọc TTS](#Chức-năng-bộ-lọc-TTS)

[Sửa đổi lô văn bản](#Sửa-đổi-lô-văn-bản)

[Chức năng tải xuống bộ lọc TTS](#Chức-năng-tải-xuống-bộ-lọc-TTS)

[Tải xuống chức năng sửa đổi hàng loạt](#Tải-xuống-chức-năng-sửa-đổi-hàng-loạt)

[Cách sử dụng mặc định](#Cách-sử-dụng-mặc-định)

[Cách sử dụng bữa ăn thông thường 1](#Cách-sử-dụng-bữa-ăn-thông-thường-1)

[Cách sử dụng bữa ăn thông thường 2](#Cách-sử-dụng-bữa-ăn-thông-thường-2)

[Cách sử dụng bữa ăn thông thường 3](#Cách-sử-dụng-bữa-ăn-thông-thường-3)

---

## Chức năng bộ lọc TTS

	Cài đặt -TTS Cài đặt bộ lọc
	
	Hàm này được sử dụng để sửa đổi các ký tự đặc biệt hoặc cụm từ gây phiền nhiễu trong quá trình phát lại TTS.
	
	Tính năng tải xuống cho phép bạn thêm một số mẫu mà nhà phát triển đã thực hiện trước với sở thích của bạn.
	
	Bộ lọc có thể được thực hiện một cách đơn giản, nhưng sử dụng các biểu thức thông thường có thể thay đổi cấu trúc phức tạp.

[Danh sách](#Danh sách)

---

## Sửa đổi lô văn bản

	Cài đặt -Text sửa đổi lô
	
	Hàm này là một tính năng loại bỏ một số ký tự đặc biệt, cụm từ gây phiền nhiễu hoặc thay đổi thành các chữ cái khác.
	
	Không giống như bộ lọc TTS, các sửa đổi hàng loạt sẽ sửa đổi bản gốc.
	
	Mục đích đầu tiên được đưa ra để được thêm vào để sửa đổi trực tiếp các lỗi nhận thức thường xuyên sau khi điều trị OCR.
	
	Nếu bạn áp dụng, bạn có thể sửa đổi / xóa một số câu nhất định trong tài liệu.

[Danh sách](#Danh sách)

---

## Chức năng tải xuống bộ lọc TTS

	Đây là một tính năng cho phép bạn tải xuống bộ lọc TTS do nhà phát triển sản xuất.
	
	Nhà phát triển là người Hàn Quốc.
	
	Hầu hết các bộ lọc được viết bằng tiếng Hàn.
	
	Tuy nhiên, nếu bạn yêu cầu bạn thêm bộ lọc thông qua chức năng báo cáo hoặc báo cáo Telegram, bạn có thể thêm nó bất cứ lúc nào.
	
	Nếu bạn nói về các yêu cầu trên bức điện tín, tôi có thể giúp bạn trong giới hạn mà tôi biết.

[Danh sách](#Danh sách)

---

## Tải xuống chức năng sửa đổi hàng loạt

	Bạn có thể nhận được văn bản sửa đổi hàng loạt được sản xuất bởi nhà phát triển.
	
	Nhà phát triển là người Hàn Quốc.
	
	Sửa đổi lô được thêm vào để cải thiện lỗi nhận thức xảy ra nhiều lần sau khi điều trị OCR.
	
	Nó được sử dụng để sửa đổi nó khi nó được công nhận là một từ không ở trong nước sau khi nhận dạng OCR.
	
	Nếu bạn sử dụng chức năng báo cáo, bạn có thể cung cấp các bộ lọc và sửa đổi hàng loạt cho mỗi quốc gia.

[Danh sách](#Danh sách)

---

## Cách sử dụng mặc định

	Bộ lọc TTS hoặc sửa đổi hàng loạt sử dụng các cơ chế tương tự.
	
	Phương pháp mặc định khá đơn giản.
	
	Nhấp vào Nút Gỗ và Nút.
	
	Khi nó xuất hiện trong pop -ups, bạn có thể nhập văn bản để thay đổi trong trường văn bản.
	
	Để to Tot Fite đã nhập văn bản sẽ được kết thúc.
	
	Để thay đổi ba dấu chấm than thành một, bạn có thể nhập như sau.
	
	từ: !!!
	
	ĐẾN:!
	
	Như trên, bạn có thể thay đổi ba dấu chấm than thành một.
	
	Điều này có thể được ngăn chặn đọc dấu chấm than khi nghe TTS.

[Danh sách](#Danh sách)

---

## Cách sử dụng bữa ăn thông thường 1

	Biểu thức chính quy cung cấp một phương pháp thay đổi các ký tự bằng một mẫu cụ thể.
	
	Ví dụ, tôi sẽ lấy ba dấu chấm than được đề cập theo cách mặc định.
	
	Điều gì sẽ xảy ra nếu có nhiều hơn ba dấu chấm than?
	
	Nếu bạn không có bữa ăn thường xuyên, bạn cần nhập từ hai đến mười một. Đây là một nhiệm vụ rất khó chịu.
	
	Nếu bạn sử dụng các bữa ăn thông thường, bạn có thể chuyển đổi dấu chấm than bằng cách chỉ định nhiều hơn n hoặc n.
	
	Chúng tôi đã thêm các phím tắt để viết dễ dàng.
	
	1. Kiểm tra sử dụng thường xuyên.
	
	2. Từ! Nhập một bảng.
	
	3. Lặp lại nhiều lần trong ký tự trước. (Đường tắt)
	
	4. Tới :!
	
	Nếu bạn nhập như trên, nó sẽ là kết quả như sau.
	
	từ:! {1,}
	
	ĐẾN:!
	
	Nếu bạn nhập như trên, nếu dấu chấm than được lặp lại ít nhất một lần, bạn sẽ thay đổi thành một dấu chấm than.

[Danh sách](#Danh sách)

---

## Cách sử dụng bữa ăn thông thường 2

	Khi bạn sử dụng các bữa ăn thông thường, bạn có thể muốn thay đổi một số cụm từ và chỉ thay đổi một số cụm từ.
	
	Ví dụ, giả sử có một cụm từ như thế này:
	
	Aaabbb
	
	Aaaabbb
	
	Aaaabbbbbbbbbb
	
	Như trên, số lượng A và số B tồn tại ngẫu nhiên.
	
	Nếu A được để lại trước số, A có thể được sử dụng như sau nếu anh ta muốn thay đổi B sau này.
	
	Ý nghĩa của +có nghĩa là nhân vật xuất hiện liên tiếp.
	
	Từ: (a+) b+
	
	Tới: $ 1s
	
	kết quả :
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	Biểu thức chính quy trong ngang () có thể được duy trì bằng cách sử dụng $ 1.
	
	Nếu bạn muốn giữ B đầu tiên của B, bạn có thể viết như sau.
	
	Từ: (a+) (b) b+
	
	Đến: $ 1 $ 2S
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	Biểu thức chính quy trong độ ngang đầu tiên () là $ 1 và bữa ăn thông thường trong chiều ngang thứ hai là $ 2.
	
	Đây không phải là một ngữ pháp thấp cho những người sử dụng vcode.
	
	Nếu bạn áp dụng chức năng này, đó là một tính năng mạnh mẽ mà bạn có thể nghe càng nhiều càng tốt.

[Danh sách](#Danh sách)

---

## Cách sử dụng bữa ăn thông thường 3

	Tôi đã giải thích bữa ăn thường xuyên đặc biệt ở trên, vì vậy tôi sẽ giải thích khóa phím tắt thông thường.
	
	.: tin nhắn
	
	\ d: số
	
	+: Lặp lại lặp lại
	
	Nhấn nút văn bản. Bạn có thể thấy đầu vào này.
	
	+ Có nghĩa là sự lặp lại.+ Đề cập đến một số ký tự.
	
	Để lặp lại số lượng, bạn có thể nhập \ d+. Đây là bộ lọc xử lý tất cả các số.
	
	Nếu bạn trích xuất văn bản bằng OCR, bạn có thể nhập như sau nếu số trang gây phiền nhiễu.
	
	\ d {1,3} Nếu bạn làm điều này, tất cả 1 ~ 999 số sẽ bị xóa.
	
	Nếu bạn có bất kỳ câu hỏi bổ sung về các bữa ăn thông thường, xin vui lòng liên hệ với chúng tôi thông qua Telegrem.



[Danh sách](#Danh sách)

---


