# TEAM — Lab 25 Vision Agent

- **Tên nhóm:** LeNguyenHoangSon-2A202603686 (làm cá nhân, khớp `group_name` trong `submission/group_info.json`)
- **Level/lớp:** Level 3, Track 3A, lớp H210
- **Link repo nhóm:** https://github.com/SonLNH19/K5-L3A-Track3-Day25-LeNguyenHoangSon-2A202603686-VisionAgent
- **Commit SHA (bài chính + bonus):** `52c97da69184720467f352435fd32567a8ec0053`

> Thông tin thành viên ở đây khớp `submission/group_info.json` và mục 0 của `submission/report.md` (họ tên, MSSV, vai trò).
> Repo là public: chỉ ghi họ tên và MSSV, **không** ghi số điện thoại, email, địa chỉ.

# Thành viên

| STT | Họ và tên | MSSV | Vai trò | Đóng góp chính |
|---|---|---|---|---|
| 1 | Lê Nguyễn Hoàng Sơn | 2A202603686 | Infra & Sweep Lead, Data & Probe Lead, Core Pipeline Lead, Stress Test & QA Lead | Làm cá nhân toàn bộ bài: host Qwen3-VL-4B trên Colab T4, bộ ảnh và gold box, geometry/probe/converter, sweep, enforce_consistency, main/overlay, DEFENDED_SYSTEM_PROMPT, stress test, report |

Bài lab được thiết kế cho nhóm 3–4 người; bài này do một người thực hiện (đã được coach đồng ý cho làm cá nhân ngày 2026-12-11) nên một thành viên đảm nhận cả 4 vai trò.

# Cá nhân

## LeNguyenHoangSon-2A202603686

- Vai trò: Infra & Sweep Lead, Data & Probe Lead, Core Pipeline Lead, Stress Test & QA Lead (làm cá nhân)
- Phần đã làm (file / commit): `src/lab25/geometry.py`, `src/lab25/probe.py`, `src/lab25/sweep.py`, `src/lab25/overlay.py`, `src/lab25/pipeline.py`, `src/lab25/prompts.py`, `submission/converter.py`, 13 ảnh trong `submission/images/` và `submission/gold.jsonl`, chạy notebook Colab và các bước probe/sweep/main/stress, `submission/report.md`. Có dùng trợ lý AI hỗ trợ viết code.
- Điều đã hiểu được: toạ độ phải đo trên chính endpoint, probe ra norm1000/xyxy rồi mới điền converter, IoU thấp ở probe là do model khoanh hẹp hơn gold chứ không phải sai quy ước. Decision đúng chưa chắc bằng chứng đúng, main approve đúng cả 3 mà dmg_01 với pod_01 box ôm nguyên thùng, nguyên tờ phiếu, strict joint còn 1/3. Tăng max_pixels không cứu được box khi lỗi nằm ở grounding, sweep 4 mức đều ra cùng một box. Bộ dò injection riêng chặn cả 3 ảnh nhưng chậm thêm hơn 3 giây mỗi ảnh, N=3 thì CI rộng, chỉ để tham khảo.
- Khó khăn và cách xử lý: Colab hết lượt GPU giữa chừng, phải chạy lại notebook ở chỗ khác rồi lấy URL và key mới. robe lần đầu converter báo lỗi do chưa điền scale/order, đọc convention_probe.json rồi điền và chạy lại. Không có bạn cùng nhóm nên hỏi labcoach xin làm cá nhân, đảm nhận 4 vai trò, chạy xong bước nào commit trace bước đó để khỏi gãy hash chain.