# VPS Linux KVM NVMe tại châu Âu (Phần Lan và Đức): vị trí, giá và thanh toán

Khi lập trình viên hoặc nhóm vận hành từ Việt Nam tìm thuê máy chủ Linux KVM tại châu Âu, hai câu hỏi thực tế thường đặt ra trước khi đặt mua là độ trễ mạng từ Việt Nam sang châu Âu có phù hợp với dịch vụ hay không và đơn hàng đầu tiên có thanh toán thẳng mà không cần nạp số dư trước hay không. Tài liệu này tổng hợp các vị trí máy chủ thực tế của MOTSELL, bảng giá USD hiện hành, các phương thức thanh toán và điều kiện vận hành tự quản lý.

## Chỉ có Phần Lan và Đức, không có máy chủ tại Việt Nam hay Đông Nam Á

MOTSELL vận hành máy chủ duy nhất tại ba địa điểm Hetzner ở châu Âu: Nuremberg (`nbg1`) và Falkenstein (`fsn1`) tại Đức, cùng Helsinki (`hel1`) tại Phần Lan. Không có nút máy chủ nào đặt tại Việt Nam hay khu vực Đông Nam Á.

Kết nối từ Hà Nội hoặc TP. Hồ Chí Minh sang châu Âu đi qua các tuyến cáp quốc tế đường dài nên độ trễ vòng (round-trip) cao hơn đáng kể so với máy chủ đặt trong nước hoặc Singapore. Vì vậy, hạ tầng này không dành cho tác vụ đòi hỏi phản hồi dưới 50 ms tới người dùng cuối tại Việt Nam, mà phù hợp hơn cho Telegram bot chạy liên tục, worker Python, tác vụ nền, dịch vụ Docker Compose giao tiếp với API châu Âu hoặc ứng dụng phục vụ người dùng tại EU. Bạn có thể đo trực tiếp tuyến mạng từ kết nối hiện tại trên trình duyệt tại hai trang sau:

- [Kiểm tra định tuyến tới Phần Lan (`hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave28_20261231&utm_content=vi_kvm_nvme#route-check)
- [Kiểm tra định tuyến tới Đức (`nbg1` và `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave28_20261231&utm_content=vi_kvm_nvme#route-check)

Công cụ đo trên trình duyệt gửi truy vấn tới các máy chủ thử nghiệm công khai thuộc vùng Hetzner (`hel1`, `nbg1`, `fsn1`). Kết quả giúp hình dung đường truyền phổ biến từ nhà mạng của bạn tới từng vùng, nhưng không bảo đảm con số mili-giây chính xác trên máy chủ vật lý riêng lẻ được cấp phát sau khi đặt hàng. Danh sách vị trí đầy đủ nằm tại [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave28_20261231&utm_content=vi_kvm_nvme).

## Cấu hình KVM NVMe và giá USD công khai

Cả ba gói đều dùng ảo hóa Linux KVM trên ổ cứng NVMe SSD, nhân vCPU dùng chung và đường truyền 10 Gbit/s dùng chung không cam kết băng thông tối thiểu. Đây là máy chủ thuần CPU không có GPU, kèm cấp phát địa chỉ IPv4 và IPv6 tùy theo dải địa chỉ khả dụng tại khu vực. Mức giá USD trong [danh mục công khai](https://motsell.com/catalog.json) áp dụng cho các chu kỳ 1, 3, 6 và 12 tháng:

| Gói dịch vụ | vCPU | RAM | NVMe SSD | 1 tháng | 3 tháng | 6 tháng | 12 tháng |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Mức 2 CPU, 4 GB RAM và 40 GB NVMe đáp ứng tốt các cụm Docker Compose gọn nhẹ kèm PostgreSQL, dịch vụ Django hoặc FastAPI, Telegram bot và máy chủ Minecraft Java riêng tư. Mức 4 CPU, 8 GB RAM và 80 GB NVMe cho thêm dư địa lưu bản sao lưu cơ sở dữ liệu cục bộ, bộ nhớ đệm build và nhiều container song song. Mức 8 CPU, 16 GB RAM và 160 GB NVMe hướng tới cơ sở dữ liệu lớn hơn hoặc nhiều tiến trình xử lý đồng thời.

## Đơn đầu tiên không cần nạp trước và 16 phương thức thanh toán

Trong cấu hình danh mục hiện tại, trường `requiresMotsellBalanceBeforeFirstOrder` có giá trị `false`, nên người mua không cần nạp tiền trước vào tài khoản MOTSELL cho đơn hàng đầu tiên. Việc thanh toán diễn ra trực tiếp qua cổng Digiseller (`id_d=2988381`), hiện liệt kê 16 phương thức đang hoạt động:

- Thẻ và kênh thanh toán nội địa: thẻ ngân hàng (`Card` qua `BNK` và `CL1`), Alipay (`PSN`), PIX (`PSC`), PhonePe UPI (`FPY`), SberPay (`SMS`), Faster Payments System (`ATM`), Gift Card (`GCT`)
- Tiền mã hóa và ví điện tử: Binance Pay (`CCR`), USDT (`TRC`), Bitcoin (`BTC`), Litecoin (`LTC`), Ethereum (`GMH`), WebMoney (`WMT`), PAYMER (`PPZ`), Digiseller (`PRZ`)

Các lựa chọn áp dụng cho quốc gia và đơn vị tiền tệ của bạn cùng tổng số tiền cuối cùng sẽ hiển thị trên màn hình thanh toán trước khi xác nhận. Tài liệu này không giả định tỷ giá hay phí cố định nào trước; hãy kiểm tra lại con số cuối cùng ngay trên bước thanh toán.

## Hàng đợi cấp phát và trách nhiệm tự quản trị

Trước khi đặt mua, nên lưu ý hai quy tắc vận hành từ trang [tổng quan VPS](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave28_20261231&utm_content=vi_kvm_nvme) và [câu hỏi thường gặp](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave28_20261231&utm_content=vi_kvm_nvme):

1. Máy chủ ở dạng tự quản trị (self-managed): bạn tự chịu trách nhiệm về hệ điều hành, bản vá bảo mật, tường lửa, bản ghi DNS, chứng chỉ TLS và sao lưu dữ liệu.
2. Khi sức chứa tại khu vực đã chọn tạm thời hết chỗ, đơn hàng sẽ vào hàng đợi cấp phát. Thời hạn thuê đã trả chỉ bắt đầu tính từ thời điểm máy chủ được bàn giao thực tế.

## Chuẩn bị Docker Compose, Python và Minecraft trước khi chuyển

Để kiểm soát dung lượng ổ đĩa 40 GB hoặc 80 GB và hạn chế lỗi khi chuyển máy chủ:

- Công cụ `@motsell/compose-check@0.2.1` (Node.js >= 22, không phụ thuộc gói ngoài, [kho GitHub](https://github.com/motsell/compose-check)) cho phép so sánh cục bộ hai tệp Compose trước khi khởi chạy trên máy chủ mới. Công cụ trả về mã thoát `1` chỉ khi phát hiện thay đổi ở mức `'important'` (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), mã `0` với cảnh báo `'review'` (`IMAGE_CHANGED`, `PORTS_CHANGED`) và mã `2` khi lỗi đầu vào; công cụ không kiểm tra chính sách `restart` và không thay thế trình quét lỗ hổng bảo mật. Hướng dẫn tính dung lượng đĩa nằm tại trang [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave28_20261231&utm_content=vi_kvm_nvme#migration-disk-fit), ghi chú [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) và trang [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave28_20261231&utm_content=vi_kvm_nvme).
- Với ứng dụng Python và Telegram bot, có hướng dẫn chi tiết tại [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave28_20261231&utm_content=vi_kvm_nvme#order) và [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave28_20261231&utm_content=vi_kvm_nvme).
- Thông số cho máy chủ trò chơi Java đặt tại châu Âu được liệt kê trên trang [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave28_20261231&utm_content=vi_kvm_nvme#order). Đây là dịch vụ VPS độc lập do MOTSELL cung cấp, không phải dịch vụ Minecraft chính thức, không được Mojang hoặc Microsoft phê duyệt hay liên kết.

Mọi thắc mắc về tình trạng chỗ trống hoặc đơn hàng đang chờ xử lý xin gửi về [support@motsell.com](mailto:support@motsell.com); tuyệt đối không gửi kèm mật khẩu, mã truy cập hay khóa riêng tư.
