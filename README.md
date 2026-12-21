# Phân tích độ phổ biến và đặc trưng âm thanh của bài hát Spotify

Bài tập lớn học phần **Lập trình Khoa học Dữ liệu** · Dataset 05: Spotify Tracks Dataset

## 1. Đề tài

Spotify gán cho mỗi bài hát một chỉ số độ phổ biến (`popularity`, thang 0 đến 100) và một bộ thuộc tính âm thanh (năng lượng, độ dễ nhảy, nhịp độ...). Dự án dùng Python (pandas, NumPy, Matplotlib, Seaborn) để làm sạch dữ liệu và trả lời năm câu hỏi:

1. Thể loại nào có độ phổ biến trung bình cao nhất và thấp nhất?
2. Bài explicit, thời lượng và hợp tác nghệ sĩ có đi kèm độ phổ biến khác nhau không, và khác biệt còn lại bao nhiêu khi chỉ so sánh trong cùng một thể loại?
3. Thuộc tính âm thanh, đặc biệt là năng lượng và nhịp độ, có liên hệ với độ phổ biến không?
4. Các thể loại khác nhau thế nào về năng lượng và độ mộc (acoustic)?
5. Dữ liệu có những vấn đề chất lượng nào cần xử lý?

Dự án chỉ mô tả và so sánh, không xây dựng mô hình học máy và không suy ra quan hệ nhân quả từ tương quan.

## 2. Thành viên và phân công

| Thành viên | Mã số sinh viên | Tài khoản GitHub | Phần việc |
|---|---|---|---|
| [Họ tên 1] | [MSSV] | [@tai-khoan] | [vd: Bước 1 và 2: đọc, khám phá, làm sạch dữ liệu] |
| [Họ tên 2] | [MSSV] | [@tai-khoan] | [vd: Bước 3 và 4: tạo thuộc tính, truy vấn và tổng hợp] |
| [Họ tên 3] | [MSSV] | [@tai-khoan] | [vd: Bước 5: trực quan hóa và nhận xét biểu đồ] |
| [Họ tên 4] | [MSSV] | [@tai-khoan] | [vd: báo cáo, slide thuyết trình, README] |

Mỗi thành viên commit bằng tài khoản riêng. Gợi ý quy ước: mỗi người làm trên một nhánh (`feature/lam-sach`, `feature/truy-van`, `feature/bieu-do`, `docs/bao-cao`), commit nhỏ và có nội dung rõ ràng, ví dụ `Them buoc kiem tra track_id nhieu the loai`, rồi gộp vào nhánh `main` bằng pull request.

## 3. Nguồn dữ liệu

- Bộ dữ liệu: **Spotify Tracks Dataset** trên Kaggle, tệp `dataset.csv` (khoảng 114.000 dòng, 21 cột, 114 thể loại).
- Đường dẫn tải: [dán link Kaggle vào đây]
- Tệp dữ liệu gốc (khoảng 20 MB) **không được đưa lên repository** (theo yêu cầu của đề với dữ liệu lớn). Hãy tải về và đặt theo hướng dẫn ở mục 4.
- Hai tệp dữ liệu **đã xử lý** (khoảng 30 MB và 24 MB, tạo ra khi chạy notebook) được đưa lên repository để giảng viên kiểm tra mà không cần chạy lại.

## 4. Hướng dẫn chạy

**Yêu cầu:** Python 3.10 trở lên.

1. Tải repository về máy và mở terminal trong thư mục dự án.
2. Cài thư viện: `pip install -r requirements.txt`
3. Tải `dataset.csv` từ link ở mục 3 và đặt vào thư mục `data/`. Nếu giải nén ra một thư mục tên `dataset.csv`, hãy lấy tệp thật bên trong ra ngoài.
4. Mở `Spotify_Tracks_Analysis.ipynb` bằng Jupyter Notebook hoặc JupyterLab.
5. Ở ô đọc dữ liệu (đầu Bước 1), sửa dòng `%cd` thành đường dẫn tuyệt đối tới thư mục `data/` trên máy của bạn.
6. Chọn **Run All**. Notebook chạy từ đầu đến cuối trong vài chục giây.

Khi chạy, notebook tạo các tệp dữ liệu đã xử lý trong thư mục `data/` (cùng nơi với `dataset.csv`). Hai tệp chính:

- `spotify_theloai_clean.csv`: mỗi dòng là một cặp bài hát và thể loại (113.549 dòng), dùng cho phân tích theo thể loại.
- `spotify_tracks_clean.csv`: mỗi dòng là một bài hát duy nhất (89.740 dòng), dùng cho phân tích theo bài hát và nghệ sĩ.

Nếu gặp `PermissionError` khi đọc tệp, kiểm tra xem `dataset.csv` có phải là một thư mục không (bước 3).

## 5. Cấu trúc repository

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── Spotify_Tracks_Analysis.ipynb   notebook phân tích (đã chạy, có kết quả)
├── data/                           dataset.csv (không commit) và 2 tệp đã xử lý (có commit)
├── report/                         báo cáo 5-8 trang (PDF hoặc Word)
├── slides/                         slide thuyết trình
├── powerbi/                        tệp .pbix (điểm cộng)
└── POWER_BI.md                     hướng dẫn dựng và kết nối lại dashboard
```

## 6. Quy trình phân tích trong notebook

1. **Đọc và khám phá:** kích thước, kiểu dữ liệu, thống kê cơ bản.
2. **Làm sạch:** xử lý dữ liệu thiếu, kiểm tra `track_id` xuất hiện ở nhiều thể loại **trước khi** loại trùng, xóa dòng lặp, xử lý giá trị bất hợp lý và ngoại lệ, kiểm tra các bản thu trùng khác `track_id`.
3. **Biến đổi:** đổi thời lượng sang phút, tạo nhóm độ phổ biến, nhóm thời lượng, nhóm năng lượng, nhóm nhịp độ, thuộc tính về nghệ sĩ.
4. **Truy vấn và tổng hợp:** 19 câu hỏi, dùng lọc, sắp xếp, `groupby`, `pivot_table`, `crosstab`.
5. **Trực quan hóa:** 14 biểu đồ, mỗi biểu đồ có tiêu đề, nhãn trục và nhận xét dựa trên số liệu.
6. **Kết luận:** các phát hiện, đề xuất và hạn chế của dữ liệu.

## 7. Các quyết định xử lý dữ liệu chính

| Vấn đề | Xử lý | Lý do |
|---|---|---|
| 1 dòng thiếu tên bài, nghệ sĩ, album | Xóa | Không xác định được bài hát, thời lượng bằng 0 |
| 450 dòng lặp hoàn toàn | Xóa, giữ một bản | Giống hệt nhau ở mọi cột |
| 16.299 bài thuộc nhiều thể loại | Tách thành hai bảng, không xóa theo `track_id` | Tên, nghệ sĩ, album và âm thanh giống nhau; đây là một bài thuộc nhiều thể loại |
| `tempo` hoặc `time_signature` bằng 0 | Chuyển thành thiếu | Giá trị không hợp lệ |
| Bài rất dài hoặc rất ngắn | Giữ nguyên | Dữ liệu có thật |
| `popularity = 0` (14,0% số dòng) | Giữ lại, kiểm tra độ nhạy | Tập trung ở một số thể loại, có thể là bản phát hành phụ hoặc thiếu dữ liệu |
| Bản thu trùng khác `track_id` (11,1% số bài) | Giữ ở phân tích chính, gộp để kiểm tra lại ở câu 19 | `popularity` tính riêng cho từng bản phát hành; kết luận không đổi khi gộp |

## 8. Kết quả chính

- Thể loại là yếu tố duy nhất giải thích đáng kể độ phổ biến (25,2% phương sai); thời lượng, năng lượng, explicit, nhịp độ và hợp tác nghệ sĩ đều dưới 1%.
- Chênh lệch khi gộp mọi thể loại thu nhỏ nhiều khi so trong cùng thể loại: hợp tác 1,4 còn 0,2 điểm, thời lượng 7,9 còn 1,9 điểm, explicit 4,0 còn 2,5 điểm.
- Thuộc tính âm thanh riêng lẻ có tương quan yếu với độ phổ biến (|r| không quá 0,13), nhưng các thể loại khác nhau rất rõ về năng lượng và độ mộc.
- `popularity = 0` là nguồn nhiễu lớn nhất và làm đổi hẳn thứ hạng nhiều thể loại.

## 9. Hạn chế

- Mỗi thể loại chỉ có khoảng 1.000 bài nên mẫu không đại diện cho toàn bộ Spotify.
- `popularity` là ảnh chụp tại một thời điểm; dữ liệu không có năm phát hành hay số lượt nghe.
- Các kết quả chỉ là mô tả và tương quan, không phải quan hệ nhân quả.

## 10. Power BI (điểm cộng, tùy chọn)

Dashboard dùng hai tệp `powerbi_bai_hat.csv` và `powerbi_the_loai.csv` do **Bước 7** của notebook tạo ra (khoảng 26 MB và 34 MB, nằm trong `data/`). Tệp `.pbix` đặt trong thư mục `powerbi/`. Các bước dựng dashboard, công thức DAX, bảng số liệu đối chiếu với notebook và cách kết nối lại nguồn dữ liệu nằm trong [POWER_BI.md](POWER_BI.md).
