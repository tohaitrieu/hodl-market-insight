# Cẩm nang 63 tool của MCP server hodl

Danh sách luôn cập nhật: https://hodl.vn/ai. Mỗi kết quả gồm dữ liệu, nguồn (tên, câu ghi nguồn, link, thời điểm) và câu miễn trừ. Tham số của từng tool xem trong mô tả mà máy chủ gửi kèm.
Gói: **Free** (mọi tài khoản) · **Beginner** · **Loyalty**. Tool ghi (thêm / sửa / xoá / tạo đơn) chỉ chạm tài khoản của chính người dùng.

**Quy tắc với tool ghi:** chỉ gọi khi người dùng yêu cầu rõ; nhắc lại điều sắp làm (mã, số lượng, giá, điều kiện) trước khi gọi tool sửa / xoá / tạo đơn — client sẽ hỏi xác nhận, đừng gọi lặp khi bị từ chối. Không tự ý tạo cảnh báo, nhập lệnh hay tạo đơn mua.

## Dữ liệu thị trường (chỉ đọc)

| Tool | Gói | Dùng khi |
|---|---|---|
| `search_instruments` | Free | Chưa chắc mã |
| `get_quote` | Free | Giá hiện tại |
| `get_market_overview` | Free | Toàn cảnh thị trường |
| `get_price_history` | Free | Nến OHLCV |
| `get_financials` | Free | BCTC cổ phiếu VN |
| `get_technical_snapshot` | **Loyalty** | Chỉ báo kỹ thuật |
| `search_articles` | Free | Bài phân tích, bài học |
| `get_macro_indicators` | Free | Tìm chỉ số vĩ mô |
| `get_macro_series` | Free | Chuỗi số một chỉ số |
| `get_etf_flows` | Free | Dòng tiền ETF |
| `get_investor_flows` | Free | Khối ngoại / tự doanh cổ phiếu VN |
| `get_seasonality` | Free | Mùa vụ giá — % theo tháng nhiều năm |

## Cổ phiếu Việt Nam — lọc, so sánh, sự kiện (chỉ đọc)

| Tool | Gói | Dùng khi |
|---|---|---|
| `screen_stocks` | Free (lọc LNST: Loyalty) | Lọc cổ phiếu theo tiêu chí |
| `get_peers` | Free | Đặt một mã cạnh các mã cùng ngành |
| `get_sector_overview` | Free | Ngành nào tăng mạnh, rẻ nhất |
| `get_corporate_events` | Free | Cổ tức, phát hành, ĐHCĐ, giao dịch nội bộ, niêm yết |
| `get_earnings_results` | Free | Mùa báo cáo: ai đã công bố, lãi tăng / giảm |
| `get_price_patterns` | **Loyalty** | Mô hình giá quét sau mỗi phiên |
| `get_top_shareholders` | Free | Người / tổ chức giàu nhất sàn |

## Crypto (chỉ đọc)

| Tool | Gói | Dùng khi |
|---|---|---|
| `get_crypto_market` | Free | Toàn cảnh crypto: vốn hoá, tỷ trọng BTC/ETH, stablecoin, Sợ hãi & Tham lam, bảng xếp hạng |
| `get_crypto_coin` | Free | Hồ sơ một đồng: giá, hạng, vốn hoá, FDV, cung, đỉnh / đáy lịch sử, OI, link dự án |
| `get_crypto_coin_insights` | **Loyalty** | Dòng tiền theo cỡ lệnh, margin long/short, lịch mở khoá token, địa chỉ hợp đồng |
| `get_crypto_open_interest` | **Loyalty** | Chuỗi hợp đồng mở (USD và số đồng) |

## Bài viết và mua hàng

| Tool | Gói | Dùng khi |
|---|---|---|
| `read_article` | Free | Đọc toàn văn bài HODL.VN người dùng có quyền đọc (chưa có quyền → phần xem trước) |
| `list_membership_plans` | Free | Gói thành viên đang bán: giá, thời hạn |
| `create_membership_order` | Free · ghi | Tạo đơn chờ một gói, trả link thanh toán QR trên hodl.vn |
| `buy_article` | Free · ghi | Tạo đơn mua lẻ một bài trả phí, trả link thanh toán QR |
| `get_order_status` | Free | Đơn đã thanh toán chưa |

Tool tạo đơn chỉ tạo đơn **chờ** và trả link; người dùng tự thanh toán trên hodl.vn. Không bao giờ nói đơn đã thanh toán khi chưa kiểm `get_order_status`.

## Watchlist của người dùng

| Tool | Gói | Dùng khi |
|---|---|---|
| `list_watchlists` | Free | Các watchlist: tên, id, số mã |
| `get_watchlist` | Free | Mã trong một watchlist kèm giá, %, RSI14 |
| `add_watchlist_symbol` | Free · ghi | Thêm mã (chỉ khi được yêu cầu) |
| `remove_watchlist_symbol` | Free · ghi | Bỏ mã (client hỏi xác nhận) |

## Cảnh báo giá của người dùng

| Tool | Gói | Dùng khi |
|---|---|---|
| `list_price_alerts` | Free | Cảnh báo đang có, số đang bật so với hạn mức |
| `get_price_alert_log` | Free | Các lần cảnh báo đã bắn, giá trị lúc bắn |
| `create_price_alert` | Free · ghi | Tạo cảnh báo nhiều điều kiện: giá, khối lượng, RSI, MACD, EMA, SMA, Bollinger |
| `update_price_alert` | Free · ghi | Sửa điều kiện / khung / tần suất / hạn / lời nhắn (không đổi mã) |
| `pause_price_alert` / `resume_price_alert` | Free · ghi | Tạm dừng / bật lại (bật lại cần còn chỗ trong hạn mức) |
| `delete_price_alert` | Free · ghi | Xoá hẳn (lịch sử bắn vẫn giữ) |

## Danh mục và tích sản

| Tool | Gói | Dùng khi |
|---|---|---|
| `get_my_portfolio` | Beginner | Danh mục người dùng theo Ngắn hạn / Dài hạn / Tích sản: đang giữ, giá vốn, lãi tạm tính, lệnh chờ |
| `list_my_symbol_deals` | Beginner | Mọi lệnh khớp / chờ ở một mã |
| `add_portfolio_deals` | Beginner · ghi | Nhập 1–50 lệnh (mua, bán, cổ tức, lệnh chờ), trọn gói |
| `update_portfolio_deal` | Beginner · ghi | Sửa giá, KL, ngày, kỳ hạn, cắt lỗ / chốt lời, trạng thái đã khớp hoặc đã huỷ |
| `delete_portfolio_deal` | Beginner · ghi | Xoá hẳn một lệnh |
| `get_system_portfolio` | **Loyalty** | Danh mục mẫu để học và theo dõi thị trường: rổ mã, từng lô kèm mức cắt lỗ / chốt lời. HODL.VN không nắm giữ các mã này |
| `get_system_portfolio_performance` | **Loyalty** | Hiệu suất của danh mục mẫu theo tháng / quý / năm |
| `simulate_accumulation` | Free (1 mã; Beginner+ ≤ 10 mã) | Mô phỏng mua định kỳ trên giá quá khứ: vốn, giá trị, lãi, lợi suất năm |
| `list_accumulation_plans` | Beginner | Kế hoạch tích sản đã lưu |
| `create_accumulation_plan` | Beginner · ghi | Lưu kế hoạch để app nhắc mỗi kỳ |
| `update_accumulation_plan` | Beginner · ghi | Sửa hoặc tạm dừng kế hoạch; danh sách mã mới thay thế toàn bộ danh sách cũ |
| `delete_accumulation_plan` | Beginner · ghi | Xoá kế hoạch (lệnh đã ghi giữ nguyên) |

## Cộng đồng (hodl.vn/ideas)

Bài, ý tưởng và trả lời **hiện công khai ngay** dưới tên người dùng: đưa nguyên văn cho họ đọc, chờ đồng ý rồi mới gọi. Hạn mức ngày: 10 bài, 100 trả lời, 30 ảnh.

| Tool | Gói | Dùng khi |
|---|---|---|
| `create_community_idea` | Free · ghi | Đăng nhận định về một mã kèm biểu đồ sống |
| `create_community_post` | Free · ghi | Đăng bài thường |
| `reply_community_post` | Free · ghi | Trả lời bài hoặc bình luận |
| `list_community_posts`, `get_community_post`, `list_community_topics` | Free | Đọc dòng bài, một bài kèm trả lời, tìm cộng đồng theo tên |
| `create_image_upload_link` | Free · ghi | Lấy phiếu tải ảnh một lần cho bài |
| `update_community_post`, `publish_community_post`, `delete_community_post` | Free · ghi | Sửa, hiện lại bài đang ẩn, xoá bài của chính người dùng (trong thời hạn cho phép) |

## HODL Lab (chỉ báo và chiến lược tự viết)

| Tool | Gói | Dùng khi |
|---|---|---|
| `write_lab_script` | Free | Lấy luật viết, hàm có sẵn và ví dụ gần nhất trước khi viết chỉ báo / chiến lược / danh mục |
| `save_lab_script` | Beginner · ghi | Lưu script vừa viết vào thư viện HODL Lab riêng của người dùng, trả link mở và bấm Chạy |

Luôn gọi `write_lab_script` trước rồi mới viết code; không tự bịa hàm của HODL Lab.

## Hạn mức theo gói

| Hạng mục | Free | Loyalty |
|---|---|---|
| Lượt gọi | 10/phút, 100/ngày | 60/phút, 2.500/ngày |
| Nến lịch sử | D1 30, W1 12, H4 200 | 1.000 mọi khung |
| BCTC | 4 quý / 3 năm, chỉ tiêu chính | 8 quý / 5 năm, bảng đầy đủ |
| Kỳ vĩ mô | 12 | 240 |
| Kỳ ETF | 30 | 365 |
| Kỳ khối ngoại / tự doanh | 30 | 250 |
| Số năm mùa vụ giá | 5 | 20 |
| Ảnh chụp kỹ thuật | — | Có |

Bảng cập nhật mới nhất: https://hodl.vn/ai. Claude kết nối bằng connector chính chủ (đăng nhập HODL.VN, không key); client không hỗ trợ OAuth dùng 1 API key mỗi tài khoản (Free lẫn Loyalty).

## Mẹo

- Gộp câu hỏi: một `get_quote` đã có P/E, P/B, ROE — không cần gọi `get_financials` chỉ để lấy các số này.
- Gói Free muốn RSI/EMA: lấy `get_price_history` (D1, 30 nến) rồi tự tính, nói rõ số nến dùng.
- Vĩ mô so sánh nhiều nước: `get_macro_indicators` cho nhóm G7, rồi gọi `get_macro_series` cho từng slug.
- Đơn vị BCTC là tỷ đồng; ETF là triệu USD; vĩ mô xem đơn vị của từng chỉ số. Giá trong danh mục, cảnh báo và ý tưởng cổ phiếu là đồng.
