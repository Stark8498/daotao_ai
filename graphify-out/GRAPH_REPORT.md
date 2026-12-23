# Graph Report - daotaoai-graph  (2026-12-23)

## Corpus Check
- Corpus is ~23,627 words - fits in a single context window. You may not need a graph.

## Summary
- 325 nodes · 794 edges · 9 communities
- Extraction: 78% EXTRACTED · 22% INFERRED · 0% AMBIGUOUS · INFERRED: 172 edges (avg confidence: 0.83)
- Token cost: 268,961 input · 0 output

## Community Hubs (Navigation)
- Đọc skill và xử lý lỗi
- Bảo mật khi dùng AI
- Đầu vào, prompt, điều hướng
- Từ prompt đến skill
- Skill tốt và skill xấu
- Giao việc và chia bước
- Bộ thực hành dự án LRS
- Ba tầng tài khoản AI
- Kiểm chứng kết quả AI

## God Nodes (most connected - your core abstractions)
1. `Mười dấu hiệu skill tốt, skill xấu` - 34 edges
2. `Skill` - 25 edges
3. `Che dữ liệu (data masking)` - 13 edges
4. `Kiểm chứng kết quả AI` - 13 edges
5. `Khung 5 thành phần của prompt` - 12 edges
6. `Bốn câu hỏi đọc skill` - 12 edges
7. `Ví dụ skill soạn báo cáo cuối ngày` - 11 edges
8. `Bốn việc phân tích kết quả sai` - 11 edges
9. `Năm thứ không bao giờ đưa lên AI` - 10 edges
10. `Tách việc làm đôi: AI nháp, người quyết` - 10 edges

## Surprising Connections (you probably didn't know these)
- `Tài khoản AI công ty cấp` --semantically_similar_to--> `Tài khoản AI công ty cấp (Team/Enterprise)`  [INFERRED] [semantically similar]
  BAI2 - Làm việc hiệu quả với AI/01 - Giao việc cho AI đúng cách.pdf → BAI1 - Nhận thức bảo mật khi dùng AI/02 - Dữ liệu của bạn đi đâu — ba tầng tài khoản.pdf
- `Ẩn dữ liệu nhạy cảm` --semantically_similar_to--> `Che dữ liệu (data masking)`  [INFERRED] [semantically similar]
  BAI2 - Làm việc hiệu quả với AI/02 - Chuẩn bị đầu vào cho AI.pdf → BAI1 - Nhận thức bảo mật khi dùng AI/04 - Che dữ liệu — và vẫn hỏi được y như cũ.pdf
- `Che hàng loạt bằng Tìm và thay thế (Ctrl+H)` --semantically_similar_to--> `Che hàng loạt bằng Ctrl+H`  [INFERRED] [semantically similar]
  BAI2 - Làm việc hiệu quả với AI/02 - Chuẩn bị đầu vào cho AI.pdf → BAI1 - Nhận thức bảo mật khi dùng AI/04 - Che dữ liệu — và vẫn hỏi được y như cũ.pdf
- `Năm thành phần của prompt rõ` --semantically_similar_to--> `Khung 5 thành phần của prompt`  [INFERRED] [semantically similar]
  BAI3 - Cấp 2 · Vận dụng/02 - F3 - Từ prompt tới skill.pdf → BAI2 - Làm việc hiệu quả với AI/03 - Viết prompt để AI không phải đoán.pdf
- `Thiếu đầu vào bắt buộc thì dừng và hỏi` --semantically_similar_to--> `Dặn AI hỏi lại nếu thiếu thông tin`  [INFERRED] [semantically similar]
  BAI3 - Cấp 2 · Vận dụng/05 - F6 - Tự thực hành 1 - dựng thử một skill.pdf → BAI2 - Làm việc hiệu quả với AI/03 - Viết prompt để AI không phải đoán.pdf

## Hyperedges (group relationships)
- **Năm thứ cấm đưa lên AI** — bai1_nhận_thức_bảo_mật_khi_dùng_ai_03_năm_thứ_không_bao_giờ_được_đưa_lên_ai_credential, bai1_nhận_thức_bảo_mật_khi_dùng_ai_03_năm_thứ_không_bao_giờ_được_đưa_lên_ai_hard_code_credential, bai1_nhận_thức_bảo_mật_khi_dùng_ai_03_năm_thứ_không_bao_giờ_được_đưa_lên_ai_thong_tin_ca_nhan, bai1_nhận_thức_bảo_mật_khi_dùng_ai_03_năm_thứ_không_bao_giờ_được_đưa_lên_ai_thong_tin_khach_hang_chua_che, bai1_nhận_thức_bảo_mật_khi_dùng_ai_03_năm_thứ_không_bao_giờ_được_đưa_lên_ai_ai_agent_quyen_qua_rong [EXTRACTED 1.00]
- **Ba kênh dùng AI: trình duyệt, desktop, CLI** — bai1_nhận_thức_bảo_mật_khi_dùng_ai_03_năm_thứ_không_bao_giờ_được_đưa_lên_ai_dung_ai_qua_trinh_duyet, bai1_nhận_thức_bảo_mật_khi_dùng_ai_04_che_dữ_liệu_và_vẫn_hỏi_được_y_như_cũ_dung_ai_qua_desktop_app, bai1_nhận_thức_bảo_mật_khi_dùng_ai_03_năm_thứ_không_bao_giờ_được_đưa_lên_ai_dung_ai_qua_cli [EXTRACTED 1.00]
- **Bảo vệ repo khi chạy agent CLI** — bai1_nhận_thức_bảo_mật_khi_dùng_ai_03_năm_thứ_không_bao_giờ_được_đưa_lên_ai_khai_bao_ignore, bai1_nhận_thức_bảo_mật_khi_dùng_ai_03_năm_thứ_không_bao_giờ_được_đưa_lên_ai_xac_nhan_push_deploy, bai1_nhận_thức_bảo_mật_khi_dùng_ai_03_năm_thứ_không_bao_giờ_được_đưa_lên_ai_gioi_han_thu_muc_lam_viec, bai1_nhận_thức_bảo_mật_khi_dùng_ai_03_năm_thứ_không_bao_giờ_được_đưa_lên_ai_kiem_tra_tai_khoan_cli [INFERRED 0.85]
- **Sáu kỹ năng – một mạch làm việc với AI** — bai2_làm_việc_hiệu_quả_với_ai_01_giao_việc_cho_ai_đúng_cách_giao_dung_viec, bai2_làm_việc_hiệu_quả_với_ai_02_chuẩn_bị_đầu_vào_cho_ai_dua_du_thong_tin, bai2_làm_việc_hiệu_quả_với_ai_03_viết_prompt_để_ai_không_phải_đoán_prompt_tot, bai2_làm_việc_hiệu_quả_với_ai_04_chia_việc_lớn_thành_chuỗi_bước_dieu_phoi_ai, bai2_làm_việc_hiệu_quả_với_ai_05_kiểm_chứng_kết_quả_ai_trước_khi_dùng_kiem_chung_ket_qua_ai, bai2_làm_việc_hiệu_quả_với_ai_06_điều_hướng_khi_ai_làm_chưa_đúng_ý_dieu_huong_ai [EXTRACTED 1.00]
- **Ba việc chuẩn bị đầu vào: đủ – gọn – sạch** — bai2_làm_việc_hiệu_quả_với_ai_02_chuẩn_bị_đầu_vào_cho_ai_dua_du_thong_tin, bai2_làm_việc_hiệu_quả_với_ai_02_chuẩn_bị_đầu_vào_cho_ai_loc_thua, bai2_làm_việc_hiệu_quả_với_ai_02_chuẩn_bị_đầu_vào_cho_ai_an_du_lieu_nhay_cam [EXTRACTED 1.00]
- **Năm thành phần tạo nên prompt kín** — bai2_làm_việc_hiệu_quả_với_ai_02_chuẩn_bị_đầu_vào_cho_ai_muc_tieu_yeu_cau, bai2_làm_việc_hiệu_quả_với_ai_02_chuẩn_bị_đầu_vào_cho_ai_ngu_canh_cong_viec, bai2_làm_việc_hiệu_quả_với_ai_02_chuẩn_bị_đầu_vào_cho_ai_neu_ro_rang_buoc, bai2_làm_việc_hiệu_quả_với_ai_03_viết_prompt_để_ai_không_phải_đoán_dinh_dang_dau_ra, bai2_làm_việc_hiệu_quả_với_ai_03_viết_prompt_để_ai_không_phải_đoán_vai_tro_cho_ai [EXTRACTED 1.00]
- **Năm khái niệm làm việc với AI** — bai3_cấp_2_vận_dụng_02_f3_từ_prompt_tới_skill_prompt, bai3_cấp_2_vận_dụng_03_f4_skill_là_gì_vì_sao_dự_án_cần_skill_mau_prompt, bai3_cấp_2_vận_dụng_02_f3_từ_prompt_tới_skill_skill, bai3_cấp_2_vận_dụng_03_f4_skill_là_gì_vì_sao_dự_án_cần_skill_workflow_cua_du_an, bai3_cấp_2_vận_dụng_03_f4_skill_là_gì_vì_sao_dự_án_cần_skill_agent [EXTRACTED 1.00]
- **Mười dấu hiệu đánh giá skill** — bai3_cấp_2_vận_dụng_04_f5_một_skill_gồm_những_gì_dấu_hiệu_skill_tốt_skill_xấu_dau_hieu_1_dung_mot_san_pham_kiem_tra_rieng, bai3_cấp_2_vận_dụng_04_f5_một_skill_gồm_những_gì_dấu_hiệu_skill_tốt_skill_xấu_dau_hieu_2_mo_ta_ro_luc_dung_luc_khong_dung, bai3_cấp_2_vận_dụng_04_f5_một_skill_gồm_những_gì_dấu_hiệu_skill_tốt_skill_xấu_dau_hieu_3_thieu_dau_vao_bat_buoc_thi_hoi, bai3_cấp_2_vận_dụng_04_f5_một_skill_gồm_những_gì_dấu_hiệu_skill_tốt_skill_xấu_dau_hieu_4_tai_lieu_di_kem_co_phien_ban, bai3_cấp_2_vận_dụng_04_f5_một_skill_gồm_những_gì_dấu_hiệu_skill_tốt_skill_xấu_dau_hieu_5_du_buoc_co_thu_tu_co_vi_du, bai3_cấp_2_vận_dụng_04_f5_một_skill_gồm_những_gì_dấu_hiệu_skill_tốt_skill_xấu_dau_hieu_6_cho_chua_ro_thi_hoi_lai_danh_dau, bai3_cấp_2_vận_dụng_04_f5_một_skill_gồm_những_gì_dấu_hiệu_skill_tốt_skill_xấu_dau_hieu_7_quy_tac_khong_mau_thuan, bai3_cấp_2_vận_dụng_04_f5_một_skill_gồm_những_gì_dấu_hiệu_skill_tốt_skill_xấu_dau_hieu_8_dinh_dang_cu_the_ghi_nguon, bai3_cấp_2_vận_dụng_04_f5_một_skill_gồm_những_gì_dấu_hiệu_skill_tốt_skill_xấu_dau_hieu_9_ai_tu_kiem_tra_truoc_khi_giao, bai3_cấp_2_vận_dụng_04_f5_một_skill_gồm_những_gì_dấu_hiệu_skill_tốt_skill_xấu_dau_hieu_10_co_nguoi_phu_trach_phien_ban [EXTRACTED 1.00]
- **Bảy lý do dự án cần skill** — bai3_cấp_2_vận_dụng_03_f4_skill_là_gì_vì_sao_dự_án_cần_skill_skill_giup_lap_lai_va_dung_lai_duoc, bai3_cấp_2_vận_dụng_03_f4_skill_là_gì_vì_sao_dự_án_cần_skill_skill_giu_bai_hoc_va_giup_nguoi_moi, bai3_cấp_2_vận_dụng_03_f4_skill_là_gì_vì_sao_dự_án_cần_skill_cai_tien_skill_mot_cho_ca_doi_duoc_huong, bai3_cấp_2_vận_dụng_03_f4_skill_là_gì_vì_sao_dự_án_cần_skill_skill_kiem_soat_duoc_bang_phien_ban_va_review, bai3_cấp_2_vận_dụng_03_f4_skill_là_gì_vì_sao_dự_án_cần_skill_tim_nguyen_nhan_sai_o_dau_vao_hay_o_skill [EXTRACTED 1.00]
- **Luồng báo cáo cuối ngày từ soạn đến gửi** — bai3_cấp_2_vận_dụng_06_f7_đọc_skill_của_dự_án_vi_du_skill_soan_bao_cao_cuoi_ngay, bai3_cấp_2_vận_dụng_06_f7_đọc_skill_của_dự_án_checklist_nguoi_viet_duyet_ban_nhap, bai3_cấp_2_vận_dụng_06_f7_đọc_skill_của_dự_án_skill_dich_bao_cao_sang_tieng_nhat, bai3_cấp_2_vận_dụng_06_f7_đọc_skill_của_dự_án_nguoi_phu_trach_doi_chieu_ban_dich, bai3_cấp_2_vận_dụng_06_f7_đọc_skill_của_dự_án_chi_gui_khach_ban_da_duyet [EXTRACTED 1.00]
- **Chín kiểu lỗi trong hướng dẫn skill** — bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_kieu_loi_thieu_buoc, bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_kieu_loi_quy_tac_mau_thuan, bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_kieu_loi_diem_noi_khong_khop, bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_kieu_loi_thieu_diem_kiem_tra, bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_kieu_loi_gia_dinh_ngam, bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_kieu_loi_chi_dan_mo_ho, bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_kieu_loi_khong_quy_dinh_khi_thieu_dau_vao, bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_kieu_loi_skill_loi_thoi, bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_kieu_loi_gop_nhieu_viec [EXTRACTED 1.00]
- **Xử lý lỗi cách dùng AI đúng phạm vi** — bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_khong_dung_nguyen_ket_qua_sai, bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_ban_bao_loi_skill_theo_bon_y, bai3_cấp_2_vận_dụng_07_f8_làm_việc_được_giao_theo_cách_dùng_ai_của_dự_án_nguoi_giao_viec, bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_nguoi_phu_trach_skill, bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_khong_tu_y_sua_skill_chung, bai3_cấp_2_vận_dụng_08_f9_khi_kết_quả_sai_tìm_nguyên_nhân_chỉ_ra_chỗ_sai_xử_lý_tiếp_gui_ban_sua_de_du_an_duyet [INFERRED 0.85]

## Communities (9 total, 0 thin omitted)

### Community 0 - "Đọc skill và xử lý lỗi"
Cohesion: 0.08
Nodes (62): AI tự kiểm tra trước khi giao, Đặt và chạy skill trên Claude Code CLI, Không tự thêm thông tin ngoài căn cứ, Khung thành phần của SKILL.md, Thiếu đầu vào bắt buộc thì dừng và hỏi, Ví dụ skill sinh testcase màn hình nhập liệu, Bảng sáu cột ghi chuỗi skill, Báo cáo bốn mục: Đã làm, Đang làm, Kế hoạch, Vấn đề (+54 more)

### Community 1 - "Bảo mật khi dùng AI"
Cohesion: 0.07
Nodes (55): Ba điều cần nhớ khi dùng AI, Cách an toàn là cách dễ nhất, Dán code vào AI công cộng, 01 - Vì sao có bài học này, Quy định An toàn thông tin cơ bản, Vụ copy source code dự án lên GitHub, Agent đọc cả repo, kể cả file bị quên, AI Agent có quyền quá rộng (+47 more)

### Community 2 - "Đầu vào, prompt, điều hướng"
Cohesion: 0.10
Nodes (41): Khung năng lực ứng dụng AI cá nhân v1.0, Giao đúng việc cho AI, Ẩn dữ liệu nhạy cảm, Bốn thứ AI cần biết trước khi làm, Chuẩn bị đầu vào cho AI, Đối tượng đọc kết quả, Dữ liệu cụ thể cho AI dựa vào, Đưa đủ thông tin (+33 more)

### Community 3 - "Từ prompt đến skill"
Cohesion: 0.10
Nodes (36): Bản đồ khoá học F0-F11, Cấp 2 - Vận dụng, 01 - F0 - Vì sao có khoá học này, Dự án giả lập để thực hành, Dùng AI an toàn (cấp 1), Hai kỹ năng nền: chuẩn bị đầu vào, viết prompt, Hành vi: hiểu cách dùng AI của dự án, Hành vi: phát hiện chỗ sai và xử lý tiếp (+28 more)

### Community 4 - "Skill tốt và skill xấu"
Cohesion: 0.10
Nodes (39): Rủi ro AI tự đoán, tự thêm thông tin, Cơ chế AI chọn và nạp skill theo ba lớp, File SKILL.md, Luồng báo lỗi do cách dùng AI, Người giao việc, Người phụ trách skill, Rủi ro AI chọn nhầm skill mà không báo lỗi, Bài tập skill xấu ho-tro-code (+31 more)

### Community 5 - "Giao việc và chia bước"
Cohesion: 0.12
Nodes (27): AI dịch nháp tài liệu Việt–Nhật, AI hỗ trợ review code, AI hỗ trợ viết unit test, AI viết commit và báo cáo, 3 câu hỏi chọn công cụ AI, Giao việc cho AI đúng cách, Phiếu lập kế hoạch dùng AI (4 dòng), Tách việc làm đôi: AI nháp, người quyết (+19 more)

### Community 6 - "Bộ thực hành dự án LRS"
Cohesion: 0.24
Nodes (16): Biểu mẫu CAR DEV-CAR-FM-01.01, Biểu mẫu testcase DEV-TEST-FM-01.01, Bộ ví dụ thực hành theo loại việc A–D, Căn cứ để đối chiếu kết quả, F6 - Tự thực hành 1 - dựng thử một skill, Đối chiếu kết quả rồi đọc lại hướng dẫn, Dự án giả lập LRS, Dựng thử skill để học (+8 more)

### Community 7 - "Ba tầng tài khoản AI"
Cohesion: 0.27
Nodes (14): Ba tầng tài khoản AI, ChatGPT Pro, Claude Max, Copilot Pro / Max, 02 - Dữ liệu của bạn đi đâu — ba tầng tài khoản, Dữ liệu bị dùng để huấn luyện mô hình, Gói AI trả phí cá nhân, Google AI Ultra (+6 more)

### Community 8 - "Kiểm chứng kết quả AI"
Cohesion: 0.26
Nodes (13): Ba chỗ AI hay sai: con số, tên riêng, trích dẫn, Bốn bước kiểm chứng trước khi dùng, Căn cứ đáng tin (REQ, quy định, docs, DB), Chạy thử code để kiểm, Kiểm chứng kết quả AI trước khi dùng, Giả định ngầm của AI, Hallucination: AI tự tin bịa, Sai lầm: hỏi AI để kiểm AI (+5 more)

## Knowledge Gaps
- **16 isolated node(s):** `Lớp text ẩn dưới ô đen PDF`, `Trưởng phòng / người phụ trách ATTT dự án`, `AI dịch nháp tài liệu Việt–Nhật`, `AI viết commit và báo cáo`, `AI hỗ trợ review code` (+11 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 18 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Mười dấu hiệu skill tốt, skill xấu` connect `Skill tốt và skill xấu` to `Đọc skill và xử lý lỗi`, `Từ prompt đến skill`, `Bộ thực hành dự án LRS`?**
  _High betweenness centrality (0.145) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Che dữ liệu (data masking)` (e.g. with `Phần lớn câu hỏi AI không cần dữ liệu thật` and `Ẩn dữ liệu nhạy cảm`) actually correct?**
  _`Che dữ liệu (data masking)` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Lớp text ẩn dưới ô đen PDF`, `Trưởng phòng / người phụ trách ATTT dự án`, `AI dịch nháp tài liệu Việt–Nhật` to the rest of the system?**
  _16 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Đọc skill và xử lý lỗi` be split into smaller, more focused modules?**
  _Cohesion score 0.0763888888888889 - nodes in this community are weakly interconnected._
- **Why does `Tài khoản AI công ty cấp (Team/Enterprise)` connect `Ba tầng tài khoản AI` to `Bảo mật khi dùng AI`, `Từ prompt đến skill`, `Giao việc và chia bước`?**
  _High betweenness centrality (0.126) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `Kiểm chứng kết quả AI` (e.g. with `Kiểm điểm nối: đúng, đủ, đúng hướng` and `Người dùng kiểm chứng kết quả trước khi dùng`) actually correct?**
  _`Kiểm chứng kết quả AI` has 3 INFERRED edges - model-reasoned connections that need verification._
- **Should `Bảo mật khi dùng AI` be split into smaller, more focused modules?**
  _Cohesion score 0.06533575317604355 - nodes in this community are weakly interconnected._