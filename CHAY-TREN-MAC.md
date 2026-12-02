# Chạy lại toàn bộ quy trình trên máy Mac

> Dành cho: Duy Max và nhân sự mới, không cần biết lập trình.
> Mục tiêu: đưa dự án về thư mục **duymax os** trên Mac, xem trang concept, ra lệnh cho Claude từ điện thoại, và tự làm lại bộ ảnh concept khi cần.
> Cách dùng: mở **Terminal** (⌘ + Space → gõ `Terminal` → Enter), rồi dán **từng khối lệnh** theo thứ tự.

---

## Mục lục

| # | Việc | Thời gian | Làm khi nào |
|---|---|---|---|
| 1 | Cài công cụ | 5 phút | Một lần |
| 2 | Tải dự án về `duymax os` | 2 phút | Một lần |
| 3 | Xem trang concept trên Mac | 1 phút | Bất cứ lúc nào |
| 4 | Điều khiển Mac từ điện thoại (Remote Control) | 3 phút | Mỗi lần muốn dùng |
| 5 | Kéo phiên Claude trên cloud về Mac | 1 phút | Khi cần làm tiếp phiên cũ |
| 6 | Cập nhật bản mới nhất | 30 giây | Trước mỗi lần làm việc |
| 7 | Làm lại bộ ảnh concept | 10 phút | Khi muốn thêm hoặc thay ảnh |
| 8 | Thay ảnh bằng ảnh DuyMax tự chụp | 5 phút / concept | Dần dần |
| 9 | Đưa trang lên mạng để gửi khách | 5 phút | Một lần |
| 10 | Xử lý lỗi thường gặp | | Khi có lỗi |

---

## 1. Cài công cụ (một lần)

**1.1. Cài Git** (công cụ tải code). Nếu máy hiện hộp thoại cài đặt thì bấm **Install**:
```bash
xcode-select --install
```

**1.2. Cài Claude Code:**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```
Cài xong, **đóng Terminal và mở lại**.

**1.3. Kiểm tra:**
```bash
git --version
claude --version
```
✅ **Đạt khi:** cả hai lệnh đều in ra số phiên bản.

---

## 2. Tải dự án về thư mục duymax os (một lần)

**2.1. Tạo thư mục nếu chưa có, rồi đi vào thư mục đó:**
```bash
mkdir -p ~/"duymax os"
cd ~/"duymax os"
```
Nếu thư mục `duymax os` đang nằm ở chỗ khác (Desktop, Documents…), gõ `cd ` (có dấu cách), kéo thư mục từ Finder thả vào Terminal, rồi Enter.

**2.2. Tải dự án:**
```bash
git clone https://github.com/duymaxbn-hue/thu-lam-co-dau-30-7.git
cd thu-lam-co-dau-30-7
git checkout claude/great-wozniak-dgu18c
```
Nếu PR #2 đã được merge, bỏ dòng `git checkout ...` vì code đã có sẵn trên nhánh `main`.

✅ **Đạt khi:** lệnh `ls concept-gia-dinh/anh | wc -l` in ra khoảng `50`.

---

## 3. Xem trang concept trên Mac

```bash
open concept-gia-dinh/index.html
```
Trang mở bằng trình duyệt mặc định.

Muốn thử link có concept chọn sẵn thì mở bằng máy chủ tạm:
```bash
cd concept-gia-dinh && python3 -m http.server 8000
```
Sau đó vào trình duyệt, mở `http://localhost:8000/?chon=tet-son-mai,tet-lua-la`. Nhấn **Ctrl + C** trong Terminal để tắt.

---

## 4. Ra lệnh từ điện thoại, Claude làm trong thư mục duymax os

**4.1. Trên Mac** (để cửa sổ Terminal này mở suốt thời gian dùng):
```bash
cd ~/"duymax os"
claude remote-control
```
Lần đầu chạy, đăng nhập **đúng tài khoản Claude** đang dùng trên điện thoại.

**4.2. Giữ Mac không ngủ.** Mở một cửa sổ Terminal mới (⌘ + N) và chạy:
```bash
caffeinate -dis
```
Cắm sạc là có thể gập nắp. Nhấn **Ctrl + C** để tắt.

**4.3. Trên điện thoại:** mở app **Claude**, vào mục **Code**, chọn phiên đang chạy trên Mac. Ra lệnh như bình thường; file sẽ được tạo trong `duymax os`.

**Ví dụ câu lệnh gửi từ điện thoại:**
- "Tạo thư mục `sop/` và viết SOP tư vấn concept ảnh gia đình cho Sale mới"
- "Mở `thu-lam-co-dau-30-7/concept-gia-dinh/index.html`, đổi hotline thành …"
- "Thêm concept 'Trung thu' vào trang concept, dùng ảnh trong `anh-moi/`"

| Rủi ro | Cách tránh |
|---|---|
| Mac ngủ hoặc mất mạng, lệnh không chạy | Luôn bật `caffeinate`, cắm sạc, dùng Wi-Fi ổn định |
| Lỡ đóng cửa sổ Terminal | Chạy lại bước 4.1 |
| Claude xin quyền chạy lệnh | Đọc kỹ rồi mới bấm Allow; không cho phép xóa thư mục lớn |

---

## 5. Kéo phiên Claude trên cloud về Mac

Phiên này giữ nguyên lịch sử trò chuyện về trang concept:
```bash
cd ~/"duymax os"/thu-lam-co-dau-30-7
claude --teleport session_019rdiog2FFNPtsBmm6VTs7m
```
Không chạy được thì mở phiên đó trên claude.ai/code, bấm nút **Open in CLI** để sao chép đúng lệnh.

---

## 6. Cập nhật bản mới nhất (trước mỗi lần làm)

```bash
cd ~/"duymax os"/thu-lam-co-dau-30-7
git pull
```

---

## 7. Làm lại bộ ảnh concept

> ⚠️ Ảnh tải về thuộc bản quyền của các studio (Gạo Nâu, Minh Trí, Potonow). Chỉ dùng làm **ảnh tham khảo**, luôn ghi nguồn dưới ảnh, trang để `noindex`. Ưu tiên thay dần bằng ảnh DuyMax tự chụp (mục 8).

**7.1. Tải ảnh vào thư mục tạm:**
```bash
mkdir -p ~/"duymax os"/anh-tai-ve/{gaonau,minhtri,potonow}
cd ~/"duymax os"/anh-tai-ve

# Gạo Nâu: mỗi concept thử tải ảnh 01 đến 04
for s in gia-dinh-tet-lua-la gia-dinh-tet-son-mai outdoor-family-concept gia-dinh-chan-dung-cao-cap gia-dinh-cao-cap gia-dinh-cao-cap-2 back-xanh-dam back-kim gdcc-tone-tram gdcc-trang-am gdcc-vang-am gdcc-do; do
  for i in 01 02 03 04; do
    curl -sf -o gaonau/$s-$i.jpg "https://gaonauchupanh.vn/images/concepts/chup-anh-gia-dinh/$s/$s-$i.jpg" || rm -f gaonau/$s-$i.jpg
  done
done

# Minh Trí: Family Lounge
for i in 01 02 03 04 05 06 07 08 09; do
  curl -sf -o minhtri/fl-$i.webp "https://minhtristudio.com/wp-content/uploads/2026/08/chup-anh-gia-dinh-studio-anh-$i-1024x1024.webp"
done

# Potonow: ảnh 141 đến 166
for i in $(seq 141 166); do
  curl -sf -o potonow/p$i.jpg "https://potonow-public.pvnservices.com/blogs/67ee4b7072dbbb0001a46474/$i.jpg?format=auto&q=90"
done

ls gaonau minhtri potonow | wc -l
```
✅ **Đạt khi:** con số in ra khoảng 55–60. Thiếu vài ảnh là bình thường, vì studio có thể đã đổi hoặc gỡ ảnh.

**7.2. Xem nhanh toàn bộ ảnh:**
```bash
open gaonau minhtri potonow
```

**7.3. Thu nhỏ và đặt tên theo concept.** Mac có sẵn công cụ `sips` nên không cần cài thêm. Mẫu lệnh cho một ảnh:
```bash
A=~/"duymax os"/thu-lam-co-dau-30-7/concept-gia-dinh/anh
sips -s format jpeg -s formatOptions 78 -Z 1000 potonow/p148.jpg --out "$A/bien-1.jpg"
```
Quy tắc: `-Z 1000` giới hạn cạnh dài nhất là 1000px. Tên file đích là `<id-concept>-<số thứ tự>.jpg`, mỗi concept tối đa 5 ảnh.

Bảng ánh xạ đang dùng (ảnh nguồn → tên file trên trang):

| id concept | Ảnh nguồn theo thứ tự 1, 2, 3… |
|---|---|
| tet-lua-la | gaonau/gia-dinh-tet-lua-la-03, -02, -04, -01 |
| tet-son-mai | gaonau/gia-dinh-tet-son-mai-01, -03, -04, -02 |
| tet-binh-phong | gaonau/back-kim-01 |
| ao-dai-sac-mau | potonow/p164, gaonau/gia-dinh-cao-cap-2-01 |
| co-phuc-xanh-ngoc | gaonau/back-xanh-dam-01 |
| tet-xua-pho-co | potonow/p141, p142 |
| family-lounge | minhtri/fl-02, fl-01, fl-08, fl-04, fl-09 |
| cao-cap-tone-tram | gaonau/gdcc-tone-tram-01, gia-dinh-chan-dung-cao-cap-01, potonow/p149 |
| cao-cap-nen-do | gaonau/gdcc-do-01 |
| dai-gia-dinh | potonow/p162, gaonau/gia-dinh-cao-cap-01, potonow/p163 |
| trang-am-minimal | gaonau/gdcc-trang-am-01, potonow/p161, p150 |
| vang-am-be | gaonau/gdcc-vang-am-01, potonow/p160, p155 |
| han-nhat | potonow/p165, p166 |
| lifestyle-tai-nha | potonow/p152, p153, p154, p151 |
| noel | potonow/p156, p157 |
| bau-gia-dinh | potonow/p158 |
| cuoi-cung-con | potonow/p159 |
| picnic | potonow/p144, p145 |
| rung-thong-thien-nhien | gaonau/outdoor-family-concept-01, potonow/p146, p147 |
| bien | potonow/p148 |
| le-quoc-khanh | potonow/p143 |

💡 Cách nhanh nhất là giao việc này cho Claude. Chạy `claude` trong thư mục dự án rồi dán câu lệnh:
> "Đọc CHAY-TREN-MAC.md mục 7, dùng sips thu nhỏ toàn bộ ảnh trong ~/duymax os/anh-tai-ve theo bảng ánh xạ, ghi đè vào concept-gia-dinh/anh, rồi mở trang để mình kiểm tra."

**7.4. Kiểm tra:** chạy `open concept-gia-dinh/index.html`. Concept nào thiếu ảnh sẽ hiện ô màu, không lỗi trang.

---

## 8. Thay bằng ảnh DuyMax tự chụp

| Bước | Việc | Người làm | Tiêu chuẩn hoàn thành |
|---|---|---|---|
| 1 | Chọn 3–5 ảnh đẹp nhất của concept | Photographer | Ảnh đã retouch, đủ cả nhà, không lỗi da/nền |
| 2 | Đặt tên đúng `<id>-1.jpg`… và chép vào `concept-gia-dinh/anh/` (ghi đè ảnh cũ) | Admin | Đúng tên, đúng thư mục |
| 3 | Mở `concept-gia-dinh/index.html` bằng TextEdit, tìm `id:"<id>"`, đổi `src:"..."` thành `src:"DuyMax Studio"` | Admin | Dưới ảnh hiện "DuyMax Studio" |
| 4 | Lưu lên GitHub (lệnh bên dưới) | Admin | Lệnh `git push` không báo lỗi |

```bash
cd ~/"duymax os"/thu-lam-co-dau-30-7
git add -A && git commit -m "Thay ảnh DuyMax cho concept <tên>" && git push
```

Ưu tiên chụp trước: **Tết Sơn Mài → Tết Lụa Là → Đại gia đình → Trắng ấm Minimal**.

---

## 9. Đưa trang lên mạng để gửi khách

Cách miễn phí và đơn giản nhất là **GitHub Pages**:
1. Merge PR #2: https://github.com/duymaxbn-hue/thu-lam-co-dau-30-7/pull/2
2. Vào repo trên GitHub → **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
3. Đợi khoảng 1–2 phút, link sẽ có dạng `https://duymaxbn-hue.github.io/thu-lam-co-dau-30-7/concept-gia-dinh/`.

⚠️ Nếu repo đang để **riêng tư (private)**, GitHub Pages có thể yêu cầu gói trả phí. Khi đó có thể dùng Netlify hoặc Vercel: kéo thả thư mục `concept-gia-dinh` lên là được.

**Link Sale gửi khách:**

| Tình huống | Link |
|---|---|
| Khách mới | `.../concept-gia-dinh/` |
| Hỏi ảnh Tết | `.../concept-gia-dinh/?chon=tet-son-mai,tet-lua-la` |
| Nhà đông người | `.../concept-gia-dinh/?chon=dai-gia-dinh,family-lounge` |
| Đo hiệu quả từng Sale | thêm `&sale=ten-sale` |
| Link chạy quảng cáo | thêm `&utm_source=facebook&utm_campaign=tet2026` |

Lưu các link này thành **tin nhắn mẫu trên Pancake**.

---

## 10. Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `command not found: claude` | Chưa mở lại Terminal sau khi cài | Đóng và mở lại Terminal, hoặc cài lại theo bước 1.2 |
| `command not found: git` | Chưa cài Git | Chạy `xcode-select --install` |
| `No such file or directory` khi `cd` | Sai đường dẫn thư mục | Gõ `cd `, kéo thư mục từ Finder thả vào Terminal |
| `fatal: destination path ... already exists` | Đã tải dự án rồi | Bỏ qua bước clone, chỉ cần `cd` vào thư mục rồi `git pull` |
| `git push` hỏi mật khẩu | Chưa đăng nhập GitHub | Chạy `brew install gh && gh auth login`, hoặc nhờ Claude hướng dẫn |
| Trang mở ra không có ảnh | Sai tên file hoặc ảnh không phải `.jpg` | Kiểm tra tên file đúng `<id>-1.jpg`, chữ thường, không dấu |
| Điện thoại không thấy phiên trên Mac | Mac ngủ, tắt Terminal, hoặc khác tài khoản | Làm lại mục 4, kiểm tra đúng tài khoản Claude |
| Tải ảnh studio báo lỗi hoặc file 0KB | Studio đổi link hoặc chặn tải | Bỏ qua ảnh đó, dùng ảnh khác hoặc tự chụp |

---

## Cấu trúc dự án

```
duymax os/
└── thu-lam-co-dau-30-7/
    ├── index.html               ← Trang sự kiện "Thử làm cô dâu 30.07"
    ├── CHAY-TREN-MAC.md         ← File này
    └── concept-gia-dinh/
        ├── index.html           ← Trang catalog 21 concept ảnh gia đình
        ├── HUONG-DAN.md         ← Hướng dẫn nội bộ: id concept, link Sale, thu lead
        └── anh/                 ← Ảnh concept: <id>-1.jpg … <id>-5.jpg
```
