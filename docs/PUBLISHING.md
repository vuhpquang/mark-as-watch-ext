# Nội dung cho trang store: Mark as Watched for YouTube

Chỉ gồm phần riêng của extension này. Các bước upload, tạo API key và script publish nằm trong repo
quản lý chung (`extension-hub`, private).

## Store listing

Screenshot nên chụp: menu ⋮ có mục "Mark as watched", và nút dưới video.

Mô tả gợi ý:

> Adds "Mark as watched" to YouTube's ⋮ video menu and a button under the player. One click records
> the video in your YouTube watch history as fully watched. No data is collected; the extension only
> talks to youtube.com using your existing YouTube session.

Category: *Photos, Music & Videos* (Firefox), *Entertainment* hoặc *Tools* (Chrome).

## Firefox: Notes to reviewer

> The content script runs in the page's MAIN world on www.youtube.com only. When the user clicks
> "Mark as watched", it reads the video's player response (from the open player or the
> server-rendered /watch page) and sends YouTube's own playback/watchtime stats pings to
> www.youtube.com so the video shows as fully watched in the user's history. No data is sent
> anywhere else, nothing is collected or stored, and no remote code is loaded.

- ID cố định trên AMO: `mark-as-watched@quangvu`. **Không được đổi.**
- `strict_min_version` 140.0 (Android 142.0) là do `data_collection_permissions`; `world: "MAIN"` chỉ cần Firefox 128.

## Chrome: tab Privacy

- **Single purpose**: "Lets the user mark a YouTube video as watched in their own YouTube watch history."
- **Permission justification**: extension không xin quyền `permissions` nào. Quyền truy cập host đến từ `content_scripts.matches` (`https://www.youtube.com/*`). Ghi giải thích:
  "Content script is needed on youtube.com to add the menu item / button and to send the watch-history request with the user's own YouTube session."
- **Are you using remote code?**: **No**. Mọi JavaScript đều nằm trong gói, không tải hay `eval` code từ bên ngoài.
- **Data usage**: không tick loại dữ liệu nào, rồi tick cả 3 ô cam kết (không bán dữ liệu, không dùng cho mục đích khác, không dùng để xét tín dụng).
- **Privacy policy URL**: không bắt buộc vì extension không thu thập dữ liệu. Nếu được hỏi, có thể trỏ tới README trên GitHub.

## Rủi ro bị từ chối khi review

Extension gửi các tín hiệu watchtime "giả" (khai là đã xem từ 0 đến hết video) tới YouTube. Reviewer
có thể hiểu nhầm đây là công cụ **tăng lượt xem ảo**, vi phạm chính sách *spam / manipulation* của
Chrome Web Store và điều khoản của YouTube. Để giảm rủi ro:

- Ghi rõ trong mô tả và trong ghi chú cho reviewer: extension chỉ tác động tới **lịch sử xem của
  chính người dùng**, chỉ chạy khi người dùng bấm, mỗi lần một video, không tự động, không chạy hàng loạt.
- Không quảng cáo theo kiểu "tăng view".
- Nếu chỉ dùng cá nhân thì kênh **unlisted** trên AMO (ký tự động) hoặc **Load unpacked** trên Chrome
  là đơn giản nhất, không phải chờ review.
