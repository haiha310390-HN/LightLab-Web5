# LightLAB Web

Bản chạy trên trình duyệt của LightLAB LITE V2.2 (cùng công thức chỉnh ảnh, icon và 16 preset).
Ảnh được xử lý ngay trên máy bạn, không tải lên server nào.

## Đưa lên GitHub Pages
1. Tạo repo mới trên GitHub, upload **toàn bộ nội dung** thư mục này (gồm `index.html`, `manifest.webmanifest`, `assets/`, `presets/`, `.nojekyll`).
2. Vào **Settings → Pages**, mục *Build and deployment*: Source = *Deploy from a branch*, Branch = `main`, thư mục `/ (root)` → Save.
3. Sau khoảng 1 phút, mở `https://<tên-github>.github.io/<tên-repo>/`.

## Cách dùng
- Dải icon ở dưới vuốt ngang; chạm icon nào thì thanh kéo của mục đó hiện ra phía trên.
- Chạm biểu tượng đầu tiên (hoặc chạm vào ảnh) để mở ảnh. Giữ ngón tay trên ảnh để xem ảnh gốc.
- Nhấn đúp vào tên thanh kéo để đưa về mặc định. Dấu chấm dưới icon = mục đã chỉnh.
- Lưu ảnh: `<tên gốc>_LL.jpg`, cạnh dài tối đa 4096 px.

## Video
- Chạm biểu tượng đầu tiên rồi chọn một video (mp4, mov, webm…). Thanh phát ▶ / tua nằm ngay trên dải icon.
- Mọi thanh chỉnh và preset áp dụng lên từng khung hình theo thời gian thực. Giữ ngón tay trên hình để xem bản gốc.
- Lưu video: mục *Lưu ảnh* sẽ đổi thành *Lưu video*. App phát lại video từ đầu và ghi lại, nên mất bằng thời lượng video. Cạnh dài tối đa 720 px, xuất `.mp4` (Safari) hoặc `.webm` (Chrome/Firefox).

## Thêm preset từ LUT
App đọc LUT 3D dạng `.cube` (kích thước bất kỳ: 17³, 33³, 65³…) và dạng `.llt` của app. Chưa hỗ trợ LUT 1D, `.3dl`, ảnh Hald. Dùng LUT kiểu "look" cho ảnh/video thường; LUT chuyển đổi Log (S-Log, V-Log…) chỉ đúng với footage quay Log.
- **Trong app (lưu trên máy bạn):** mục Preset → ＋ Nhập LUT (chọn nhiều file một lúc) hoặc ＋ Nhập thư mục (trình duyệt máy tính). LUT nhập vào được lưu trong trình duyệt, không cần đưa lên GitHub. Nút ✕ xóa toàn bộ LUT đã nhập.
- **Đưa vào repo (dùng chung mọi máy):** chép file `.cube` / `.llt` vào thư mục `presets/`, rồi thêm tên file vào `presets/presets.json`. Tên có đuôi (`My_Look.cube`) dùng đúng file đó; tên không đuôi (`Portra_400`) hiểu là `.llt`. GitHub Pages không tự quét được thư mục nên phải khai báo tên trong `presets.json`.

## Ngôn ngữ
Chọn ở góc trên bên phải: Tiếng Việt, English, Français, 日本語, 한국어, 中文, ไทย, Deutsch, Русский (dùng bảng dịch của app). Mặc định theo ngôn ngữ trình duyệt.

## Chat với Gemini
Bấm **✦ Gemini** ở góc trên → bấm ⚙ → dán khóa API (lấy miễn phí tại https://aistudio.google.com/apikey).
- Khóa chỉ lưu trong trình duyệt của bạn (localStorage). **Đừng ghi khóa vào mã hay đẩy lên GitHub.**
- Mô hình mặc định `gemini-2.5-flash`, có thể đổi trong ⚙.
- Tùy chọn "Kèm ảnh hiện tại" gửi ảnh đang xem cùng các thông số đang chỉnh để Gemini gợi ý giá trị thanh kéo.
