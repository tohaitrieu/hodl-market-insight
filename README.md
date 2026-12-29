# HODL.VN Market Insight

Dữ liệu thị trường HODL.VN ngay trong trợ lý AI: cổ phiếu Việt Nam (HOSE/HNX/UPCoM), VN-Index, vĩ mô Việt Nam và thế giới, khối ngoại và tự doanh, dòng tiền ETF Bitcoin/Ethereum/Solana/vàng, forex, crypto, hàng hoá và bài phân tích HODL.VN — mọi câu trả lời dẫn nguồn.

Repo gồm:

- **MCP server** `hodl` — `https://mcp.hodl.vn/mcp` (63 tool: dữ liệu thị trường, BCTC, vĩ mô, ETF, crypto, bài phân tích; watchlist, cảnh báo giá, danh mục, tích sản của chính tài khoản; đăng bài và ý tưởng lên Cộng đồng).
- **Connector chính chủ trên Claude** — https://claude.ai/directory/hodl-vn
- **Skill** `hodl-market-research` — dạy AI gọi tool đúng thứ tự, đọc đúng đơn vị, luôn dẫn nguồn.
- **Plugin Claude Code** `hodl` — gói sẵn cả hai.

Trang giới thiệu, danh sách tool và bảng hạn mức: **https://hodl.vn/ai**

## 1. Đăng nhập (OAuth) — không cần key

Claude.ai / Claude Desktop cài **connector chính chủ HODL.VN** trong danh bạ Claude; ChatGPT, Claude Code trỏ tới `https://mcp.hodl.vn/mcp`. Cả ba kết nối bằng **đăng nhập HODL.VN**: trình duyệt mở hodl.vn → đăng nhập bằng mã email → bấm Đồng ý. Gỡ kết nối bất cứ lúc nào tại **Tài khoản → Kết nối AI**: https://hodl.vn/tai-khoan/ket-noi-ai.

Client chưa hỗ trợ OAuth (Cursor, VS Code bản cũ, Gemini và AI web khác) dùng **API key** hoặc **URL kết nối riêng** có sẵn ở cùng trang. Mỗi tài khoản có 1 key (Free hoặc Loyalty).

## 2. Cài đặt

- **Claude.ai / Claude Desktop:** mở [HODL.VN trong danh bạ Claude](https://claude.ai/directory/hodl-vn), bấm Connect rồi đăng nhập HODL.VN. Không cần key hay URL.
- **Claude Code, ChatGPT, Cursor, VS Code, Gemini và client khác:** hướng dẫn từng bước, kèm cấu hình điền sẵn, ở trang [Kết nối AI](https://hodl.vn/tai-khoan/ket-noi-ai) (đăng nhập) và [hodl.vn/ai](https://hodl.vn/ai).

URL kết nối riêng chứa key: đừng chia sẻ. Lộ key thì xoay key mới ở cùng trang.

## 3. Hỏi thử

- "Giá FPT hôm nay và P/E so với ngành?"
- "Lạm phát Việt Nam và Mỹ 12 tháng gần đây?"
- "Dòng tiền ETF Bitcoin tuần này?"
- "EURUSD và vàng đang thế nào?"

## Free và Loyalty

| | Free | Loyalty |
|---|---|---|
| Lượt gọi | 100/ngày | 2.500/ngày |
| Nến lịch sử | D1 30, W1 12, H4 200 | 1.000 mọi khung |
| BCTC | 4 quý / 3 năm | 8 quý / 5 năm, bảng đầy đủ |
| Ảnh chụp kỹ thuật | — | Có |

Bảng đầy đủ, luôn cập nhật: https://hodl.vn/ai

---

## English

HODL.VN market data inside your AI assistant: Vietnamese stocks, VN-Index, Vietnamese and world macro, Bitcoin/Ethereum/Solana/gold ETF flows, forex, crypto, commodities and HODL.VN analysis — every answer cites its source.

1. Claude.ai / Claude Desktop: install the official **HODL.VN connector** from the Claude directory — https://claude.ai/directory/hodl-vn — and sign in with a HODL.VN account. Endpoint `https://mcp.hodl.vn/mcp` supports **OAuth 2.1** (issuer `https://hodl.vn`), so ChatGPT and Claude Code connect the same way — no key needed.
2. Claude Code, Cursor, VS Code, Gemini and other clients: step-by-step setup is on the [Connect AI page](https://hodl.vn/tai-khoan/ket-noi-ai) (sign in) and at [hodl.vn/ai](https://hodl.vn/ai). Clients without OAuth use a free API key or a personal connection URL from the same page.

63 tools: market data is read-only; with the signed-in user's request (and the client's confirmation prompt) tools can also add/edit/delete that user's own watchlists, price alerts, portfolio deals and accumulation plans, save HODL Lab scripts, publish posts, chart ideas and replies in the public HODL.VN community under that user's name, and create pending checkout orders whose payment happens on hodl.vn. Nothing changes other users' data.

## Disclaimer and disclosure

HODL.VN content is general market information that supports its training courses, for following the market and learning how to trade. It is not personal investment advice. HODL.VN is not paid to promote any security it covers and holds no positions in them.

Nội dung của HODL.VN là thông tin tham khảo chung, hỗ trợ các khoá học đào tạo để theo dõi thị trường và học cách giao dịch; không phải tư vấn đầu tư cá nhân. HODL.VN không nhận tiền để quảng bá mã nào và không nắm giữ mã nào được đề cập.

Privacy policy: https://hodl.vn/chinh-sach-rieng-tu

## License

MIT applies to the files in this repository only (plugin, skill, docs). It does **not** grant any rights to HODL.VN data returned by the MCP server, which is governed by HODL.VN's terms.
