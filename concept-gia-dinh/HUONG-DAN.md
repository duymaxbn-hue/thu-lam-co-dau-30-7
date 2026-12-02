# Trang Concept Ảnh Gia Đình: hướng dẫn nội bộ

> Tài liệu dùng nội bộ, không gửi cho khách.

## 1. Ảnh mẫu hiện tại

Đã tải 49 ảnh tham khảo từ **Gạo Nâu**, **Minh Trí Studio** và **Potonow**, xếp vào 21 concept. Nguồn của từng ảnh được ghi ngay dưới ảnh trên trang. Trang được đặt `noindex` để không lên kết quả tìm kiếm Google, chỉ dùng gửi khách tham khảo. Riêng Aloha Media chặn tải ảnh từ bên ngoài nên chưa lấy được.

**Lưu ý:** ảnh thuộc bản quyền của các studio trên. Nên lần lượt thay bằng ảnh DuyMax tự chụp, giữ nguyên tên file và sửa `src` của concept đó thành `"DuyMax Studio"`.

Quy tắc đặt tên ảnh: `anh/<id>-1.jpg` … `<id>-5.jpg`, ảnh dọc hoặc ngang đều được, chiều lớn nhất khoảng 1000px.

| id | Concept | Nhóm | Nguồn ảnh hiện tại |
|---|---|---|---|
| tet-lua-la | Tết Lụa Là | Tết | Gạo Nâu |
| tet-son-mai | Tết Sơn Mài | Tết | Gạo Nâu |
| tet-binh-phong | Tết Bình Phong | Tết | Gạo Nâu |
| ao-dai-sac-mau | Áo dài sắc màu | Tết | Potonow, Gạo Nâu |
| co-phuc-xanh-ngoc | Cổ phục nền xanh rêu | Tết | Gạo Nâu |
| tet-xua-pho-co | Tết xưa – Phố cổ | Tết | Potonow |
| family-lounge | Family Lounge | Studio | Minh Trí |
| cao-cap-tone-tram | Chân dung cao cấp tone trầm | Studio | Gạo Nâu, Potonow |
| cao-cap-nen-do | Nền đỏ quyền lực | Studio | Gạo Nâu |
| dai-gia-dinh | Đại gia đình | Studio | Potonow, Gạo Nâu |
| trang-am-minimal | Trắng ấm Minimal | Tối giản | Gạo Nâu, Potonow |
| vang-am-be | Vàng ấm – Be | Tối giản | Gạo Nâu, Potonow |
| han-nhat | Hanbok & Kimono | Tối giản | Potonow |
| bau-gia-dinh | Bầu cùng gia đình | Dịp đặc biệt | Potonow |
| cuoi-cung-con | Cưới cùng con | Dịp đặc biệt | Potonow |
| noel | Giáng sinh ấm áp | Dịp đặc biệt | Potonow |
| le-quoc-khanh | Ngày lễ – Quốc khánh | Dịp đặc biệt | Potonow |
| lifestyle-tai-nha | Lifestyle tại nhà | Ngoại cảnh | Potonow |
| picnic | Picnic cuối tuần | Ngoại cảnh | Potonow |
| rung-thong-thien-nhien | Thiên nhiên – Rừng thông | Ngoại cảnh | Gạo Nâu, Potonow |
| bien | Biển xanh | Ngoại cảnh | Potonow |

Nội dung từng concept được sửa trong mảng `CONCEPTS` của file `index.html`.

## 2. Cách Sale dùng link khi tư vấn

| Tình huống | Link gửi khách |
|---|---|
| Khách mới, chưa rõ thích gì | `.../concept-gia-dinh/` |
| Khách hỏi ảnh Tết | `.../concept-gia-dinh/?chon=tet-son-mai,tet-lua-la` |
| Nhà đông người, có ông bà | `.../concept-gia-dinh/?chon=dai-gia-dinh,family-lounge` |
| Gắn tên Sale để đo hiệu quả | thêm `&sale=ten-sale` |
| Link chạy quảng cáo | thêm `&utm_source=facebook&utm_campaign=tet2026` |

Trên Pancake, nên lưu sẵn các link này thành **tin nhắn mẫu** để Sale gửi nhanh.

## 3. Thu lead

- Hiện tại `SCRIPT_URL` đang để trống. Khi khách bấm gửi, trang mở Zalo 097.560.46.66 và tự sao chép tin nhắn tóm tắt (tên, SĐT, concept đã chọn) để khách dán vào.
- Muốn lưu lead vào Google Sheet: tạo một Apps Script **riêng** rồi dán link vào biến `SCRIPT_URL`. Dữ liệu gửi đi gồm các trường: `source, name, phone, size, date, place, note, concepts, utm_source, utm_campaign, utm_content, sale, page, time`.
- Bước sau: đẩy dữ liệu từ Sheet sang CRM hoặc Pancake qua n8n, và gắn nhãn theo concept khách đã chọn.

## 4. Nguồn tham khảo (moodboard nội bộ, không đăng ảnh)

- Gạo Nâu, danh mục concept gia đình: https://gaonauchupanh.vn/concept?parent=chup-anh-gia-dinh
- Gạo Nâu, bài kinh nghiệm & concept: https://gaonauchupanh.vn/blog/chup-anh-gia-dinh-kinh-nghiem-concept-gao-nau
- Minh Trí Studio, Family Lounge: https://minhtristudio.com/album/chup-anh-gia-dinh-studio-family-lounge/
- Aloha Media, concept gia đình 2026: https://alohamedia.vn/concept-chup-anh-gia-dinh/
- Potonow, concept được yêu thích: https://potonow.vn/blogs/tong-hop-nhung-concept-chup-anh-gia-dinh-duoc-yeu-thich-nhat-2025
- TopStudio, xu hướng ảnh đại gia đình 2026: https://topstudio.com.vn/chup-anh-dai-gia-dinh-xu-huong-noi-bat-nam-2026/
- Concept Tết Bính Ngọ 2026: https://reviewvietnam.com.vn/tet-binh-ngo-2026-concept-anh-gia-dinh-truyen-thong-len-ngoi-studio-kin-lich-chup/
- Top concept 2026–2027: https://topv.com.vn/top-concept-chup-anh-gia-dinh-hot-nhat-2026-2027/
- Douyin Studio, ảnh Tết: https://douyinstudio.vn/blog/studio-chup-anh-tet
- FPT Shop, gợi ý concept: https://fptshop.com.vn/tin-tuc/danh-gia/concept-chup-anh-gia-dinh-175536
- CareerViet, 7 concept Tết gia đình: https://careerviet.vn/vi/talentcommunity/7-concept-chup-anh-tet-dep-cho-gia-dinh-tai-nha-studio-dep-nhat.35A52231.html
- Nhân Dân, "Tết phải mặc áo dài": https://nhandan.vn/tet-phai-mac-ao-dai-post940636.html
