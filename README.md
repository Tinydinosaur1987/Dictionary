# Từ điển Anh–Việt cho Kindle

Công cụ gộp các nguồn dữ liệu có sẵn với phần từ tự bổ sung, rồi đóng gói thành file từ điển `.mobi` cho Kindle. Khoảng 476 nghìn mục tra; tra được dạng chia (stopped → stop) và cụm từ (consists of → consist of).

## Tạo file từ điển

Cần `git`, `python3` và Rust (`cargo`). Chạy trên Linux, macOS hoặc WSL:

```bash
./xay_dung.sh
```

Lần đầu script tự tải dữ liệu nguồn và cài `kindling-mobi`. Kết quả là `TuDien_AnhViet_DayDu.mobi`.

## Cài vào Kindle

1. Cắm USB, chép file `.mobi` vào `documents/dictionaries/`.
2. Rút cáp an toàn. Khởi động lại máy nếu chưa thấy từ điển.
3. Vào Settings → Language & Dictionaries → Dictionaries → English, chọn "Từ điển Anh-Việt đầy đủ".

## Thêm từ

Sửa một trong hai file rồi chạy lại `./xay_dung.sh`. Các cột cách nhau bằng phím Tab; dòng đầu mỗi file ghi rõ các cột.

- `bo_sung.tsv`: từ mới, nghĩa mới, dạng rút gọn.
- `cum_tu.tsv`: cụm từ như consist of, put up with. Động từ đầu cụm được tự chia.

## Các file

- `nguon.py`: đọc và phân tích dữ liệu nguồn.
- `xay_dung.py`: gộp dữ liệu, tạo mã nguồn từ điển.
- `xay_dung.sh`: tải dữ liệu, chạy `xay_dung.py` và đóng gói.

## Nguồn dữ liệu

Dữ liệu nguồn không nằm trong repo này, script tải về khi chạy:

- [thichhoc-dict](https://github.com/thichhoc-org/thichhoc-dict), CC BY-SA 4.0. Gốc: WordNet 3.1 (Princeton), CMUdict (CMU), Wiktionary.
- Từ điển Anh–Việt OVDP, bản trong [catusf/tudien](https://github.com/catusf/tudien).

Phần thuật ngữ chuyên ngành trong bản OVDP chưa rõ nguồn gốc bản quyền. File `.mobi` tạo ra nên dùng cá nhân, không phát hành lại.
