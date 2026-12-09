# Day 23 · Báo cáo · nhánh AV

- Họ tên: Nguyễn Trọng Phương Bách
- MSSV: 2A202603716
- Nhánh chính: AV
- Dùng AI thế nào (nếu có): Dùng Claude Code để hỗ trợ viết code các TODO, chạy lệnh và soạn nháp báo cáo.

Mọi số dưới đây lấy từ `src/av/results.json` và `src/av/results/*.csv`, trung bình 4 seed.

## 1. TODO

Kết quả `python -m pytest -q tests` (dán dòng cuối): `24 passed in 0.41s`

Một TODO bạn thấy khó nhất, và lỗi đầu tiên bạn mắc ở đó (1–3 câu): TODO 4 (`associate`). Chỗ dễ sai là lọc cặp vượt `max_cost` sau khi giải Hungarian: với `[[.49, .51], [0, .49]]` và `max_cost = .5`, Hungarian chọn (0,1), (1,0) rồi bỏ (0,1), chỉ còn 1 cặp. Phải thay các ô vượt ngưỡng bằng `INF_COST` trước khi giải thì mới giữ được 2 cặp.

## 2. Bộ lọc · thí nghiệm A

**Dự đoán ban đầu** (chép nguyên văn `predictions.A.text` trong `results.json`): Tôi đoán HOTA (tuning, normal, trung bình 4 seed) cao nhất ở σa 2 hoặc 4, σR×2, vì nhiễu thật lớn hơn nhiễu danh định và xe máy lượn, nên mặc định σa 1 σR×1 tự tin quá: NIS_mean mặc định > 3, cổng 9.21 loại nhầm phép đo đúng, mất ID. Ô HOTA tốt nhất vẫn có NIS_mean trên 2. Ô có NIS gần 2 nhất (σa 8 hoặc σR×3) gate rộng quá, ghép nhầm hai xe máy song song, nên HOTA và NIS không chọn cùng một ô.

| | cấu hình | HOTA tuning | HOTA eval | NIS_mean eval |
|---|---|---:|---:|---:|
| mặc định | σa 1 · σR×1 | 0.3942 | 0.4364 | 2.6865 |
| chọn | σa 8 · σR×3 | 0.5984 | 0.5542 | 0.5137 |

- NIS trung bình (các lần update đã ghép) của cấu hình chọn so với 2 (số chiều phép đo): bộ lọc tự tin quá, chưa đủ, hay vừa? NIS_mean 0.5137 (eval, normal), thấp hơn 2 khoảng 4 lần, dưới ngưỡng 0.8 × 2 = 1.6, nên theo `nis_check` là quá thận trọng (underconfident). Mặc định thì ngược lại: NIS 2.6865 > 1.2 × 2 = 2.4, tự tin quá. HOTA vẫn chọn ô quá thận trọng vì R lớn làm S lớn, d² nhỏ đi, cổng 9.21 thực chất rộng ra, nên ít phép đo đúng của xe máy lượn bị loại. Gate và việc ghép cũng làm lệch NIS: NIS chỉ tính trên cặp đã qua cổng (luôn ≤ 9.21), nên với bộ lọc tự tin quá, đuôi lớn bị cắt và NIS mặc định còn bị kéo thấp xuống so với thực tế.
- So hai ô của lưới A có cùng tỉ lệ q / r (hoặc σa / σR): HOTA và NIS có thay đổi không? Giải thích. Có. σa 2 · σR×1 và σa 4 · σR×2 (tuning, normal): HOTA 0.427 -> 0.579, NIS 2.675 -> 1.017. σa 1 · σR×1 và σa 2 · σR×2: HOTA 0.394 -> 0.530, NIS 2.748 -> 1.190. Nhân cả Q và R với c² = 4 thì K không đổi, nên nếu ghép giống nhau thì quỹ đạo ước lượng giống hệt. Nhưng P và S cũng nhân 4, nên NIS và d² chia 4, tức cổng χ² 9.21 rộng gấp đôi theo mét. Cổng rộng hơn giữ được nhiều phép đo đúng hơn, nên HOTA tăng. NIS giảm khoảng 2.6 lần chứ không đủ 4 lần vì cổng rộng hơn cho thêm các cặp có phần dư lớn vào trung bình.
- Dự đoán đúng hay sai, ở điểm nào, và vì sao? Đúng ở chỗ mặc định tự tin quá (NIS 2.7475 tuning > 2) và HOTA với NIS không chọn cùng một ô: ô duy nhất "consistent" (1.6 đến 2.4) là σa 8 · σR×1, NIS 2.328, HOTA 0.507, kém ô chọn 0.598. Sai ở chỗ: NIS mặc định không trên 3, HOTA cao nhất nằm ở góc σa 8 · σR×3 chứ không ở σR×2, và ô đó có NIS 0.4975 chứ không trên 2. Tôi đánh giá thấp lợi ích của cổng rộng: trong kịch bản này cổng hẹp làm mất phép đo đúng gây hại nhiều hơn ghép nhầm. Ô chọn nằm ở góc lưới nên giá trị lớn hơn chưa được thử.

## 3. Liên kết · thí nghiệm B

**Dự đoán ban đầu** (chép nguyên văn `predictions.B.text`): Tôi đoán bậc Euclid 2 m sang Mahalanobis tăng HOTA (eval, normal, trung bình 4 seed) nhiều nhất, vì với σa 8 · σR×3 chọn ở A, P sau vài bước mất dấu lớn hơn 2 m, cổng Euclid cố định cắt mất phép đo đúng của xe sau xe buýt và xe máy lượn, còn cổng Mahalanobis nở theo P. Hungarian so với greedy chênh dưới 0.005 HOTA vì sau gate mỗi track chỉ còn 1, ít khi 2 ứng viên. ByteTrack tăng ít ở normal, nhiều hơn ở dense vì nhiều vật bị che chỉ còn điểm LiDAR điểm thấp. Dense không đổi thứ tự các bậc.

| bậc | HOTA eval normal | IDF1 | IDSW | HOTA eval dense |
|---|---:|---:|---:|---:|
| Euclid 2 m · greedy · 1 tầng | 0.5147 | 0.6031 | 10.00 | 0.4786 |
| Mahalanobis · greedy · 1 tầng | 0.5123 | 0.6007 | 10.50 | 0.4843 |
| Mahalanobis · Hungarian · 1 tầng | 0.5181 | 0.6015 | 9.25 | 0.4874 |
| + ByteTrack 2 tầng | 0.5542 | 0.6469 | 11.75 | 0.5384 |
| Euclid 2 m · Hungarian · 2 tầng | 0.5548 | 0.6466 | 9.50 | 0.5125 |

(IDF1 và IDSW: eval, normal.)

- Bậc tăng HOTA nhiều nhất và cơ chế: ByteTrack 2 tầng, +0.0361 (eval, normal: 0.5181 -> 0.5542) và +0.0510 (eval, dense: 0.4874 -> 0.5384). DetA tăng 0.5024 -> 0.5622 và FN giảm 1515.5 -> 1286.5: xe bị xe buýt che một phần chỉ còn trả về điểm thấp, tầng hai dùng chúng để tiếp tục track thay vì để track chỉ dự đoán rồi chết. Dự đoán của tôi sai ở đây: Euclid sang Mahalanobis gần như không đổi (0.5147 -> 0.5123, normal), vì σR×3 làm cổng Mahalanobis rộng tương đương 2 m Euclid trong phần lớn trường hợp.
- Hungarian so với greedy: chênh bao nhiêu, và vì sao chỉ chừng đó (gợi ý: sau gate, mỗi hàng còn bao nhiêu ứng viên?): +0.0058 HOTA (eval, normal) và +0.0031 (eval, dense); trên tuning normal Hungarian còn kém hơn (0.536 so với 0.557). Hai cách chỉ khác nhau khi một track có từ 2 ứng viên trong cổng và các ứng viên tranh nhau. Ở đây vật cách nhau xa so với cổng, trừ các cặp xe máy song song (diagnose: 30/65 lần đổi ID có cờ pair_bikes). Phần lớn hàng chỉ có 1 ứng viên, nên greedy và Hungarian ra cùng kết quả.
- `dense` có đổi kết luận không: Thứ tự bậc không đổi, ByteTrack vẫn tăng nhiều nhất. Nhưng dense đổi kết luận Mahalanobis so với Euclid: ở normal, Euclid 2 tầng 0.5548 bằng Mahalanobis 2 tầng 0.5542, còn ở dense Mahalanobis 2 tầng 0.5384 hơn Euclid 2 tầng 0.5125. Khi vật đông hơn, cổng theo hình dạng của P mới có ích.

## 4. Vòng đời · thí nghiệm C

**Dự đoán ban đầu** (chép nguyên văn `predictions.C.text`): Tôi đoán HOTA (tuning, normal, trung bình 4 seed) cao nhất ở n_init 3 · max_age 40. n_init 1 mở track cho mọi bóng ma và biển báo nên FP tăng rõ; n_init 5 xác nhận chậm nên mất đầu track, giảm DetA. max_age 40 (4 s) giữ track của xe bị xe buýt che lâu hơn nên IDSW giảm so với max_age 10; vì track đang dự đoán không được xuất (output_coast 0) nên giữ lâu không thêm FP, chỉ có rủi ro ghép nhầm khi P nở to.

- Cấu hình chọn, FP và IDSW so với mặc định (eval): chọn n_init 1 · max_age 10. Eval, normal: HOTA 0.5542 -> 0.5817, FP 10.75 -> 35.25, IDSW 11.75 -> 19.75, FN 1286.5 -> 1179.0.
- Đánh đổi bạn thấy (n_init nhỏ thì ..., max_age dài thì ...): n_init nhỏ thì track bắt đầu xuất ngay từ khung đầu, ít mất đầu track (DetA 0.5622 -> 0.5874), đổi lại có thêm FP từ bóng ma và thêm IDSW. Ở đây FN giảm 107.5 nặng hơn FP tăng 24.5, nên HOTA tăng. max_age dài thì sai: với n_init 3, max_age 10 -> 40 làm FP 18.75 -> 58.75 và IDSW 6.0 -> 24.0 (tuning). Track sống lâu không có phép đo thì P nở to, cổng rộng ra và bắt nhầm bóng ma hoặc xe khác, rồi được xuất ở vị trí sai. Dự đoán sai cả n_init (chọn 1, không phải 3) lẫn max_age (10, không phải 40); đúng ở chỗ n_init 1 tăng FP (18.75 -> 30.0, tuning).

## 5. Lỗi còn lại · diagnose và trình xem

Bảng `diagnose` (tổng 4 seed tuning, các cột swap_0gap / gap_2_10 / gap_11plus / bike / pair_bikes / after_occlusion): 65 lần đổi ID. swap_0gap 26, gap_2_10 30, gap_11plus 9, bike 59, car_bus 6, pair_bikes 30, after_occlusion 2 (cấu hình C, tuning, normal).

- Loại đổi ID nhiều nhất và giải thích: nhóm khoảng mất dấu nhiều nhất là gap_2_10 (30), sát sau là swap_0gap (26). Gần như toàn bộ là xe máy (59/65), và cờ đi kèm nhiều nhất là pair_bikes (30/65), hầu hết ở seed 855808 (26/30). Hai xe máy chạy cách nhau khoảng 1 m, trong khi cổng với σR×3 rộng hơn thế, nên cả hai phép đo đều lọt cổng của cả hai track và ID nhảy qua lại. Che bởi xe buýt gần như không gây đổi ID (after_occlusion 2).
- Một ví dụ cụ thể (seed, giây, ID cũ → ID mới) xem trong trình xem, kèm ảnh nếu có: seed 855808 (`view --index 3`), giây 19.8, xe máy 17, ID 8 -> 1, pair_bike True. Từ 18.9 s đến 21.0 s các ID 1, 5, 8 đổi chủ 12 lần giữa hai xe máy 17 và 18. Theo ground truth hai xe cách nhau 1.06 m ở 19.0 đến 20.0 s, rồi tách ra 2.77 m ở 21.0 s, lúc đó việc đổi ID dừng.
- Tracker cần thêm thông tin gì để sửa lỗi này (không cần cài đặt): một đặc trưng phân biệt hai vật ngoài vị trí tâm: kích thước và hình dạng đám điểm LiDAR, hướng xe, hoặc cường độ phản xạ. Cũng có thể dùng R theo từng loại vật (xe máy nhỏ, đo chính xác hơn ô tô) để cổng của xe máy hẹp lại, hoặc ghép theo xác suất (JPDA) khi hai vật ở quá gần nhau.

## 6. Thí nghiệm D (mở)

- Giả thuyết (chép `predictions.D.text`): Giả thuyết: với ByteTrack và n_init 1 đã có, σR×3 chọn ở A không còn tối ưu. σR×3 làm cổng Mahalanobis rộng (khoảng 1.5 m ở 30 m), lớn hơn khoảng cách 1 m giữa hai xe máy song song, nên hai track đổi ID cho nhau (diagnose: 30/65 lần đổi ID có pair_bikes). Hạ r_scale về 2 thu hẹp cổng, IDSW giảm và HOTA (tuning, normal và dense, trung bình 4 seed) tăng nhẹ; rủi ro là xe máy lượn bị loại khỏi cổng, mất track.
- Các lần thử trên tuning (nhãn, thay đổi, HOTA tuning) và vì sao chọn nhãn đã `--final`:

| nhãn | thay đổi | HOTA tuning normal | HOTA tuning dense | IDSW tuning normal |
|---|---|---:|---:|---:|
| C-chosen | | 0.6275 | 0.6059 | 16.25 |
| r2 | `r_scale` 2 | 0.5986 | 0.5945 | 18.75 |
| r4 | `r_scale` 4 | 0.6151 | 0.5932 | 12.75 |
| oru | `oru` true | 0.6284 | 0.6116 | 9.50 |

  Giả thuyết bị bác trên tuning: r_scale 2 làm HOTA giảm và IDSW tăng chứ không giảm, r_scale 4 cũng kém C-chosen. Vậy σR×3 vẫn là tối ưu sau khi đã có ByteTrack và n_init 1. Tôi chọn `oru` cho `--final` vì đây là nhãn duy nhất hơn C-chosen trên tuning ở cả normal và dense, và nó cũng là phần bonus.
- Thay đổi (nội dung tệp JSON): `configs/D-oru.json`: `{"oru": true}`. (Các lần thử khác: `configs/my.json` là `{"r_scale": 2.0}`, `configs/D-r4.json` là `{"r_scale": 4.0}`.)

| | HOTA tuning normal | HOTA tuning dense | HOTA eval normal | HOTA eval dense | IDSW eval normal |
|---|---:|---:|---:|---:|---:|
| C-chosen | 0.6275 | 0.6059 | 0.5817 | 0.5651 | 19.75 |
| của bạn (nhãn đã `--final`) | 0.6284 | 0.6116 | 0.5709 | 0.5660 | 15.75 |

- Kết luận và cơ chế (kể cả khi không cải thiện): Không cải thiện. Mức tăng trên tuning (+0.0009 normal) nằm trong nhiễu; trên eval normal HOTA giảm 0.0108 dù IDSW giảm 19.75 -> 15.75. AssA giảm 0.5779 -> 0.5598 và IDF1 giảm 0.6767 -> 0.6597: ít lần đổi ID hơn nhưng khi đã nhận nhầm thì giữ nhầm lâu hơn. Lý do: ORU dựng lại vận tốc từ đoạn thẳng z_last -> z_new. Nếu z_new là phép đo của xe máy bên cạnh (trường hợp pair_bikes), ORU kéo cả vận tốc về phía xe sai, nên track bám chắc vào vật sai. Còn khi ghép đúng thì quãng mất dấu thường ngắn, nên đoạn thẳng gần như trùng với dự đoán của bộ lọc và ORU không thêm gì. Xem mục 8.

## 7. Metric

Một chỗ trong số của bạn mà MOTA và IDF1 (hoặc HOTA) kể hai câu chuyện khác nhau, và vì sao: Ở C (tuning, normal), n_init 1 · max_age 3 có MOTA 0.6221, cao hơn mặc định n_init 3 · max_age 10 (0.6063). Nhưng HOTA 0.552 so với 0.5984 và IDF1 0.6168 so với 0.6991 thì ngược lại. max_age 3 xoá track sau 0.3 s không có phép đo, nên mỗi lần mất dấu ngắn là mở track mới: IDSW 19.25 so với 6.0, AssA 0.5208 so với 0.6241. MOTA chỉ trừ mỗi lần đổi ID 1 lần trên khoảng 3100 vật cần bắt mỗi seed, nên 13 lần đổi thêm gần như không đáng kể so với khoảng 66 TP thêm (FN 1104.0 so với 1170.5). IDF1 và HOTA chấm cả quỹ đạo, nên một vật bị chia thành nhiều ID ngắn bị phạt nặng.

## 8. Bonus (không bắt buộc) · ORU (oru_reupdate)

- `oru_reupdate` qua 2 test bonus (nằm trong `24 passed`).
- Số đo: bật `oru=True` trên cấu hình chọn ở C, xem bảng mục 6. Tuning: HOTA normal 0.6275 -> 0.6284, dense 0.6059 -> 0.6116, IDSW normal 16.25 -> 9.5. Eval: HOTA normal 0.5817 -> 0.5709, dense 0.5651 -> 0.5660, IDSW normal 19.75 -> 15.75.
- Vì sao giúp ít hoặc không giúp: ORU chỉ có ích khi quãng bị che dài, vì lúc đó vận tốc cũ trôi xa và đoạn thẳng nối hai phép đo sửa được nhiều. Trong `diagnose_tuning_events.csv`, cột `gap_steps` của 65 lần đổi ID: 26 lần gap 1, 29 lần gap 2 đến 5, chỉ 10 lần từ 10 bước trở lên. Quãng che thực tế thường chỉ 0.1 đến 0.5 s ở 10 Hz, ngắn hơn nhiều so với lúc xe buýt dừng 7 s. Với σa 8, bộ lọc vốn đã bám nhanh theo phép đo mới, nên chạy lại vài bước với phép đo ảo gần như không đổi trạng thái. Tác dụng chính còn lại là xấu: khi lần ghép lại là ghép nhầm sang xe máy bên cạnh, ORU làm track tin chắc vào vận tốc sai. Kết quả trên eval: IDSW giảm nhưng HOTA, AssA, IDF1 giảm (normal), nên trong kịch bản này ORU không đáng bật.
