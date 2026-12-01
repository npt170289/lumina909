# MEDIA CHECKLIST — Lumina 909 Mainnet

Site đã push code (text) nhưng CHƯA có media. 21 file dưới đây phải copy từ
thư mục Lumia local của Nguyễn rồi push bằng git của anh (connector không
push được file binary).

## Quy tắc đường dẫn (quan trọng)
- Site Lumina KHÔNG có thư mục `public/`. Media nằm ở gốc repo:
  - Ảnh → `images/...`
  - Video → `videos/...`
- Trên máy Nguyễn, file gốc đang ở repo Lumia cũ:
  - `Desktop\lumia909\public\images\...` → copy sang `Desktop\lumina909\images\...`
  - `Desktop\lumia909\public\videos\...` → copy sang `Desktop\lumina909\videos\...`
- Tên file GIỮ NGUYÊN (kể cả `bg-lumia.jpg`, `piclumia*.jpg`,
  `clipfulllumia*.mp4` — tên file nội bộ, không hiện ra ngoài).
- Sau khi copy: trong `Desktop\lumina909` chạy `git add images videos`,
  `git commit -m "Them media Lumina 909"`, `git push` (nhớ `git pull` trước).

## Ảnh (13 file, tổng ~2,9 MB)
| File đích | Byte (đối chiếu) | Dùng ở đâu |
|---|---|---|
| images/bg-lumia.jpg | 746104 | Nền mờ toàn trang (CSS) + privacy/terms |
| images/hero-logo.jpg | 315907 | Logo hero + gallery + footer + favicon |
| images/hero-customers.jpg | 388254 | Hero photo grid + gallery |
| images/hero-lounge.jpg | 423642 | Hero photo grid + gallery |
| images/hero-guests.webp | 42252 | Hero photo grid + gallery |
| images/og-image.jpg | 172438 | og:image / twitter:image |
| images/piclumia01.jpg | 388254 | Gallery "KHOẢNH KHẮC 909" |
| images/piclumia04.jpg | 59143 | Gallery |
| images/piclumia05.jpg | 51305 | Gallery |
| images/piclumia06.jpg | 33163 | Gallery |
| images/piclumia07.jpg | 52234 | Gallery |
| images/piclumia08.jpg | 43710 | Gallery |
| images/piclumia10.jpg | 52201 | Gallery |

## Video (8 file, tổng ~87 MB)
| File đích | Byte (đối chiếu) | Dùng ở đâu |
|---|---|---|
| videos/notte-1.mp4 | 403974 | Clip NOTTE 1 (dọc 9/16, tự phát, lặp) |
| videos/notte-2.mp4 | 871723 | Clip NOTTE 2 |
| videos/notte-3.mp4 | 1005658 | Clip NOTTE 3 |
| videos/clipfulllumia01.mp4 | 14459632 | Clip FULL 1 |
| videos/clipfulllumia02.mp4 | 23242722 | Clip FULL 2 |
| videos/clipfulllumia03.mp4 | 16476761 | Clip FULL 3 |
| videos/clipfulllumia04.mp4 | 10526297 | Clip FULL 4 |
| videos/clipfulllumia05.mp4 | 20006878 | Clip FULL 5 |

## Kiểm tra sau khi push media
- `https://lumina909.vercel.app/images/hero-logo.jpg` → HTTP 200
- `https://lumina909.vercel.app/images/bg-lumia.jpg` → HTTP 200
- `https://lumina909.vercel.app/videos/notte-1.mp4` → HTTP 200
- Mở `https://lumina909.vercel.app/` trên điện thoại: hero, gallery, clip đều hiện.
