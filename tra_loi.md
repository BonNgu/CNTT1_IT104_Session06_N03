# Trả lời N3

| Bộ chọn | Số phần tử khớp | Vì sao không dùng bộ chọn rộng hơn |
|---|---:|---|
| `h1, h2` | 4 (1 `h1`, 3 `h2`) | Không dùng `*` vì sẽ áp dụng phông và màu tiêu đề cho cả những phần tử không phải tiêu đề. |
| `.schedule > li` | 4 | Không dùng `li` hoặc `.schedule li` vì chúng cũng chọn các mục cấp 2, làm đậm cả tên đội/nhóm. |
| `.schedule > li > ul > li` | 4 | Không dùng `.schedule li` vì nó chọn cả mốc giờ cấp 1; các quy tắc cần áp dụng riêng cho hai cấp danh sách. |
