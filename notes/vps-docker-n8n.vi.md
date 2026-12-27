# Di chuyển n8n 3.4.2, PostgreSQL và Docker Compose sang Linux VPS tại châu Âu

Khi chuyển một hệ thống n8n tự vận hành hoặc ngăn xếp Docker Compose với PostgreSQL sang máy chủ mới, lỗi thường xuất hiện ở ba điểm: đổi tên thư mục làm Compose sinh tiền tố volume khác, thiếu khóa `N8N_ENCRYPTION_KEY` khi khôi phục thông tin xác thực, hoặc hạ cấp n8n 3.x bằng cách chỉ đổi thẻ image.

Tài liệu này tổng hợp các bước kiểm tra kỹ thuật trước khi chuyển đổi và thông số thực tế của máy chủ ảo KVM Linux tự quản trị từ MOTSELL tại Đức và Phần Lan.

## Ba điểm kỹ thuật cần kiểm tra trước khi chuyển máy chủ

### 1. Lệch tiền tố volume và `external: true` trong Docker Compose

Nếu tệp `compose.yaml` không khai báo tường minh `name:` hoặc cờ `--project-name`, Docker Compose lấy tên thư mục cha làm tên dự án và ghép vào trước tên volume. Trong [bài kiểm tra tên dự án có thể tái lập](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md), cùng một tệp cấu hình khi chuẩn hóa ở thư mục `original-workspace` và `new-workspace` đã đổi tên volume PostgreSQL từ `original-workspace_pgdata` thành `new-workspace_pgdata`. Trên VPS mới, PostgreSQL sẽ khởi động với cơ sở dữ liệu trống.

Ngược lại, khai báo `name:` cố định hoặc `external: true` trên cùng một máy chủ Docker sẽ tắt tiền tố theo dự án, khiến hai môi trường có thể trỏ vào cùng một vùng lưu trữ.

Trước khi khởi chạy container trên máy chủ mới, hãy xuất cấu hình JSON đã chuẩn hóa của nguồn và đích ngay trên máy cục bộ (không đưa các tệp này lên Git hay nhật ký CI vì `docker compose config` sẽ giải nén biến môi trường chứa mật khẩu):

```sh
docker compose config --format json > source.json
```

So sánh hai tệp cục bộ mà không gửi dữ liệu ra ngoài bằng [công cụ kiểm tra ngoại tuyến trên trình duyệt](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=vi_docker_n8n) hoặc CLI `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Công cụ đối chiếu sự thay đổi tên vật lý của volume và mạng, đường dẫn bind mount, image và cổng công khai. Tên khớp nhau không đồng nghĩa dữ liệu đã được sao chép: bạn có thể thực hành kịch bản volume trống và khôi phục độc lập trên máy ảo Linux dùng một lần tại [kho thực hành khôi phục PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 2. Khóa mã hóa, PostgreSQL và dữ liệu ứng dụng n8n 3.4.2

Xuất quy trình làm việc dạng JSON không sao lưu toàn bộ phiên bản n8n. Khi di chuyển, cần giữ đồng bộ bốn thành phần:

1. Tệp `.env` riêng tư chứa giá trị `N8N_ENCRYPTION_KEY` ban đầu, bắt buộc để giải mã thông tin đăng nhập lưu trong PostgreSQL.
2. Bản sao lưu logic PostgreSQL định dạng custom (`pg_dump -Fc`) tương thích phiên bản chính ([bộ khởi tạo Compose của MOTSELL](https://github.com/motsell/n8n-compose-starter) dùng `postgres:17-alpine`).
3. Volume ứng dụng `n8n_data` gắn tại `/home/node/.n8n`.
4. Cấu hình Caddy cùng các volume chứng chỉ nếu giữ nguyên tên miền.

Trong thử nghiệm công khai ngày 2 tháng 12 năm 2026 với n8n 3.4.2, PostgreSQL 17.12 và Caddy 2.11.9 ([nhật ký kiểm tra](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)), Docker có thể tự chép tệp từ image vào volume trống ngay lúc tạo container, làm kịch bản khôi phục dừng lại vì volume không còn trống. Khi khôi phục sang dự án mới, hãy tránh khởi tạo tự động trước bước giải nén và không xóa volume đang chạy để vượt qua kiểm tra.

Việc nâng cấp từ n8n 2.x lên 3.4.2 làm thay đổi lược đồ cơ sở dữ liệu. Quay về 2.x đòi hỏi khôi phục bản sao lưu trước khi nâng cấp sang các volume tách biệt chứ không chỉ đổi thẻ image. Các hệ thống cài qua `npm` hoặc `npx` cần chuyển sang Docker trước bản 3.x, và hỗ trợ cho n8n 1.x kết thúc vào ngày 31 tháng 12 năm 2026.

### 3. Tính toán dung lượng đĩa khi chuyển dữ liệu

Trong lúc khôi phục, hệ điều hành, Docker image, tệp dump nén, cơ sở dữ liệu PostgreSQL sau giải nén (kèm chỉ mục), tệp WAL và vùng đệm tạm cùng nằm trên một phân vùng đĩa. Hãy xem [hướng dẫn VPS cho n8n (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=vi_docker_n8n) và cộng dồn dung lượng tại [bảng tính dung lượng đĩa cho Docker (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=vi_docker_n8n#migration-disk-fit).

## Gói KVM Linux VPS tại Đức và Phần Lan (USD)

MOTSELL cung cấp KVM Linux VPS tự quản trị sử dụng ổ cứng NVMe SSD cục bộ tại [Đức (Nuremberg `nbg1`, Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=vi_docker_n8n) và [Phần Lan (Helsinki `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=vi_docker_n8n). Sau khi bàn giao, bạn nhận được địa chỉ IPv4 (kèm IPv6 nếu trung tâm dữ liệu cấp phát) và quyền truy cập SSH `root`. Tài nguyên vCPU chia sẻ trên máy chủ vật lý và đường truyền dự phòng 10 Gbit/s dùng chung không cam kết băng thông riêng cho từng VPS.

| Gói | Cấu hình | 1 tháng | 3 tháng | 6 tháng | 12 tháng |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Giá niêm yết tính bằng đô la Mỹ (USD). Mức 4 GB RAM phù hợp cho các luồng tự động hóa nhỏ; nếu chạy đồng thời bản dựng, trình duyệt headless hoặc dữ liệu JSON lớn cùng PostgreSQL, hãy cân nhắc gói 8 GB hoặc 16 GB RAM. Các gói chỉ gồm CPU và không có GPU.

[VPS cho Docker và PostgreSQL (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=vi_docker_n8n#order) · [Gói VPS cho n8n (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=vi_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=vi_docker_n8n#order) · [Đánh giá chuyển bot Telegram (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=vi_docker_n8n)

Để tích hợp tự động và tra cứu cấu hình từ công cụ dòng lệnh, bạn có thể xem [máy chủ VPS Catalog MCP (MIT)](https://github.com/motsell/vps-catalog-mcp) (trên [TensorBlock MCP Index](https://tensorblock.co/mcp/servers/github-motsell-vps-catalog-mcp-7d5e11f6)) và [Go SDK trên pkg.go.dev](https://pkg.go.dev/github.com/motsell/partner-go-sdk).

## Thanh toán, hàng đợi tài nguyên và vận hành

Với đơn hàng đầu tiên, bạn không cần tạo tài khoản MOTSELL hay nạp số dư trước. Sau khi thanh toán hoàn tất, liên kết đăng nhập cổng quản trị sẽ được gửi qua email để bạn chọn vị trí khả dụng ([danh sách trung tâm dữ liệu](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=vi_docker_n8n)) và bản cài Linux (bao gồm Ubuntu 24.04 cài sẵn Docker CE và Compose trong mục Applications nếu khả dụng).

Cổng thanh toán sử dụng Digiseller. Danh sách API hiện tại của sản phẩm (`id_d=2988381`, `v=2`) hiển thị thẻ ngân hàng (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, thẻ quà tặng và `Digiseller`. Khả năng hỗ trợ theo quốc gia hoặc tài khoản thanh toán, loại tiền tệ và tổng tiền cuối cùng được hiển thị trực tiếp trên trang thanh toán trước khi xác nhận; không có phương thức nội địa hay tiền tệ nào được đảm bảo trước.

Lưu ý ba điều kiện thực tế trước khi đặt máy chủ:

- Nếu dung lượng tại cụm máy chủ đã chọn tạm thời hạn chế, đơn hàng có thể vào hàng đợi. Thời hạn thuê bắt đầu tính từ lúc máy chủ được bàn giao.
- VPS thuộc diện tự quản trị: cập nhật hệ điều hành, nâng cấp n8n, DNS và sao lưu ngoài máy chủ thuộc trách nhiệm của người thuê.
- Máy chủ đặt tại Đức và Phần Lan; nếu người dùng chính của bạn ở Việt Nam hoặc châu Á, hãy đo độ trễ mạng thực tế trước khi chọn vị trí. Mọi câu hỏi về thanh toán hoặc hóa đơn trước khi đặt hàng xin gửi về `support@motsell.com`.
