# Open CRM

<!-- [2026-12-31 11:58 PM Johnny Chu - Chu Hoàng Anh] README-OWNER-FIRST — khuôn chung cho chủ doanh nghiệp (opensilk-growth docs/README-STANDARD.vi.md); phần kỹ thuật chuyển sang ARCHITECTURE.md -->

**Tiếng Việt** · [English](README.en.md)

_Hệ sinh thái giúp nhiều doanh nghiệp Việt Nam nhất có khả năng tự làm chủ công nghệ._

<!-- [2026-12-27 07:48 PM Johnny Chu - Chu Hoàng Anh] OWNER-LETTER — lời của chủ dự án đặt đầu README (chủ 2026-12-27): tự chủ mã nguồn, dữ liệu, công nghệ; cam kết hỗ trợ miễn phí 100% -->
> Mình phát triển bộ mã nguồn open-ketoan, open-cake, open-kiot và hàng chục ứng dụng khác với mong muốn doanh nghiệp có thể **hoàn toàn tự chủ mã nguồn, dữ liệu, công nghệ và sử dụng AI để tùy chỉnh phần mềm theo nhu cầu của mình.**
>
> Từ bán hàng, CRM, kho, hóa đơn điện tử đến kế toán, tất cả hướng tới vận hành tự động, liền mạch và xuyên suốt trên một lõi kế toán thống nhất.
>
> Nếu cửa hàng hoặc chuỗi bán lẻ nào muốn áp dụng, mình **CAM KẾT hỗ trợ miễn phí 100%** — từ tư vấn, cài đặt đến cập nhật, chỉnh sửa — cho tới khi hệ thống chạy ổn định và sử dụng được trong thực tế thì thôi.
>
> — **Johnny Chu (Chu Hoàng Anh)** · 📞 0931576886 · ✉️ [hoanganh.itm@gmail.com](mailto:hoanganh.itm@gmail.com)

**Plugin CRM mã nguồn mở trên WordPress cho đội bán hàng và chăm sóc khách qua Zalo: quy trình bán, giao việc, hạn xử lý, báo cáo và chiến dịch trên cùng hộp thư của cả đội.**

Open CRM chạy cùng [Zalo Brain](https://github.com/hoanganh8389/bizcity-twin-ai) trên website của bạn: Zalo Brain nhận và trả lời tin nhắn, Open CRM là phần việc của cả đội.

**[Xem Open CRM trên Bizcity.vn](https://bizcity.vn/san-pham/open-crm/)** · **[Bắt đầu sử dụng](#bắt-đầu-sử-dụng)**

> **Hiện trạng (31/12/2026):** đã có mã và giao diện bản build. Repo chưa có bộ kiểm tự động hay phiếu nghiệm thu. Mã nguồn giao diện React chưa công khai: repo có PHP và bản build. Muốn đưa vào dùng thật, liên hệ hỗ trợ trước.

## Khác gì một phần mềm CRM thông thường?

Nhiều đội đang chăm khách bằng Zalo cá nhân của từng người: khách nào ai giữ, hẹn gì, đã báo giá chưa đều nằm trong máy của nhân viên. Người nghỉ thì mất khách.

Open CRM đặt công việc của đội lên đúng cuộc trò chuyện Zalo Brain đã lưu trên website của bạn: chuyển giai đoạn, giao người, đặt hạn, xem báo cáo. Dữ liệu nằm trong cơ sở dữ liệu WordPress của bạn; mã PHP theo GPL-2.0-or-later.

## Chọn cách sử dụng

| Cách | Bạn được gì | Trạng thái |
|---|---|---|
| **Open CRM + Zalo Brain** | Hộp thư đội, quy trình bán, giao việc, SLA, báo cáo, chiến dịch, khách B2B, hoá đơn, chăm sóc sau bán | Đã có mã; chưa nghiệm thu |
| **Chỉ Open CRM** | Kích hoạt và tạo sẵn bảng dữ liệu | **Chưa dùng được để làm việc:** hộp thư, đội và nhận tin Zalo cần Zalo Brain |
| **Nối Open Kế Toán, sàn bán hàng, vận chuyển, ngân hàng** | Khai kết nối trong màn Kết nối mở rộng | Đã có khai báo; đường kiểm chưa chạy thử với khoá thật |

Bản web song song, chạy riêng và không dùng chung cơ sở dữ liệu: [Open Cake](https://github.com/hoanganh8389/open-cake).

## Bắt đầu sử dụng

Cần WordPress 6.0+, PHP 7.4+. Cài [Zalo Brain](https://github.com/hoanganh8389/bizcity-twin-ai) trước, rồi trong thư mục gốc WordPress:

```bash
git clone https://github.com/hoanganh8389/open-crm.git wp-content/plugins/bizcity-twin-crm
```

Tên thư mục phải là `bizcity-twin-crm`. Vào **Plugins**, kích hoạt **Open CRM** cho từng website (không kích hoạt toàn mạng), rồi mở `/crm/`. Tắt plugin không xoá dữ liệu.

## Tính năng và tiến độ

- **Đội và công việc:** quy trình bán (pipeline), giao việc và chuyển người, bảng việc, hạn xử lý (SLA), lịch.
- **Khách và doanh số:** khách B2B, hoá đơn, thu thập khách tiềm năng, chiến dịch và gửi tin hàng loạt, email tự động, in ấn quảng cáo, điều phối dịch vụ.
- **Theo dõi:** báo cáo, mức dùng AI.

Đây là danh sách phần đã có mã trong repo, chưa phải danh sách đã nghiệm thu. Việc còn nợ: [NO-CHUAN-NEN.md](NO-CHUAN-NEN.md).

## Tìm hiểu thêm và tham gia

- [Kiến trúc và cách nạp](ARCHITECTURE.md) · [Canon xuyên app](CANON-SPINE.md) · [AGENTS.md](AGENTS.md)
- [Open Kiot](https://github.com/hoanganh8389/open-kiot) · [Open Kế Toán](https://github.com/hoanganh8389/open-ketoan) · [Open Backend](https://github.com/hoanganh8389/open-backend)
- Góp ý, báo lỗi: [Issues](https://github.com/hoanganh8389/open-crm/issues)
- Giấy phép GPL-2.0-or-later, không phí bản quyền. 1API của Zalo Hub và dịch vụ theo liên hệ tính phí.
