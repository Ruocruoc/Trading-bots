# Kế hoạch nghiên cứu Crypto Perp 1D

Nhóm gồm hai sinh viên Fintech, dự kiến làm từ 04/01/2027 đến 28/03/2027. Mỗi thành viên dành khoảng 7 giờ mỗi tuần, tương đương 168 giờ công cho cả nhóm.

Lịch được dời sang tháng 01/2027 để hai thành viên tập trung thi học kỳ trong tháng 12/2026.

[Checklist, deadline và đầu ra theo tuần](CHECKLIST_DEADLINE.md)

## Mục tiêu và phạm vi

Sau 12 tuần, nhóm có thể giải thích cơ chế hình thành giá và rủi ro của hợp đồng vĩnh cửu, kiểm định một giả thuyết trên dữ liệu lịch sử và viết Trading Plan 1D v1.0 cho BTC và ETH Perp. Kết quả cuối kỳ gồm dữ liệu và cách tái lập, báo cáo kể cả khi kết quả bất lợi, bản kế hoạch giao dịch và biên bản quyết định có đủ điều kiện để paper trading hay cần nghiên cứu thêm.

- Dùng nến ngày đã đóng để xác định bối cảnh và tín hiệu. Chốt sàn, ký hiệu hợp đồng, quy ước nến ngày và mốc dữ liệu ở tuần 3. Mốc nến của sàn và deadline của nhóm được ghi riêng.
- Phân bổ thời gian tham chiếu cho cả kỳ gồm 60% học kiến thức, 30% quan sát và kiểm định, 10% viết quy tắc giao dịch. Tỷ trọng từng tuần thay đổi theo đầu ra.
- Trong 12 tuần, nhóm làm nghiên cứu lịch sử, mô phỏng và chuẩn bị paper trading. Phát triển bot thuộc giai đoạn tiếp theo.

## Cách tiếp cận

1. **Cơ chế thị trường.** Bắt đầu từ cung cầu, giá khớp, thanh khoản đối ứng và động cơ của các chủ thể. Khi phân tích Perp, xem thêm ký quỹ, giá tham chiếu, funding và thanh lý.
2. **Quan sát có thể lặp lại.** Định nghĩa điều kiện nhận diện xu hướng, vùng đi ngang và phá vỡ bằng dữ liệu nhìn thấy tại thời điểm quan sát. Ghi cả các tình huống phù hợp, thất bại và khó phân loại. Tách điều quan sát được khỏi cách lý giải, nhất là khi diễn giải OI, funding và thanh lý.
3. **Kiểm định quy luật theo xác suất.** Ưu tiên tính tiếp diễn của xu hướng và động lượng. Hồi quy về trung bình, cụm biến động và phá vỡ thất bại là hướng đối chiếu. Mỗi hiện tượng cần nêu rõ bối cảnh, cách đo, kết quả kỳ vọng và điều kiện khiến nhóm bác bỏ giả thuyết.
4. **Giới hạn chỉ báo.** Dùng biểu đồ nến trần khi học cấu trúc và hành vi giá. Khối lượng, OI và funding là dữ liệu bổ sung để mô tả thị trường. ATR hoặc biến động lịch sử chỉ dùng khi cần lượng hóa biên độ hay rủi ro. Chỉ thêm công cụ đo khi nhóm nêu được vai trò và cách đánh giá giá trị bổ sung của nó.

## Phân vai và phản biện chéo

| Vai trò | Trách nhiệm chính |
| --- | --- |
| A · Hải | Dẫn dắt phần cơ chế thị trường, cấu trúc giá, bối cảnh và đặc tả setup. Ghi ví dụ, phản ví dụ và các điều kiện vô hiệu. |
| B · Giang | Dẫn dắt phần nguồn dữ liệu, chuẩn hóa, kiểm định và đo lường rủi ro. Ghi giả định, giới hạn dữ liệu và cách tái lập. |
| A + B | Mỗi người tự phân tích trước khi đối chiếu. Người phụ trách bàn giao bằng chứng, người còn lại kiểm tra và ghi một cách giải thích khác. Cả hai cùng chốt thay đổi quy tắc và kết luận cuối kỳ. |

Khi rà soát cuối tuần, ghi kết luận, điểm còn bất đồng và hành động tiếp theo ngay cạnh đầu ra liên quan.

## Lộ trình và mốc nghiệm thu

| Tuần | Trọng tâm | Điều kiện nghiệm thu |
| --- | --- | --- |
| 1-3 | Bản chất thị trường, vi cấu trúc, cơ chế Crypto Perp | Cả hai giải thích được cách lệnh tác động lên giá, phân biệt các loại giá và mô tả funding, ký quỹ, thanh lý. Chốt phạm vi BTC/ETH và ghi rõ nguồn cùng giới hạn dữ liệu. |
| 4-7 | Cấu trúc thị trường, Price Action, thanh khoản, dòng vốn, vĩ mô và chu kỳ | Có quy tắc gắn nhãn, bộ 100 tình huống có cả ví dụ thất bại và một mẫu được gắn nhãn độc lập. Nhật ký bối cảnh phân biệt dữ liệu quan sát với giả thuyết giải thích. |
| 8-9 | Đặc tả giả thuyết và kiểm định thực nghiệm | Khóa quy tắc và cách chia mẫu trước khi xem kết quả ngoài mẫu. Có báo cáo đối chiếu theo tài sản và trạng thái thị trường, giả định chi phí và cách tái lập. |
| 10-12 | Quản trị rủi ro và tâm lý, Trading Plan 1D, nghiệm thu | Có quy tắc rủi ro mô phỏng, bản Trading Plan v1.0, nhật ký mẫu và quyết định chung về bước paper trading. |

## Quy trình kiểm định

1. **Đăng ký trước quy tắc.** Tuần 8, chốt một giả thuyết chính và ghi định nghĩa tín hiệu, tập dữ liệu, mốc chia mẫu theo thời gian, thước đo chính, nhóm đối chứng, cách xử lý tín hiệu chồng lấn và tiêu chí đánh giá. Một ví dụ để cân nhắc là H01, kiểm tra xem lợi suất 5 ngày sau khi nến 1D đóng trên mức cao nhất của 20 nến liền trước có cao hơn các quan sát cùng trạng thái thị trường hay không. Các kỳ 1, 3, 10 và 20 ngày có thể dùng để mô tả bổ sung nếu được ghi trước.
2. **Kiểm tra dữ liệu.** Ghi nguồn, khoảng thời gian có dữ liệu, đơn vị, mốc nến và dấu thời gian mà từng biến có thể được biết. Kiểm tra nến thiếu hoặc trùng, cách nối dữ liệu giá và funding, và đánh dấu phần OI bị thiếu. Lưu phiên bản dữ liệu hoặc hướng dẫn lấy lại cùng cấu hình kiểm định.
3. **Chạy kiểm định theo thời gian.** Phát hiện tín hiệu sau khi nến đóng và đo từ mức giá có thể khớp ở kỳ sau. Dùng mẫu phát triển để thử quy tắc, rồi kiểm tra trên đoạn ngoài mẫu đã giữ lại. Xử lý phụ thuộc do các kỳ nắm giữ chồng lấn và loại các quan sát có cửa sổ kết quả đi qua mốc chia mẫu.
4. **Đọc báo cáo.** Ghi số quan sát, mức chênh lệch với đối chứng, độ bất định và kết quả theo BTC/ETH, trạng thái thị trường và từng đoạn mẫu. Với mô phỏng giao dịch, báo cáo trước và sau phí, trượt giá và các khoản funding thực trả hoặc nhận trong thời gian giữ vị thế. Ghi số lần thử, phân tích độ nhạy và kiểm tra kết quả có bị chi phối bởi một vài quan sát hay không.
5. **Kết luận và tái lập.** Kết luận theo ba trạng thái gồm có bằng chứng ủng hộ, có bằng chứng đi ngược và chưa đủ bằng chứng. Người phản biện chạy lại theo hướng dẫn hoặc tái lập phép tính trên một mẫu kiểm tra. Mọi sửa đổi sau khi xem ngoài mẫu được ghi là phiên bản mới cần dữ liệu đánh giá mới.

## Trading Plan 1D và bước tiếp theo

- Xem xét ba setup ứng viên gồm **Trend Pullback**, **Range Breakout** và **Failed Breakout**. Chỉ đưa vào danh sách thử paper trading các setup có quy tắc tái lập và bằng chứng phù hợp với tiêu chí đã chốt.
- Mỗi setup có bối cảnh, thời điểm quan sát, điều kiện kích hoạt, giá mô phỏng có thể khớp, điều kiện vô hiệu, quy tắc thoát và điều kiện đứng ngoài.
- Kế hoạch bao gồm cách tính quy mô vị thế mô phỏng, giới hạn rủi ro từng lệnh và tổng vị thế BTC/ETH, drawdown, trường hợp thanh lý và điều kiện tạm dừng. Nhật ký ghi cả quyết định đứng ngoài và lý do.
- Cuối tuần 12, hai thành viên cùng ký xác nhận quyết định **sẵn sàng paper trading** hoặc **tiếp tục nghiên cứu** theo checklist. Sau khi có nhật ký paper trading, nhóm mới đánh giá phần quy tắc nào đủ rõ để chuyển thành yêu cầu cho bot.
