# Trang Concept Ảnh Gia Đình: hướng dẫn nội bộ

> Tài liệu dùng nội bộ, không gửi cho khách.

## 1. Thêm ảnh mẫu cho từng concept

Đặt ảnh vào thư mục `concept-gia-dinh/anh/` và đặt tên theo đúng mẫu `<id>-1.jpg`, `<id>-2.jpg`, `<id>-3.jpg`.

- Ảnh dọc tỉ lệ 4:5, chiều ngang khoảng 900px, dung lượng dưới 250KB.
- Concept nào chưa có ảnh sẽ tự hiển thị ô màu theo tông của concept đó.
- **Chỉ dùng ảnh do DuyMax chụp, hoặc ảnh có quyền sử dụng.** Ảnh của studio khác thuộc bản quyền của họ. Nếu đăng lên trang bán hàng, khách có thể hiểu nhầm đó là sản phẩm của DuyMax, và DuyMax có thể bị báo cáo vi phạm. Ảnh studio khác chỉ nên dùng làm moodboard nội bộ khi lên concept.

| id | Concept | Nhóm | Ảnh cần |
|---|---|---|---|
| family-lounge | Family Lounge | Studio | 3 |
| ba-the-he | Ba thế hệ tông ấm | Studio | 3 |
| den-trang | Đen trắng Fine-art | Studio | 3 |
| ao-trang-minimal | Áo trắng Minimal | Tối giản | 3 |
| be-sang | Gia đình tông Be sáng | Tối giản | 3 |
| han-quoc | Hàn Quốc nhẹ nhàng | Tối giản | 3 |
| color-block | Color Block | Màu sắc | 3 |
| co-tich | Cổ tích (Fairy tale) | Màu sắc | 3 |
| picnic | Picnic cuối tuần | Màu sắc | 3 |
| ao-dai-doan-vien | Áo dài đoàn viên | Tết | 3 |
| tet-xua | Tết xưa Retro | Tết | 3 |
| goi-banh-chung | Gói bánh chưng – câu đối | Tết | 3 |
| phao-hoa | Pháo hoa rực rỡ | Tết | 3 |
| lifestyle-tai-nha | Lifestyle tại nhà | Ngoại cảnh | 3 |
| pho-co-chua | Phố cổ – Đền chùa | Ngoại cảnh | 3 |
| vuon-hoa | Vườn hoa – Đồng cỏ | Ngoại cảnh | 3 |

Nội dung từng concept (tên, mô tả, trang phục, số người) được sửa trong mảng `CONCEPTS` của file `index.html`. Muốn thêm hoặc bớt concept thì thêm hoặc xóa một khối `{...}` trong mảng này.

## 2. Cách Sale dùng link khi tư vấn

| Tình huống | Link gửi khách |
|---|---|
| Khách mới, chưa rõ thích gì | `.../concept-gia-dinh/` |
| Khách hỏi ảnh Tết | `.../concept-gia-dinh/?chon=ao-dai-doan-vien,tet-xua` |
| Nhà đông người, có ông bà | `.../concept-gia-dinh/?chon=ba-the-he,family-lounge` |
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
