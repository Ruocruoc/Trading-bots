# Checklist và deadline nghiên cứu Crypto Perp 1D

Nhóm dự kiến khởi động ngày 04/01/2027 và nghiệm thu ngày 28/03/2027. Deadline mỗi tuần là Chủ nhật theo giờ Việt Nam (UTC+7).

Lịch được dời sang tháng 01/2027 do hai thành viên thi học kỳ trong tháng 12/2026.

[Xem kế hoạch chung](PROJECT_MASTER_PLAN.md)

Hải phụ trách vai **A**, Giang phụ trách vai **B**. Các mục **A + B** do cả hai cùng thực hiện. Gắn link đầu ra vào mục tương ứng và đánh dấu hoàn thành sau khi người còn lại rà soát. Nếu lịch học hoặc lịch nghỉ thay đổi, ghi ngày mới và lý do vào mục bị ảnh hưởng.

## Tuần 1 · 04/01/2027-10/01/2027 · Bản chất thị trường tài chính

- [ ] **A** — Tóm tắt cung cầu, khám phá giá và vai trò của các chủ thể, gồm nhà tạo lập, người phòng hộ và người kinh doanh chênh lệch giá.
- [ ] **B** — Lập bảng khái niệm về hiệu quả thị trường, random walk, tài chính hành vi, động lượng, hồi quy về trung bình và cụm biến động.
- [ ] **A + B** — Đối chiếu ghi chú và giải thích bằng lời cách giá hình thành khi lệnh chủ động gặp thanh khoản đối ứng.
- **Đầu ra** — Ghi chú nền tảng và bảng thuật ngữ chung.

## Tuần 2 · 11/01/2027-17/01/2027 · Vi cấu trúc thị trường

- [ ] **A** — Minh họa sổ lệnh, spread, độ sâu và cách một lệnh thị trường khớp qua nhiều mức giá.
- [ ] **B** — Tính giá khớp bình quân, trượt giá và minh họa tác động giá trong hai ví dụ có độ sâu khác nhau.
- [ ] **A + B** — Đối chiếu phép tính và ghi những thông tin sổ lệnh mà nến 1D không thể hiện trực tiếp.
- **Đầu ra** — Hai ví dụ sổ lệnh có phép tính và ghi chú về giới hạn quan sát ở khung 1D.

## Tuần 3 · 18/01/2027-24/01/2027 · Cơ chế Perpetual Futures

- [ ] **A** — So sánh Spot, Futures có kỳ hạn và Perp. Giải thích index/mark/last price, funding, ký quỹ, cross/isolated, thanh lý và ADL theo tài liệu sàn.
- [ ] **B** — Đề xuất sàn và mã BTC/ETH Perp. Lập bảng nguồn, đơn vị, độ phủ, mốc nến ngày và thời điểm công bố OHLCV, OI, funding.
- [ ] **A + B** — Chốt phạm vi dữ liệu, kiểm tra một ví dụ funding và mở nhật ký giá–OI–funding của BTC/ETH. Ghi các cách diễn giải cạnh tranh.
- **Đầu ra** — Tóm tắt cơ chế Perp, bảng dữ liệu và nhật ký mẫu.

## Tuần 4 · 25/01/2027-31/01/2027 · Cấu trúc thị trường

- [ ] **A** — Viết quy tắc gắn nhãn swing high/low, xu hướng tăng/giảm, vùng đi ngang và phá cấu trúc trên biểu đồ nến trần. Ghi thời điểm mỗi nhãn có thể được xác nhận.
- [ ] **B** — Chuẩn bị mẫu ghi gồm ngày, hợp đồng, trạng thái, mốc giá, dữ liệu có sẵn lúc quan sát và ghi chú về trường hợp mơ hồ.
- [ ] **A + B** — Gắn nhãn độc lập trên cùng một mẫu, ghi điểm bất đồng rồi sửa định nghĩa. Bắt đầu bộ 100 tình huống.
- **Đầu ra** — Quy tắc gắn nhãn, mẫu ghi và kết quả đối chiếu lần đầu.

## Tuần 5 · 01/02/2027-07/02/2027 · Price Action

- [ ] **A** — Mô tả phá vỡ, kiểm tra lại vùng giá, phá vỡ thất bại, co hẹp biên độ và đảo chiều bằng tiêu chí quan sát.
- [ ] **B** — Rà số dòng trùng, độ phủ BTC/ETH, tỷ lệ nhóm tình huống và các ca chưa rõ. Tách bộ tình huống học tập khỏi mẫu kiểm định.
- [ ] **A + B** — Hoàn thành tối thiểu 100 tình huống khác nhau tính chung, có cả ca thành công và thất bại. Ghi một phần mẫu được cả hai gắn nhãn độc lập và chốt cách xử lý bất đồng.
- **Đầu ra** — Bộ 100 tình huống, quy tắc chọn ví dụ và bản đối chiếu nhãn.

## Tuần 6 · 08/02/2027-14/02/2027 · Thanh khoản và dòng vốn

- [ ] **A** — Nghiên cứu quét thanh khoản, squeeze và thanh lý dây chuyền. Viết ca minh họa có cách giải thích cạnh tranh.
- [ ] **B** — Đối chiếu các ca với khối lượng, OI và funding. Ghi độ phủ và giới hạn của dữ liệu thanh lý, dữ liệu Spot và các biến dòng vốn được xem xét.
- [ ] **A + B** — Chọn các biến đủ dữ liệu để dùng trong nghiên cứu và ghi phần chỉ phục vụ bối cảnh.
- **Đầu ra** — Nhật ký ca thị trường và danh sách biến có định nghĩa.

## Tuần 7 · 15/02/2027-21/02/2027 · Vĩ mô và chu kỳ thị trường

- [ ] **A** — Lập lịch nghiên cứu các sự kiện Fed/FOMC, lạm phát, việc làm và sự kiện riêng của crypto. Ghi kỳ vọng trước sự kiện nếu có nguồn.
- [ ] **B** — Ghi giờ công bố, mốc nến, phản ứng BTC/ETH và các yếu tố đồng thời như USD, lợi suất trái phiếu hoặc khẩu vị rủi ro.
- [ ] **A + B** — Viết nhật ký bối cảnh, gồm ít nhất một ca phản ứng khác kỳ vọng và giới hạn khi suy luận từ quan sát.
- **Đầu ra** — Nhật ký sự kiện và quy tắc ghi trạng thái thị trường.

## Tuần 8 · 22/02/2027-28/02/2027 · Xây dựng giả thuyết thị trường

- [ ] **A** — Đề xuất và chọn một giả thuyết chính, ưu tiên tính tiếp diễn xu hướng hoặc động lượng. Ghi cơ chế, điều kiện quan sát và phản ví dụ.
- [ ] **B** — Viết đặc tả tín hiệu, đối chứng, mốc chia mẫu theo thời gian, thước đo chính, chi phí và cách xử lý quan sát chồng lấn.
- [ ] **A + B** — Chốt quy tắc và tiêu chí kết luận trước khi mở kết quả ngoài mẫu. Lưu phiên bản đặc tả.
- **Đầu ra** — Đề cương kiểm định có ngày chốt và tiêu chí đánh giá.

## Tuần 9 · 01/03/2027-07/03/2027 · Kiểm định thực nghiệm

- [ ] **B** — Kiểm tra dữ liệu, chạy kiểm định đã chốt và báo cáo số mẫu, kết quả so với đối chứng, độ bất định, ngoài mẫu và chi phí.
- [ ] **A** — Kiểm tra tín hiệu và thời điểm có thể khớp trên một mẫu giao dịch. Đọc các ca thất bại và tái lập một kết quả từ hướng dẫn.
- [ ] **A + B** — Chốt kết luận theo đặc tả, ghi độ nhạy, hạn chế và các sai lệch dữ liệu hoặc cách đo còn lại.
- **Đầu ra** — Báo cáo kiểm định, dữ liệu hoặc hướng dẫn lấy lại và các bước tái lập.

## Tuần 10 · 08/03/2027-14/03/2027 · Quản trị rủi ro và tâm lý

- [ ] **B** — Tính kỳ vọng sau chi phí và drawdown mô phỏng. Đề xuất cách tính quy mô vị thế, giới hạn tổng rủi ro BTC/ETH và điều kiện dừng.
- [ ] **A** — Viết tình huống bất lợi cho thanh lý, trượt giá và thua lỗ liên tiếp. Lập mẫu nhật ký thiên kiến, gồm FOMO, thiên kiến xác nhận và ác cảm thua lỗ.
- [ ] **A + B** — Diễn tập tình huống và ghi hành động khi vượt giới hạn hoặc gặp sai lệch so với quy tắc.
- **Đầu ra** — Bảng quy tắc rủi ro mô phỏng, kịch bản bất lợi và mẫu nhật ký.

## Tuần 11 · 15/03/2027-21/03/2027 · Trading Plan 1D

- [ ] **A** — Viết bản nháp Trading Plan 1D. Gắn bằng chứng cho setup được chọn từ Trend Pullback, Range Breakout và Failed Breakout. Ghi điều kiện kích hoạt, vô hiệu, thoát và đứng ngoài.
- [ ] **B** — Đối chiếu quy tắc quản trị rủi ro và kiểm tra khả năng tái lập từ nến 1D đã đóng và dữ liệu có sẵn lúc quyết định.
- [ ] **A + B** — Diễn tập độc lập trên cùng vài ca lịch sử, ghi khác biệt về quyết định và chỉnh các điều khoản còn mơ hồ.
- **Đầu ra** — Bản nháp Trading Plan 1D và bản ghi các ca diễn tập.

## Tuần 12 · 22/03/2027-28/03/2027 · Nghiệm thu và chuẩn bị Paper Trading

- [ ] **A** — Hoàn thiện Trading Plan 1D v1.0, gồm quy trình ra quyết định và checklist trước/sau mỗi lệnh mô phỏng.
- [ ] **B** — Hoàn thiện hướng dẫn tái lập, môi trường mô phỏng, mẫu nhật ký và cách đối chiếu tín hiệu với giá khớp, chi phí, funding thực tế quan sát được.
- [ ] **A + B** — Xác nhận các đầu ra đủ dùng và ghi quyết định chung. Chọn **sẵn sàng paper trading** nếu ít nhất một setup đạt tiêu chí ngoài mẫu đã chốt và quy tắc rủi ro đã được diễn tập. Nếu chưa đạt, chọn **tiếp tục nghiên cứu** và ghi giả thuyết hoặc vấn đề dữ liệu cần xử lý.
- **Đầu ra** — Trading Plan v1.0, bộ tài liệu tái lập, bộ theo dõi paper trading và biên bản nghiệm thu.
