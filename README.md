# Làm bánh kem tặng bạn

Một trang web nhỏ để tự làm một chiếc bánh kem rồi gửi tặng bằng một đường link.

- **Người làm bánh:** xếp cốt và nhân từng lớp (8 loại cốt, 11 loại nhân), chọn kem phủ và màu kem, trang trí (trái cây, socola chảy, viền kem, nến, chữ trên mặt bánh), chọn đế và đồ uống, viết thiệp. Có 7 mẫu dựng sẵn, trong đó có Tiramisu.
- **Người nhận:** mở thiệp gập, cắt bánh từng miếng để thấy các lớp bên trong, thổi nến, nghe hát chúc mừng, uống từng ngụm, và xem công thức đầy đủ của đúng chiếc bánh đó (tính cho khuôn tròn 18 cm).

Toàn bộ trang nằm trong một file `index.html`, không cần máy chủ hay cơ sở dữ liệu.

## Đưa lên GitHub Pages (không cần cài gì)

1. Vào https://github.com/new, đặt tên repo (ví dụ `banh-kem`), chọn **Public**, bấm **Create repository**.
2. Trong repo mới, bấm **uploading an existing file**, kéo thả `index.html` và `README.md` vào, rồi bấm **Commit changes**.
3. Vào **Settings → Pages**. Ở mục **Build and deployment**, chọn **Source: Deploy from a branch**, **Branch: main**, thư mục **/(root)**, rồi bấm **Save**.
4. Đợi 1–2 phút, trang sẽ chạy ở:
   `https://<tên-tài-khoản>.github.io/banh-kem/`

## Hoặc dùng git

Mở terminal trong thư mục này rồi chạy lần lượt:

```powershell
git init
git add index.html README.md
git commit -m "Trang làm bánh kem tặng bạn"
git branch -M main
git remote add origin https://github.com/<tên-tài-khoản>/banh-kem.git
git push -u origin main
```

Sau đó bật GitHub Pages như bước 3 ở trên.

## Link tặng bánh hoạt động thế nào

Khi bấm **Gói bánh, tạo link**, toàn bộ chiếc bánh (các lớp, kem, trang trí, tên người nhận, lời chúc) được mã hoá vào phần đuôi của đường link, dạng `#banh-…`. Bấm **Chép link** rồi gửi link đó cho người nhận.

- Không có dữ liệu nào được lưu trên máy chủ: ai có link là xem được chiếc bánh trong link đó.
- Lời chúc nằm ngay trong link, nên đừng viết thông tin riêng tư vào thiệp.
- Bản nháp đang làm được lưu trong trình duyệt của chính người làm (localStorage).

## Sửa nội dung

Mọi dữ liệu nằm ở đầu thẻ `<script>` trong `index.html`:

| Mảng | Nội dung |
| --- | --- |
| `SP` | Các loại cốt bánh và công thức |
| `FI` | Các loại nhân (dòng có `hide:1` chỉ dùng trong mẫu, không hiện ở mục chọn) |
| `FR` | Kem phủ |
| `TI` | Màu kem |
| `DE` | Trang trí |
| `PRE` | Các mẫu dựng sẵn |

Thêm một mục mới chỉ cần thêm một dòng vào mảng tương ứng. `id` phải ngắn và không trùng, vì nó nằm trong link tặng bánh. Không nên đổi `id` của mục đã có, vì các link đã gửi trước đó sẽ không đọc được mục ấy nữa.
