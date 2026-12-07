# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Phan Trọng Hậu · MSSV: 2A202603547 · Mã học viên (`--team`): 2A202603547

Máy đo: CPU Intel Core i5-11300H @ 3,10 GHz, số lõi 4 lõi / 8 luồng, RAM 15 GB, hệ điều hành Pop!_OS 24.04 LTS (Linux), compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): chỉ `compose.yaml`

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Nhận request từ switch thẻ, giải mã, kiểm định dạng | 10 | Mạng nội bộ và parse ISO 8583, gần như cố định |
| Lấy feature của thẻ/khách (cache, feature store) | 15 | Một lần đọc key-value, có thể chạm đĩa khi cache trượt |
| Tính embedding giao dịch | 10 | Mô hình nhỏ chạy CPU |
| Tra vector | ≤ 25 (p99) | Bước có đuôi dài nhất, phụ thuộc tải và index |
| Chấm điểm luật và mô hình | 15 | Luật nghiệp vụ cộng mô hình cây |
| Ghi log, audit, trả kết quả | 10 | Ghi bất đồng bộ, nhưng vẫn phải tuần tự hoá |
| Dự phòng (jitter mạng, GC) | 15 | Không để tổng sát 100 ms |

Vì sao SLO đặt trên p99 chứ không phải trung bình: mỗi giao dịch đi qua nhiều bước nối tiếp, nên đuôi của từng bước cộng dồn lại; trung bình che mất 1% giao dịch bị timeout và bị từ chối nhầm. Ví dụ ramp ở 32 client có trung bình 12,76 ms nhưng p99 54,64 ms (`results/ramp.csv`, `conc=32`). Trung bình vẫn đẹp trong khi p99 đã vượt ngân sách 25 ms.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): p50 10,43 ms, p99 13,24 ms. Ở quy mô 100 000 hàng, exact vẫn nằm trong ngân sách 25 ms, nên chưa bắt buộc ANN; ANN chỉ để dư chỗ (HNSW `ef_search=40` p99 0,56 ms). Exact tăng tuyến tính theo số hàng: khoảng 200 000 hàng thì p99 ~26 ms đã vượt ngân sách (một client, chưa tính tải đồng thời). Vậy từ khoảng vài trăm nghìn hàng trở lên thì phải dùng ANN.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png` (pg-hnsw, `ef_search=40`): ở 8 client. QPS đạt đỉnh 2 950,8 với p99 6,24 ms; lên 16 client QPS giảm về 2 672,8 trong khi p99 tăng gấp 3 lên 18,53 ms; 32 client thì 2 508,4 QPS và p99 54,64 ms. `server_cores` đứng ở ~3,8 từ 8 client trở đi: server đã bão hoà CPU, thêm client chỉ làm dài hàng đợi. Kiểm `L=X*R` so với `conc`: 16 client: 2 672,8 × 5,99 ms = 16,0; 32 client: 2 508,4 × 12,76 ms = 32,0; 64 client: 2 699,9 × 23,72 ms = 64,0, khớp cột `littles_L` và `conc` (vòng kín). Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: một node chịu ~2 950 QPS tại đầu gối; giữ tải ≤ 70% đầu gối để p99 nằm trước đầu gối, nên một node nhận ~2 065 QPS. 2 000 / 2 065 ≈ 1 node, cộng 1 node dự phòng (N+1) cho lúc bảo trì hoặc hỏng: **2 replica**. Nếu tính theo QPS khi có ghi song song (Phần D, qd-int8 `ef=64` 2 401,6 QPS ở 16 client), 70% là 1 681 QPS, nên cần 2 node chạy cộng 1 dự phòng: **3 replica** là con số an toàn hơn.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, 8 client; build, dung lượng, RAM lấy từ các cột `build_s`, `size_mb`, `mem_mb`). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | `""` | 48,2 | 371,1 | 875,6 | `ef_search=20` | 0,9033 | 3 964,2 |
| pg-halfvec | `""` | 48,7 | 185,6 | 882,7 | `ef_search=20` | 0,9029 | 4 207,4 |
| pg-vchordrq | `""` | 7,1 | 394,4 | 881,7 | `probes=10` | 0,9066 | 2 705,2 |
| qd-int8 | `""` | 10,0 | 755,0 | 284,2 | `ef=32` | 0,9085 | 4 541,2 |
| qd-binary | `""` | 5,0 | 1 583,0 | 163,7 | không đạt (cao nhất `ef=128` 0,6537) | – | – |
| faiss-ivfpq | `nlist=300,m=96` | – | – | – | `nprobe=64` | 0,9057 | 1 574,4 |

faiss-ivfpq chỉ đạt ngưỡng ở `nprobe=64` với QPS thấp nhất bảng, và engine này không ghi/xoá được dữ liệu nên không dùng được cho Phần D.

VectorChord so với HNSW (thời gian build và cái giá phải trả): VectorChord build 7,1 s so với 48,2 s của HNSW, nhanh gần 7 lần (build kiểu IVF chỉ cần k-means, không phải chèn từng điểm vào đồ thị). Cái giá là tốc độ tra: ở cùng mức recall ~0,955, `probes=20` cho 1 971,6 QPS, p99 9,28 ms, trong khi HNSW `ef_search=40` cho 2 482,4 QPS, p99 8,10 ms; dung lượng cũng lớn hơn một chút (394,4 so với 371,1 MB). `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: từ 371,1 MB xuống 185,6 MB, giảm 50% vì mỗi chiều 2 byte thay cho 4 byte. Recall gần như không đổi (0,9029 so với 0,9033 ở `ef_search=20`), còn QPS tăng từ 3 964,2 lên 4 207,4 (+6%): mỗi bước duyệt đồ thị đọc ít byte hơn, nhiều trang index nằm vừa shared_buffers và cache CPU hơn, nên băng thông bộ nhớ đỡ nghẽn.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: pg-hnsw `ef_search=40`, `results/sweep.csv`, lượt đầu và 3 lượt chạy lại): QPS 2 482,4 / 2 763,4 / 3 131,1 / 2 942,5 (chênh tới 26% giữa thấp nhất và cao nhất), p99 8,10 / 6,18 / 5,31 / 7,06 ms; recall 0,9531 ở cả bốn lượt (recall tất định vì cùng index và cùng tập truy vấn). Khác biệt tối thiểu đáng tin giữa hai cấu hình: QPS phải chênh hơn ~25–30% thì mới coi là khác thật; chênh nhỏ hơn có thể chỉ là nhiễu của máy (nhiệt, tiến trình nền). Ví dụ halfvec hơn HNSW 6% ở B1 là nằm trong nhiễu. Recall thì chênh 0,005 đã đáng tin.

**B3.** Bảng PaySim (`results/fraud.csv`, lượt đầu 16:22–16:24, k=10; catch@1% là cột `catch_at_fpr`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none (exact) | – | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 13,243 |
| hnsw m=16, efc=64 | `ef_search=5` | 0,4795 | 0,5004 | 0,8670 | 0,9622 | 0,415 |
| hnsw m=16, efc=64 | `ef_search=10` | 0,9483 | 1,0000 | 0,8699 | 0,9761 | 0,418 |
| hnsw m=16, efc=64 | `ef_search=40` | 0,9572 | 1,0000 | 0,8760 | 0,9775 | 0,564 |
| hnsw m=16, efc=64 | `ef_search=100` | 0,9640 | 1,0000 | 0,8814 | 0,9783 | 0,736 |
| hnsw m=4, efc=16 | `ef_search=40` | 0,9073 | 1,0000 | 0,8822 | 0,9782 | 0,445 |
| ivfflat lists=265 | `probes=1` | 0,8790 | 0,9999 | 0,8924 | 0,9775 | 0,393 |
| ivfflat lists=265 | `probes=8` | 0,9999 | 1,0000 | 0,8915 | 0,9796 | 1,829 |

- **B3a.** Cấu hình có `fill` < 1 là HNSW `ef_search=5` (fill 0,5004 ở cả m=16 và m=4) và ivfflat `probes=1` (0,9999). Với HNSW, hàng đợi ứng viên chỉ dài `ef_search`=5 < k=10, và pgvector lọc lại sau, nên chỉ trả về khoảng 5 hàng. Với ivfflat 1 probe, một vài cluster có ít hơn 10 điểm. Không có exception nào: SQL vẫn trả về thành công, chỉ ít hàng hơn. Metric production phát hiện được: đếm số hàng trả về trên mỗi truy vấn (tỉ lệ `rows_returned < k`, tức fill), cảnh báo khi < 1, và theo dõi tỉ lệ ca chấm điểm thiếu hàng xóm.
- **B3b.** (i) `ef_search=5`: recall giảm từ 1,0 xuống 0,4795 (−52%) nhưng catch@1% chỉ giảm từ 0,8915 xuống 0,8670 (−2,7%). (ii) m=4 `ef_search=40`: recall 0,9073 (−9%), catch@1% 0,8822 (−1%). Cơ chế: catch chỉ phụ thuộc vào tỉ lệ nhãn gian lận trong tập hàng xóm, không cần đúng từng hàng xóm. Hàng xóm "gần đúng" của ANN vẫn nằm trong cùng vùng không gian, nên tỉ lệ gian lận gần như giữ nguyên; gian lận PaySim cũng tách khá rõ (TRANSFER/CASH_OUT). Vì vậy recall là chỉ số kỹ thuật, catch@FPR mới là chỉ số nghiệp vụ; nên đặt SLO trên cả hai: recall để phát hiện index hỏng sớm, catch để đảm bảo giá trị nghiệp vụ.
- **B3c.** Ở 100 000 hàng, exact p99 13,24 ms đã nằm trong ngân sách 25 ms; ANN mua được dư địa (p99 0,56 ms, nhỏ hơn 23 lần) để chịu tải đồng thời và chừa ngân sách cho bước khác, với catch chỉ thấp hơn 0,016. Ở 100 triệu giao dịch, exact tuyến tính theo N nên p99 vào cỡ 13,24 ms × 1 000 ≈ 13 s một truy vấn, không thể nằm trong luồng phê duyệt; HNSW tăng gần log N nên vẫn ở mức ms. Ở quy mô đó ANN là bắt buộc, còn exact chỉ dùng cho tập con nhỏ (một chi nhánh, một khách hàng) hoặc để đo recall ngoại tuyến.
- **B3d.** Lab không chạy phép đo theo tuần, nên chỉ lập luận: tỉ lệ gian lận PaySim tăng mạnh từ tuần đầu sang các tuần sau (docs/GUIDE.md). Nếu bộ nhớ chỉ giữ hồ sơ gian lận cũ, các kiểu gian lận mới không có hàng xóm gần trong bộ nhớ, nên catch giảm dù recall vẫn cao (recall đo theo tập đang có, không đo theo hiện tượng mới). Vì thế luật độ tươi ở Phần D (ca gian lận vừa xác nhận phải tra được trong `insert_lag_p99_s` ≤ 2 s) là điều kiện nghiệp vụ, không chỉ kỹ thuật.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, 180K giao dịch, k=10, `ef_search=40`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,395 | 0,3617 | 1,271 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-strict | 1,000 | 0,8930 | 1,594 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,000 | 0,9030 | 1,179 | 0 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,000 | 1,0000 | 9,275 | 0 | btree bitmap + sort |
| 1 (9,78%) | rls | 0,395 | 0,3617 | 1,321 | 0 | HNSW index scan |
| 1 (9,78%) | qdrant | 1,000 | 1,0000 | 3,662 | 0 | qdrant filtered HNSW |
| 18 (1,04%) | post-filter | 0,045 | 0,0443 | 0,696 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-strict | 1,000 | 0,8777 | 38,932 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,000 | 0,9240 | 6,399 | 0 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,000 | 1,0000 | 2,853 | 0 | btree bitmap + sort |
| 18 (1,04%) | rls-iterative | 1,000 | 0,8777 | 39,556 | 0 | HNSW index scan |
| 18 (1,04%) | qdrant | 1,000 | 1,0000 | 2,940 | 0 | qdrant payload-index scan (exact) |
| 95 (0,20%) | post-filter | 1,000 | 1,0000 | 2,376 | 0 | btree bitmap + sort |
| 95 (0,20%) | exact-btree | 1,000 | 1,0000 | 0,919 | 0 | btree bitmap + sort |
| 95 (0,20%) | qdrant | 1,000 | 1,0000 | 1,837 | 0 | qdrant payload-index scan (exact) |

- **C1.** Fill kỳ vọng tính tay: post-filter chỉ lọc trong `ef_search`=40 ứng viên, nên số hàng đúng chi nhánh kỳ vọng là 40 × tỉ lệ. Chi nhánh 1: 40 × 0,0978 = 3,9 hàng, tức fill ≈ 0,39, đo được 0,395. Chi nhánh 18: 40 × 0,0104 = 0,42 hàng, fill ≈ 0,042, đo được 0,045. Kiểm thử "0 dòng lạ" chưa đủ vì mọi chế độ đều có `foreign_rows` = 0, kể cả post-filter chỉ trả 4,5% số hàng cần: bảo mật đúng nhưng kết quả sai lặng lẽ. Phải kiểm thêm fill và recall theo từng kích thước chi nhánh.
- **C2.** Ở chi nhánh nhỏ nhất (95, 0,20%), planner tự bỏ HNSW, chọn `btree bitmap + sort` ở mọi chế độ, p99 0,92 ms. Exact-btree ở chi nhánh 10% tốn p99 9,275 ms (phải tính khoảng cách cho ~17 600 hàng), chậm gấp 8 lần iterative-relaxed (1,179 ms). Luật chọn đường: chi nhánh ≤ ~1–2% (dưới vài nghìn hàng) dùng exact btree (chi nhánh 1%: 2,85 ms, recall 1,0); chi nhánh lớn hơn dùng HNSW iterative-relaxed; không bao giờ dùng post-filter thuần cho chi nhánh nhỏ.
- **C3.** Ở chi nhánh 1%, `iterative-strict` cho recall 0,8777 và p99 38,93 ms (vượt ngân sách 25 ms), còn `iterative-relaxed` cho recall 0,9240 và p99 6,40 ms. Strict giữ thứ tự khoảng cách tuyệt đối nên phải quét lại nhiều vòng; relaxed cho phép kết quả lệch thứ tự nên dừng sớm hơn và gom được nhiều ứng viên hơn. Vì kết quả relaxed có thể không đúng thứ tự, phải bọc bằng một truy vấn ngoài `ORDER BY distance LIMIT k` để sắp lại trước khi trả về.
- **C4.** Kết quả `leak` (`results/leak-20261207-162449.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | Đường an toàn |
| analyst, quên đặt branch | 0 | 0 | Fail-closed |
| pool: `SET` mức session, request sau quên | 17 605 | 17 605 | Rò: ngữ cảnh request trước còn trên connection |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | View chạy bằng quyền owner, bỏ qua RLS |
| view `security_invoker=true` | 1 864 | 0 | Đã sửa |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | Trả top-k toàn ngân hàng |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | Đã sửa |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | Đúng thiết kế cho ETL, phải audit |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4:
  1. *Connection pool*: chỉ dùng `SET LOCAL` trong transaction (hoặc `set_config(..., true)`), pool chạy `DISCARD ALL`/`RESET ALL` khi trả connection. CI: mở một connection, chạy request A có đặt branch, rồi request B không đặt trên cùng connection, khẳng định B thấy 0 dòng.
  2. *View thường*: mọi view tạo `WITH (security_invoker = true)`, owner không phải superuser. CI: truy vấn `pg_class.reloptions` để fail nếu có view trên bảng có RLS thiếu `security_invoker=true`, và chạy view bằng role `analyst` khẳng định `foreign_rows` = 0.
  3. *Hàm `SECURITY DEFINER`*: mặc định `SECURITY INVOKER`; nếu bắt buộc DEFINER thì hàm tự lọc `branch_id` và `SET search_path`. CI: liệt kê `pg_proc.prosecdef = true` so với danh sách cho phép, gọi hàm bằng `analyst` và kiểm 0 dòng lạ.
  4. *Role `BYPASSRLS`*: chỉ cấp cho tài khoản ETL, gắn người chịu trách nhiệm, không cho ứng dụng dùng. CI: truy vấn `pg_roles WHERE rolbypassrls OR rolsuper` so với danh sách audit, fail nếu có role mới.
- **C5.** Qdrant không có RLS, nên filter `branch_id` phải do tầng trước bắt buộc: một API gateway/service duy nhất được giữ API key Qdrant, lấy `branch_id` từ claim JWT đã ký của người gọi và luôn chèn filter `must: branch_id = X` vào request, client không tự gửi filter. Cái giá: thêm một hop mạng và một service phải vận hành, đạt cùng cấp độ an toàn; gateway lỗi là toàn bộ tra cứu lỗi. Phương án collection riêng mỗi chi nhánh cô lập chắc hơn nhưng 100 chi nhánh thì 100 index, tốn RAM và khó vận hành. Lợi ích là Qdrant lọc trong lúc duyệt HNSW nên fill = 1,0 và recall = 1,0 ở cả ba chi nhánh (`results/branch.csv`, `mode=qdrant`).

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: team `2A202603547`, engine `qd-int8`, opt `""`, set `ef=64`: QPS 2 401,6, p99 17,0 ms, recall 0,9516, ghost 0, lỗi 0, `slo_met=True`, score 2 401,6 (`results/race-2A202603547-qd-int8-20261207-163302.json`). Chỉ dùng 1 trong 3 lượt race (`results/race-attempts.csv`); trước đó đã dượt bằng `churn` cùng cấu hình (`results/churn-qd-int8-20261207-163145.json`: p99 7,48 ms ở 8 client, recall 0,9535).

`insert_lag_p99_s`: 0,094 · `erasure_lag_p99_s`: 0,073 · `write_ratio`: 0,996 (2 995/3 000 insert, 239/240 khách xoá)

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. Chọn Qdrant `qd-int8` vì ở 8 client nó cho QPS cao nhất tại recall ≥ 0,90 trong các engine ghi được (ef=64: 3 962,4 QPS, p99 3,82 ms so với pg-hnsw `ef_search=40` 2 482,4 QPS, p99 8,10 ms; `results/sweep.csv`), và chỉ dùng ~2,05 lõi server so với ~3,6–3,8 của Postgres, nên còn CPU cho luồng ghi và xoá song song.
2. Chọn `ef=64` (recall 0,9537) thay cho `ef=32` (0,9085) dù `ef=32` nhanh hơn 15%: theo B2, recall/QPS dao động giữa các lần chạy và trên máy giảng viên, nên 0,9085 quá sát ngưỡng 0,90; thực tế sau lượt race có ghi và xoá, recall còn 0,9516, vẫn dư 0,05.
3. Theo A3, ở 16 client pg-hnsw đã qua đầu gối (QPS giảm từ 2 950,8 xuống 2 672,8, p99 tăng từ 6,24 lên 18,53 ms), chỉ còn dư ~6 ms so với 25 ms; qd-int8 ở 16 client có p99 17,0 ms, còn dư 8 ms, đủ chịu dao động ~25% như B2.
4. qd-binary bị loại vì recall cao nhất chỉ 0,6537 (`results/sweep.csv`), faiss-ivfpq bị loại vì không ghi/xoá được; còn pg-vchordrq cần `probes=20` mới có recall ~0,955 với 1 971,6 QPS và p99 9,28 ms, đều thua qd-int8 ở cùng recall.
5. Luật độ tươi (B3d) và quyền xoá đều đạt với biên rộng: `insert_lag_p99_s` 0,094 s so với ngưỡng 2 s, `erasure_lag_p99_s` 0,073 s, ghost 0, nhờ optimizer của Qdrant tự gộp segment mà không cần VACUUM chặn đọc; không cần filter chi nhánh trong lượt đua, nhưng Phần C cho thấy Qdrant vẫn giữ fill 1,0 nếu sau này bật filter.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): **kết hợp**. Qdrant (`qd-int8`, `ef=64`) phục vụ tra vector toàn ngân hàng trong luồng phê duyệt thẻ; pgvector + RLS trong Postgres sẵn có là nguồn sự thật, phục vụ truy vấn theo chi nhánh của chuyên viên và là đường rollback.

1. **Số đo.** Qdrant khi có ghi và xoá song song, 16 client: p99 17,0 ms, 2 401,6 QPS, recall 0,9516 (`results/leaderboard.csv`); 8 client không ghi: p99 3,82 ms, 3 962,4 QPS, recall 0,9537. catch@1% đo trên PaySim với HNSW `ef_search=40`: 0,8760 so với exact 0,8915 (`results/fraud.csv`); Qdrant int8 chưa được đo catch trên PaySim, đây là việc phải làm trước khi đưa vào production. Fill ở chi nhánh 1%: Qdrant 1,0 (recall 1,0, p99 2,94 ms); pgvector cần `iterative-relaxed` (fill 1,0, recall 0,924, p99 6,40 ms) hoặc exact-btree (p99 2,85 ms), post-filter chỉ 0,045 (`results/branch.csv`).
2. **Cô lập chi nhánh.** Postgres: RLS `FORCE`, ứng dụng chạy role `analyst` NOBYPASSRLS, chỉ `SET LOCAL`; đã kiểm 8 phép thử rò, bốn đường lách đều tái hiện được và có cách sửa cùng kiểm thử CI (C4). Qdrant: chỉ một gateway giữ API key, `branch_id` lấy từ JWT và luôn chèn filter. Rủi ro còn lại: gateway bị lỗi logic hoặc API key Qdrant bị lộ là thấy toàn ngân hàng (Qdrant không có lớp phòng thủ thứ hai như RLS); role `etl_job` BYPASSRLS vẫn thấy 180 000 hàng và phải audit; Phần D không đo rò chéo.
3. **Dữ liệu nhạy cảm và quyền xoá.** Lịch sử giao dịch và thông tin thẻ là dữ liệu nhạy cảm (NĐ 356/2025, Điều 4 khoản 1 điểm k), phải phân quyền hạn chế (Điều 4 khoản 2). Embedding tính từ giao dịch của một khách vẫn có thể giúp xác định khách đó, nên coi là dữ liệu cá nhân, không coi là đã khử nhận dạng (Luật 91/2025, Điều 2 khoản 1; Điều 12 khoản 1). Quyền xoá theo Luật 91, Điều 4 khoản 1 điểm d và Điều 14 khoản 1. Cơ chế: một lệnh xoá theo `customer_id` xoá ở Postgres (nguồn sự thật) rồi xoá theo payload filter `customer_id` ở Qdrant; đo được `erasure_lag_p99_s` = 0,073 s, ghost 0, rất xa thời hạn 20 ngày (NĐ 356, Điều 5 khoản 4). Hàng bị xoá vẫn còn vật lý tới khi VACUUM (Postgres) hoặc optimizer gộp segment (Qdrant) chạy, và còn trong backup, nên phải lên lịch VACUUM/optimizer và hết hạn backup để đáp ứng xoá an toàn, chặn khôi phục (Điều 14 khoản 3). Được giữ lại khi thuộc Điều 19 (ví dụ phòng chống tội phạm, khoản 1 điểm b, hoặc luật chuyên ngành bắt giữ hồ sơ) theo Điều 14 khoản 2, phải báo chủ thể (Điều 14 khoản 5); khi đó hồ sơ chuyển sang bảng lưu giữ có kiểm soát trong Postgres, vector bị gỡ khỏi Qdrant để không còn tham gia tra cứu.
4. **Vận hành theo TT 09/2020.** Bước tra cứu nằm trong luồng phê duyệt thẻ chạy 24/7 nên ít nhất cấp độ 3 (Điều 5 khoản 4 điểm c), có thể cấp 4 nếu có dữ liệu từ 10 triệu khách (khoản 5 điểm b); hệ thống lấy cấp cao nhất của các thành phần (khoản 7). Vector giao dịch xếp vào thông tin cá nhân (Điều 4 khoản 3); chọn coi là hạn chế tiếp cận nên mã hoá khi lưu (đĩa mã hoá) theo Điều 8 khoản 3. Sao lưu tự động trong 24 giờ, đưa ra nơi khác ngày làm việc kế, thử khôi phục mỗi năm (Điều 22); log đăng nhập, cấu hình, truy cập dữ liệu, hiệu năng, giữ 3 tháng trực tuyến và 1 năm sao lưu (Điều 26). Tài khoản dịch vụ của gateway và ETL gắn người chịu trách nhiệm (Điều 28 khoản 1 điểm c), phân quyền tối thiểu (Điều 30 khoản 3). Thêm Qdrant là thêm một hệ thống phải làm lại toàn bộ: tài liệu thiết kế an toàn, kiểm thử được duyệt (Điều 37), kiểm tra an toàn trước production (Điều 42), quy trình vận hành (Điều 20), dự phòng thay thế trong 4 giờ (Điều 49–52). Phải tự xác minh TT 09/2020 chưa bị sửa đổi.
5. **Rollback.** Postgres luôn có đủ dữ liệu và index pgvector HNSW (`ef_search=40`) đã được build sẵn; rollback bằng cờ cấu hình chuyển gateway sang truy vấn pgvector, vài phút, không cần build lại (nếu phải build lại HNSW thì ~48 s cho 100K hàng, `results/state.json`). Theo A3 một node pgvector chịu ~2 950 QPS tại đầu gối, nên khi rollback phải có ≥ 2 replica Postgres để giữ 2 000 TPS. Rollback được ghi nhận như một thay đổi có phương án khôi phục (Điều 41).
6. **Giới hạn của bằng chứng.** Đo trên một laptop 4 lõi, tập 100K (Cohere) và 100K/180K (PaySim, bộ sinh), không phải dữ liệu thật hay quy mô 100 triệu; QPS dao động tới 26% giữa các lần chạy (B2); một lượt race 60 s; catch chưa đo trên Qdrant; chưa đo theo tuần (B3d) và chưa đo rò chéo trong lượt đua; lab không kết luận thời hạn lưu hồ sơ theo luật chuyên ngành; tóm tắt pháp lý không phải tư vấn pháp lý.

## Ghi chú dùng AI

**Công cụ:** Claude Code (Anthropic), chạy trong terminal trên máy đo.

**AI đã dùng vào việc gì:**

1. **Dựng môi trường (CP0).** Tải Cohere 100K (`download_data.py`), giải nén `lab21-paysim.zip`, tắt các container khác (CVAT, traefik) để không nhiễu số đo, `docker compose up -d`, tạo `.venv`, cài `requirements.txt`, chạy `check_setup.py` (báo `Sẵn sàng`), `lab.py prepare` (agreement@10 = 1.0) và `lab.py bank-prepare`.
2. **Chạy các lệnh đo Phần A–C** theo đúng danh sách lệnh trong `docs/LAB.md`, bằng một script chạy tuần tự:
   - A: `fraud --index none`, `build pg-hnsw`, `ramp --set ef_search=40`;
   - B1: build và sweep `pg-hnsw`, `pg-vchordrq`, `qd-int8`, `pg-halfvec`, `qd-binary`; `plot`;
   - B2: sweep `pg-hnsw` thêm 3 lần (mỗi lần chạy lại toàn bộ các mức `ef_search`);
   - B1b: `faiss-ivfpq` m=96 với refine=1 và refine=4, và m=48;
   - B3: `fraud` HNSW m=16 và m=4, mỗi cấu hình 2 lần, và `ivfflat lists=265`;
   - C: `branch`, `leak`.
3. **Kiểm tra hình thức và commit.** Chạy `python3 -m labkit`, điền `team` trong `submission/race-config.json`, commit `results/` bằng tài khoản git của tôi.
4. **Giải thích và gợi ý.** Lọc từ `results/sweep.csv` các điểm có recall ≥ 0,90 và đặt câu hỏi gợi ý cách chọn cấu hình race; gợi ý cấu trúc trả lời theo `RUBRIC.md`.

**AI không làm:** không chọn cấu hình race, không chạy `race`, không viết câu trả lời A1–D hay memo Phần E, không sửa tệp frozen hay sửa tay tệp trong `results/`. Mọi số trong báo cáo lấy từ `results/` do `lab.py` sinh ra.

**Cách tôi tự kiểm lại:**

- *Đối chiếu số:* mọi số trong báo cáo tôi chép trực tiếp từ `results/fraud.csv`, `ramp.csv`, `sweep.csv`, `branch.csv`, `leak-*.json`, `leaderboard.csv` và `race-*.json`, gồm p99 exact ở A2 (13,243 ms), đầu gối 8 client ở A3, bảng B1, bảng B3 và bảng C. Bảng tóm tắt recall/QPS/p99 do AI lọc ra, tôi đối chiếu lại với `sweep.csv` và thấy khớp.
- *Tự tính:* các phép tính trong báo cáo do tôi tự làm: Little's law ở A3 (2 672,8 QPS × 5,99 ms ≈ 16), số replica (2 000 / (0,7 × 2 950)), fill kỳ vọng ở C1 (40 × 0,0978 ≈ 3,9 và 40 × 0,0104 ≈ 0,42).
- *Tự chạy:* `build qd-int8`, `churn` trước khi race, `race` (1 lượt), `leaderboard` và `python3 -m labkit`.
- *Pháp lý:* memo E viết dựa trên `docs/LEGAL_NOTES.md` và dẫn điều khoản theo tệp đó; tôi chưa đọc bản gốc Luật 91/2025, NĐ 356/2025 hay TT 09/2020.
