# HLD Outline – VNPT SRv6 Aggregation & Access + Cell-Site Router

- Dự án: vnpt-srv6 | Phase: HLD | Tài liệu: HLD
- Lượt: Agent 2 lượt 1 (2026-12-19); lượt 2 cập nhật sau Gate 1 (2026-12-19) – đưa gate1_answers Q-22..Q-27, Q-30 vào outline, thêm 13.2 PoC trước LLD, bổ sung rủi ro R-21..R-27 cho decision mức tiêu chí/TBD
- Packs: sp-core-sr v0.1 (chương 6.1), common-mgmt-ops v0.1 (chương 11)
- Khung: common/hld_framework.md
- Decision Log: 03-design/decision_log.yaml (DD-01..DD-21) | Câu hỏi mở: 03-design/open_questions.yaml
- Quy ước nguồn: S-xx theo 02-research/source_registry.yaml; S-01, S-02 coi là tier A (whitelist đã cập nhật). INT-01 = 00-input/internal/feature-support-confirmation.md (tier internal).
- Phạm vi lượt này: transport SRv6. Dịch vụ chỉ một section nguyên tắc (6.1.8). VN-2 chỉ điểm handoff. Timing ngoài phạm vi.
- Quy ước tên instance trong outline: AGG-ACC (domain Aggregation & Access), CELL-SITE (domain Cell-Site Router). Tên node dạng `<role>-<số>` (AGG-1/2, UPE-1..5, UPEB-1/2, CSG-1/2) chỉ là nhãn tạm, tên thật theo quy ước VNPT (LLD).

---

### 1 Thông tin tài liệu
- Mục tiêu: Phiên bản, lịch sử, người duyệt, phạm vi tài liệu.
- Ý chính: HLD v0.x cho transport SRv6 uSID greenfield; ghi rõ ngoài phạm vi (VN-2, timing, Internet, migration, thiết kế dịch vụ chi tiết); tài liệu chỉ ở mức HLD, địa chỉ từng node và cấu hình thuộc LLD.
- Sơ đồ: không.
- Decisions: –
- Nguồn: –
- Yêu cầu: CON-05, CON-04
- Dữ liệu còn thiếu: người duyệt phía VNPT, mốc thời gian (Q-13).

### 2 Tóm tắt điều hành
- Mục tiêu: Tóm tắt mục tiêu, kiến trúc và quyết định chính trong 1 trang.
- Ý chính:
  - SRv6 uSID F3216 trên ASR 9010 (gen 5) và N540X-16Z8Q2C-D, IOS-XR 24.2.21 [DD-01, DD-02].
  - 2 IS-IS instance (AGG-ACC, CELL-SITE), uPE biên chạy cả hai [DD-03].
  - Liên domain theo Cisco CST SRv6: summary locator theo algorithm + redistribution có policy/tag + UPA; ODN qua SR-PCE cho SLA liên domain [DD-05, DD-10].
  - TI-LFA + microloop avoidance; Flex-Algo 128 low-latency, 129/130 disjoint [DD-07, DD-08, DD-09].
  - IP plan ULA phân cấp theo chức năng/algorithm/domain/node [DD-06].
  - PoC trên 24.2.21 là điều kiện trước LLD (13.2); rủi ro chính (chương 14).
- Sơ đồ: hình tổng quan rút gọn từ SR-D-01.
- Decisions: DD-01, DD-02, DD-03, DD-05, DD-06, DD-07, DD-08, DD-09, DD-10
- Nguồn: S-01, S-03, S-10
- Yêu cầu: FR-01, FR-04, FR-08, FR-12, FR-13, FR-14
- Dữ liệu còn thiếu: không.

### 3 Yêu cầu, giả định, ràng buộc
- Mục tiêu: Tham chiếu Requirement Register, giả định và ràng buộc đã chốt ở Gate 0.
- Ý chính:
  - Bảng FR-01..FR-16, CON-01..CON-12 (tham chiếu 01-requirements/requirement_register.yaml).
  - Giả định A-01..A-10; A-05, A-09, A-10 còn chờ xác nhận (Q-21).
  - Không có NFR định lượng (hội tụ, SLA, băng thông) – ghi TBD, không tự đặt (CON-04, A-10).
  - Ngoài phạm vi: VN-2 (chỉ handoff), PTP/SyncE, Internet, migration, thiết kế dịch vụ chi tiết.
- Sơ đồ: không.
- Decisions: –
- Nguồn: –
- Yêu cầu: tất cả; nhấn mạnh CON-04, CON-09, CON-10, CON-11
- Dữ liệu còn thiếu: Q-21.

### 4 Hiện trạng
- Mục tiêu: Không áp dụng.
- Ý chính: Greenfield (Gate 0 Q-01); không có mạng hiện hữu trong phạm vi.
- Sơ đồ: không.
- Decisions: DD-01
- Nguồn: –
- Yêu cầu: FR-08
- Dữ liệu còn thiếu: không.

### 5 Kiến trúc tổng thể
#### 5.1 Các lớp và vai trò node
- Mục tiêu: Mô tả lớp aggregation, access (uPE), cell-site và vai trò từng node.
- Ý chính:
  - AGG (2, ASR 9010): điểm tập trung, điểm handoff tới VN-2, ứng viên cấp BGP-LS cho AGG-ACC.
  - uPE (5, ASR 9010): PE access trên 2 ring.
  - uPE biên (2, ASR 9010): node border thuộc cả 2 instance, điểm summarize/redistribute.
  - CSG (2, N540X-16Z8Q2C-D): PE cell-site trên ring khép tại 2 uPE biên.
  - SR-PCE (2, sản phẩm TBD) và RR (≥2, vị trí TBD) – thành phần control plane.
- Sơ đồ: SR-D-01 Topology vật lý (mọi vai trò, 2 ring AGG-ACC, link trực tiếp AGG-1 - AGG-2, ring CELL-SITE, link UPEB-1 - UPEB-2, platform, link tới VN-2).
- Decisions: DD-01, DD-04, DD-10, DD-11
- Nguồn: S-03, S-10, S-16, S-21, INT-01, Gate 1 Q-26
- Yêu cầu: FR-02, FR-07, FR-16, CON-01, CON-02, CON-06, CON-07
- Dữ liệu còn thiếu: tốc độ link (Q-08).

#### 5.2 Domain và điểm giao tiếp
- Mục tiêu: Chỉ ra ranh giới 2 domain và các điểm giao tiếp.
- Ý chính:
  - Giao tiếp AGG-ACC <-> CELL-SITE: tại UPEB-1, UPEB-2 (2 node border, không SPOF – SR-RC-08).
  - Giao tiếp ra ngoài phạm vi: AGG-1 -> PE VN-2 #1, AGG-2 -> PE VN-2 #2 (chỉ handoff).
  - Giao tiếp control plane: PCEP tới SR-PCE, BGP-LS tới SR-PCE, BGP tới RR.
- Sơ đồ: SR-D-02 (tham chiếu, chi tiết ở 6.1.2).
- Decisions: DD-03, DD-05, DD-13
- Nguồn: S-01, S-05, S-12
- Yêu cầu: FR-04, FR-06, FR-15, CON-09
- Dữ liệu còn thiếu: vị trí SR-PCE/RR (Q-18, DD-11).

### 6 Thiết kế chi tiết theo domain

## 6.1 Thiết kế SR transport (pack sp-core-sr)

### 6.1.1 Kiến trúc transport và phân vai node
- Mục tiêu: Chốt data plane, platform theo vai trò và topology ring.
- Ý chính:
  - Data plane duy nhất SRv6 uSID; không MPLS/LDP [DD-01].
  - Bảng vai trò – platform – release – instance tham gia (AGG/uPE: AGG-ACC; uPE biên: cả hai; CSG: CELL-SITE).
  - Bảng xác nhận hỗ trợ tính năng theo platform: cột tier A (S-03, S-04, S-10, S-11) và cột INT-01; đánh dấu điểm chỉ có xác nhận internal.
  - Topology: 2 ring AGG-ACC dùng chung cặp AGG, khép qua link trực tiếp AGG-1 - AGG-2 (thuộc AGG-ACC – Gate 1 Q-26); 1 ring CELL-SITE UPEB-1 - CSG-1 - CSG-2 - UPEB-2 khép kín trong CELL-SITE bằng link UPEB-1 - UPEB-2 (thuộc cả 2 instance – Gate 1 Q-22) [DD-04].
  - Link AGG-1 - AGG-2 là đoạn chung của 2 ring AGG-ACC – ghi lưu ý SRLG nếu đi chung cáp/duct (Q-15).
  - Không dùng tính năng release 24.3.1/24.4.1 (24.2.21 là service pack – S-16-E02, S-18-E02).
- Sơ đồ: SR-D-01.
- Decisions: DD-01, DD-04
- Nguồn: S-01, S-03, S-10, S-16, S-17, S-18, S-21, INT-01, Gate 1 Q-22, Q-26
- Yêu cầu: FR-01, FR-02, FR-07, FR-08, FR-16, CON-01, CON-02, CON-06, CON-07, CON-08
- Dữ liệu còn thiếu: PID line card và loại RSP (không chặn – INT-01 xác nhận gen 5).

### 6.1.2 Thiết kế IGP và ranh giới domain
- Mục tiêu: Cấu trúc IS-IS 2 instance và vai trò node border.
- Ý chính:
  - Instance AGG-ACC (AGG + uPE + uPE biên) và CELL-SITE (CSG + uPE biên); instance-id duy nhất mỗi instance [DD-03].
  - Mỗi instance chạy Level-2-only (Gate 1 Q-25); không có route leaking L1/L2, trao đổi prefix giữa domain chỉ qua redistribution tại uPE biên.
  - uPE biên: 2 instance trên cùng loopback (S-05-E06), NET riêng mỗi instance (S-15-E01), AD khác nhau giữa 2 instance (S-09-E04).
  - Link UPEB-1 - UPEB-2 tham gia cả 2 instance (Gate 1 Q-22; S-09-E02) – ring CELL-SITE khép kín trong IGP; prefix link không redistribute.
  - Link AGG-1 - AGG-2 chỉ thuộc AGG-ACC (Gate 1 Q-26).
  - Metric style, overload bit, hello/timer, metric từng instance trên link dùng chung: nguyên tắc ở HLD, giá trị ở LLD.
- Sơ đồ: SR-D-02 IGP domain (ranh giới instance, node border, link UPEB-1 - UPEB-2 đánh dấu thuộc 2 instance, link AGG-1 - AGG-2 trong AGG-ACC).
- Decisions: DD-03, DD-04
- Nguồn: S-01, S-02, S-05, S-09, S-12, S-15, Gate 1 Q-22, Q-25, Q-26
- Yêu cầu: FR-03, FR-15, FR-02, FR-16
- Dữ liệu còn thiếu: không (kiểm chứng multi-instance + link dùng chung trong PoC – 13.2).

### 6.1.3 Segment Routing / SRv6
- Mục tiêu: Định dạng SID và behavior SRv6 theo vai trò.
- Ý chính:
  - uSID F3216 thống nhất toàn mạng; locator /48; một UCF format duy nhất (S-03-E04) [DD-02].
  - NCS 540: bật hw-module profile micro-segment f3216 và reload trước khi cấu hình (S-10-E02, S-10-E03).
  - Behavior transport: uN (node), uA (adjacency, dùng cho TI-LFA/TE) – danh sách behavior uSID theo S-03-E15, Agent 3 trích đúng tên từ section này; uB6 Insert.Red (binding SID cho SRv6-TE – S-10-E17, S-11-E02).
  - Behavior dịch vụ chỉ liệt kê, chi tiết ở 6.1.8: uDT4/uDT6/uDT46, uDX2, uDT2U/uDT2M.
  - Ngân sách SID: ASR 9000 H-Insert 12 / H-Encaps 3 (S-03-E19, S-03-E20); NCS 540 ví dụ 3/3 (S-10-E14/E15) – rủi ro R-01.
  - Quan hệ uSID (Cisco) và NEXT-CSID (RFC 9800 – S-25).
- Sơ đồ: bảng/hình cấu trúc uSID carrier (block 32 + uSID 16 x n).
- Decisions: DD-01, DD-02
- Nguồn: S-01, S-03, S-10, S-11, S-19, S-23, S-25, INT-01
- Yêu cầu: FR-08, CON-07, CON-08
- Dữ liệu còn thiếu: Q-29 (độ sâu SID trên N540X).

### 6.1.4 Quy hoạch địa chỉ và locator
- Mục tiêu: Quy tắc phân cấp IP plan và khối tổng (không có địa chỉ từng node).
- Ý chính:
  - ULA, khối ví dụ fdbb::/16; khối thật chốt ở LLD (Q-14) [DD-06].
  - Bảng khối chức năng: SRv6 /24 (chỉ SRv6 – S-01-E19); loopback /24 riêng, ngoài locator (Gate 1 Q-24); link /24; quản trị /24 (dự phòng, Q-09); IPv4 TBD.
  - SRv6: mỗi algorithm một uSID block /32 (Algo 0/128/129/130); node uSID 16 bit = domain-id 8 bit + node-id 8 bit (S-01-E20); summary /40 theo domain theo algorithm (S-01-E16); locator node /48.
  - Ví dụ summary: Algo 0 AGG-ACC fdbb:0:100::/40, Algo 0 CELL-SITE fdbb:0:200::/40, Algo 128 AGG-ACC fdbb:1:100::/40.
  - Loopback/link: /40 mỗi domain; loopback summarize tại uPE biên; link không redistribute.
  - uPE biên lấy locator/loopback từ domain AGG-ACC; trong CELL-SITE đến được qua summary AGG-ACC do 2 uPE biên quảng bá (Gate 1 Q-27, DD-05).
  - Đối chiếu giới hạn: ≤8 locator/node (dùng 4), ≤64 block (dùng 4), block ≤40 bit (dùng 32), byte general-use = 0 trên NCS (S-01-E21).
  - Quy tắc dải node-id theo vai trò và kiểm tra không chồng dải local uSID: LLD.
- Sơ đồ: SR-D-03 Locator và summarization (khối theo domain/algorithm, điểm summarize tại uPE biên).
- Decisions: DD-06, DD-02
- Nguồn: S-01, S-03, S-07, S-10, S-19, Gate 1 Q-24, Q-27
- Yêu cầu: FR-05, CON-12, FR-08, FR-13
- Dữ liệu còn thiếu: Q-14 (khối thật, IPv4, AS), Q-17 (định cỡ).

### 6.1.5 Kết nối giữa các domain
- Mục tiêu: Cơ chế reachability end-to-end giữa AGG-ACC và CELL-SITE theo tài liệu official Cisco (CON-03).
- Ý chính:
  - Dẫn chiếu thiết kế: Cisco Converged SDN Transport SRv6 HLD (S-01) và config guide cisco.com 24.x (S-03, S-05, S-09, S-10, S-12).
  - Tại UPEB-1/2: summary locator theo từng algorithm /40 và summary loopback, redistribute hai chiều [DD-05].
  - Route-policy với prefix-set + tag; chặn quảng bá ngược về domain gốc (S-01-E09, S-01-E10, S-03-E11).
  - UPA (adv-unreachable) trên summary; prefix UPA redistribute qua ranh giới (S-01-E12, S-05-E01).
  - ODN qua SR-PCE cho dịch vụ cần SLA liên domain (DD-10).
  - Locator/loopback uPE biên trong CELL-SITE: theo khuyến nghị CST – nằm trong summary AGG-ACC (theo algorithm) và summary loopback mà cả 2 uPE biên quảng bá vào CELL-SITE kèm UPA (Gate 1 Q-27; S-01-E05, S-01-E08); hệ quả đường CSG -> UPEB-x có thể vào qua uPE biên kia (R-17).
  - Link UPEB-1 - UPEB-2 thuộc cả 2 instance: policy chặn quảng bá ngược qua cùng link ở instance kia (R-12).
  - Hành vi khi lỗi: mất 1 uPE biên; mất link UPEB-1 - UPEB-2 (ảnh hưởng đồng thời 2 instance); mất PE đích trong domain kia (UPA); split ring cell-site.
  - Phân tích loop khi redistribute 2 điểm, 2 chiều.
  - Kiểm chứng trên 24.2.21: PoC trước LLD (13.2).
- Sơ đồ: SR-D-03 (điểm summarize) và SR-D-04 (luồng end-to-end).
- Decisions: DD-05, DD-03, DD-06, DD-10
- Nguồn: S-01, S-02, S-03, S-04, S-05, S-09, S-10, S-12, S-19, S-24, S-27, Gate 1 Q-22, Q-27, Q-30
- Yêu cầu: FR-04, FR-15, CON-03, FR-07
- Dữ liệu còn thiếu: kết quả PoC (13.2) cho R-02, R-03, R-17.

### 6.1.6 Bảo vệ và hội tụ
- Mục tiêu: Cơ chế bảo vệ trong từng domain và qua ranh giới.
- Ý chính:
  - TI-LFA SRv6 trên mọi interface transport, mọi algorithm; link protection mặc định [DD-07].
  - Cả 2 instance two-connected sau Gate 1: ring CELL-SITE khép qua link UPEB-1 - UPEB-2 (Q-22), ring AGG-ACC khép qua link AGG-1 - AGG-2 (Q-26).
  - Trong plane Flex-Algo 129/130 có thể không có backup TI-LFA – chấp nhận, ghi R-14 (Gate 1 Q-23); test PoC.
  - Node/SRLG protection cần tiebreaker – chưa chốt (Q-15).
  - Microloop avoidance SR (S-19-E08).
  - ODN dùng protected segments (S-04-E09).
  - Qua ranh giới: UPA + chuyển mạch tại PE đầu vào (S-01-E14); không có TI-LFA xuyên instance (R-08).
  - Phát hiện lỗi link: BFD mức tiêu chí/TBD (R-22) [DD-15].
  - Mục tiêu hội tụ: TBD.
- Sơ đồ: SR-D-05 Bảo vệ khi lỗi (primary/backup TI-LFA cho 1 link và 1 node điển hình trên ring AGG-ACC và ring CELL-SITE; thể hiện backup qua link AGG-1 - AGG-2 và qua link UPEB-1 - UPEB-2 trong CELL-SITE; ca lỗi link AGG-1 - AGG-2).
- Decisions: DD-07, DD-15, DD-05
- Nguồn: S-01, S-03, S-04, S-05, S-10, S-14, S-19, S-26, INT-01, Gate 1 Q-22, Q-23, Q-26
- Yêu cầu: FR-12, FR-16
- Dữ liệu còn thiếu: Q-15, Q-29, nguồn BFD (Q-32).

### 6.1.7 Flex-Algo và SR-TE/ODN/PCE
- Mục tiêu: Đường low-latency, đường disjoint và SR-TE ODN với SR-PCE.
- Ý chính:
  - Bảng algorithm: Algo 0 (IGP), 128 (delay – low-latency), 129/130 (affinity – plane disjoint A/B) [DD-08, DD-09].
  - FAD giống hệt trên mọi node của 2 instance (S-07-E03); summary theo algorithm (DD-05).
  - Đo delay link trên mọi link (R-09, Q-28).
  - Disjoint kết hợp (Gate 1 Q-23): Flex-Algo dual-plane 129/130 cho cặp dịch vụ; SR-PCE tính disjoint giữa các head-end khác nhau.
  - Quy tắc tô màu link 2 nửa ring, xét link AGG-1 - AGG-2 và UPEB-1 - UPEB-2; trade-off bảo vệ trong plane đã chấp nhận (R-14).
  - ODN SRv6: chỉ PCE-delegated; không head-end computed, không PCE-initiated (S-04-E03/E05/E06) [DD-10].
  - 2 SR-PCE; BGP-LS instance-id mỗi IS-IS instance; ≥2 node cấp BGP-LS mỗi instance.
  - Bảng ánh xạ color -> ý định SLA (low-latency, disjoint) -> cơ chế (AS tới Flex-Algo hay ODN qua PCE). Giá trị color cụ thể ở LLD.
  - Fallback khi PCE mất (R-05).
- Sơ đồ: SR-D-06 Flex-Algo / SR-TE (plane theo algorithm, vị trí PCE, phiên BGP-LS/PCEP).
- Decisions: DD-08, DD-09, DD-10
- Nguồn: S-01, S-02, S-03, S-04, S-06, S-07, S-10, S-11, S-13, S-17, INT-01, Gate 1 Q-23
- Yêu cầu: FR-13, FR-14, FR-04
- Dữ liệu còn thiếu: Q-18 (PCE), Q-28, Q-31 (xác minh Cisco + PoC 13.2).

### 6.1.8 BGP overlay, Route Reflector và nguyên tắc dịch vụ
- Mục tiêu: Section duy nhất về dịch vụ – chỉ nguyên tắc (Gate 0 Q-16).
- Ý chính:
  - BGP SRv6 services; RR ≥2 ở 2 failure domain, PE peer bằng loopback [DD-11 – mức nguyên tắc/TBD, R-21].
  - Behavior theo loại dịch vụ: L3VPN Mobile backhaul/doanh nghiệp – uDT4/uDT6 per-VRF hoặc uDT46; EVPN VPWS – uDX2; EVPN ELAN – uDT2U/uDT2M [DD-14].
  - SID dịch vụ từ locator Algo 0 hoặc Flex-Algo theo SLA; steering theo color.
  - Ghi rõ: chi tiết dịch vụ để lượt sau; chưa có pack sp-services-vpn (Pack Update Proposal).
- Sơ đồ: không bắt buộc (có thể dùng lại SR-D-04).
- Decisions: DD-11, DD-14
- Nguồn: S-03, S-10, S-23, INT-01
- Yêu cầu: FR-09, FR-10, FR-11
- Dữ liệu còn thiếu: Q-20, Q-14 (AS), nguồn RR/BGP SRv6 services (Q-32); R-07 (uDT46/ELAN trên NCS 540 chỉ có INT-01).

### 6.1.9 MTU
- Mục tiêu: Nguyên tắc MTU transport.
- Ý chính:
  - Một MTU thống nhất mọi link transport, gồm link liên domain [DD-12].
  - Công thức tiêu chí: MTU dịch vụ lớn nhất + 40 byte IPv6 + SRH khi chèn (S-03-E29).
  - Không dựa vào PMTUD cho L2VPN (S-10-E23).
  - Giá trị: TBD.
- Sơ đồ: không.
- Decisions: DD-12
- Nguồn: S-03, S-10
- Yêu cầu: FR-08, FR-10
- Dữ liệu còn thiếu: Q-19.

### 6.1.10 Giao tiếp với mạng ngoài phạm vi
- Mục tiêu: Ghi điểm handoff tới VN-2.
- Ý chính:
  - AGG-1 – PE VN-2 #1; AGG-2 – PE VN-2 #2; không thiết kế interworking [DD-13].
  - Không quảng bá khối SRv6/loopback/link ra VN-2; liên quan lọc biên [DD-16].
- Sơ đồ: thể hiện trên SR-D-01.
- Decisions: DD-13, DD-16
- Nguồn: –
- Yêu cầu: CON-09, FR-06, CON-11
- Dữ liệu còn thiếu: A-09 (Q-21).

### 7 Luồng lưu lượng và dịch vụ đầu-cuối
#### 7.1 Luồng transport Algo 0 CSG -> AGG/uPE (liên domain)
- Mục tiêu: Minh họa reachability end-to-end qua summary.
- Ý chính: CSG encap uSID tới locator đích thuộc summary AGG-ACC; uPE biên forward theo longest-prefix-match (S-03-E13); chiều ngược lại qua summary CELL-SITE.
- Sơ đồ: SR-D-04 Luồng end-to-end giữa domain.
- Decisions: DD-05, DD-02
- Nguồn: S-01, S-03, S-19
- Yêu cầu: FR-04, FR-09, FR-10, FR-11
- Dữ liệu còn thiếu: không.

#### 7.2 Luồng low-latency và disjoint
- Mục tiêu: Minh họa steering tới Flex-Algo 128 và 129/130.
- Ý chính: SID dịch vụ cấp từ locator Flex-Algo; đường đi theo topology algorithm qua summary algorithm; cặp dịch vụ disjoint đi 2 plane 129/130, disjoint giữa head-end khác nhau qua SR-PCE (Gate 1 Q-23).
- Sơ đồ: SR-D-06.
- Decisions: DD-08, DD-09, DD-10
- Nguồn: S-01, S-07, S-10, Gate 1 Q-23
- Yêu cầu: FR-13
- Dữ liệu còn thiếu: Q-28 (đo delay N540X).

#### 7.3 Luồng ODN qua SR-PCE
- Mục tiêu: Minh họa ODN: route BGP có color -> head-end tạo policy -> delegate PCE -> segment list liên domain.
- Ý chính: chuỗi sự kiện; phụ thuộc PCE; fallback.
- Sơ đồ: SR-D-04 (biến thể ODN).
- Decisions: DD-10
- Nguồn: S-01, S-04, S-11
- Yêu cầu: FR-14
- Dữ liệu còn thiếu: Q-18, Q-31.

#### 7.4 Điểm handoff VN-2
- Mục tiêu: Chỉ ghi vị trí handoff.
- Ý chính: lưu lượng dịch vụ ra ngoài phạm vi đi qua AGG-1/AGG-2 (A-09); phương thức TBD lượt sau.
- Sơ đồ: không.
- Decisions: DD-13
- Nguồn: –
- Yêu cầu: FR-06, CON-09
- Dữ liệu còn thiếu: Q-21.

### 8 Bảo mật
- Mục tiêu: Nguyên tắc bảo vệ biên SRv6, control plane, management plane.
- Ý chính:
  - Lọc gói có đích thuộc khối SRv6/loopback/link tại interface AGG hướng VN-2; không quảng bá khối nội bộ [DD-16].
  - Bảo vệ control/management plane; xác thực IS-IS/BGP (mức độ chờ Q-12).
  - Lưu ý: N540X-16Z8Q2C-D không nằm trong danh sách biến thể NCS 540 không cho SRv6 + IPv6 ACL cùng tồn tại (S-10-E05).
- Sơ đồ: không bắt buộc.
- Decisions: DD-16
- Nguồn: S-10
- Yêu cầu: CON-09, CON-11
- Dữ liệu còn thiếu: Q-12, nguồn tier A/B (Q-32).

### 9 High availability và failure domain
- Mục tiêu: Bảng failure domain và hành vi khi lỗi.
- Ý chính: bảng sự cố -> cơ chế -> kết quả:
  - Link trên ring AGG-ACC / CELL-SITE -> TI-LFA [DD-07].
  - Node uPE/CSG -> TI-LFA (link protection mặc định; node protection chờ Q-15).
  - Một uPE biên -> uPE biên còn lại giữ summary; UPA cho locator của node lỗi [DD-05].
  - Một AGG -> AGG còn lại; handoff VN-2 còn 1 đường.
  - Link AGG-1 - AGG-2 -> 2 ring AGG-ACC vẫn liên thông qua nhau, TI-LFA chuyển sang đường dài hơn [DD-04].
  - Link UPEB-1 - UPEB-2 -> lỗi đồng thời ở cả 2 instance; TI-LFA mỗi instance tự xử lý [DD-04, DD-07].
  - Một SR-PCE -> PCE thứ hai; mất cả hai -> fallback Flex-Algo/Algo 0 [DD-10, R-05].
  - Một RR -> RR thứ hai [DD-11].
  - Lỗi kép trên cùng ring -> cô lập node giữa 2 điểm lỗi (ghi nhận).
  - Mục tiêu hội tụ/SLA: TBD.
- Sơ đồ: SR-D-05 (tham chiếu).
- Decisions: DD-05, DD-07, DD-10, DD-11, DD-15
- Nguồn: S-01, S-05, S-10, S-26
- Yêu cầu: FR-12, FR-15
- Dữ liệu còn thiếu: Q-15.

### 10 QoS và hiệu năng
- Mục tiêu: Nêu tiêu chí, chưa thiết kế.
- Ý chính: chưa có class dịch vụ, băng thông, tốc độ link -> TBD; tiêu chí cần thu thập (class Mobile backhaul, doanh nghiệp, EVPN; marking khi encap SRv6).
- Sơ đồ: không.
- Decisions: –
- Nguồn: –
- Yêu cầu: –
- Dữ liệu còn thiếu: Q-08.

### 11 Quản trị, giám sát, tự động hóa (pack common-mgmt-ops)
#### 11.1 Mạng quản trị (OOB / in-band)
- Mục tiêu: Mô hình quản trị.
- Ý chính: tiêu chí; hướng tạm OOB tại site AGG/uPE nếu có, CSG in-band qua management VRF kèm rủi ro [DD-17].
- Sơ đồ: MGMT-D-01 Mạng quản trị.
- Decisions: DD-17
- Nguồn: –
- Yêu cầu: CON-05
- Dữ liệu còn thiếu: Q-09.

#### 11.2 AAA và kiểm soát truy cập thiết bị
- Mục tiêu: AAA.
- Ý chính: 2 máy chủ AAA, fallback local; giao thức chờ Q-09 [DD-18].
- Sơ đồ: MGMT-D-02 (phần AAA).
- Decisions: DD-18
- Nguồn: –
- Yêu cầu: CON-05
- Dữ liệu còn thiếu: Q-09.

#### 11.3 Đồng bộ thời gian
- Mục tiêu: NTP cho thiết bị; PTP/SyncE ngoài phạm vi.
- Ý chính: NTP ≥2 nguồn độc lập; ghi rõ PTP/SyncE ngoài phạm vi (CON-10) [DD-19].
- Sơ đồ: MGMT-D-02 (phần NTP).
- Decisions: DD-19
- Nguồn: –
- Yêu cầu: CON-10
- Dữ liệu còn thiếu: Q-09.

#### 11.4 Giám sát, logging, telemetry
- Mục tiêu: Giám sát.
- Ý chính: tiêu chí; giám sát riêng SRv6 (delay Flex-Algo, SR policy, UPA) [DD-20].
- Sơ đồ: MGMT-D-02 (phần syslog/telemetry).
- Decisions: DD-20
- Nguồn: –
- Yêu cầu: CON-05, FR-14
- Dữ liệu còn thiếu: Q-10, Q-18.

#### 11.5 Tự động hóa và quản lý cấu hình
- Mục tiêu: Tự động hóa.
- Ý chính: tiêu chí [DD-21].
- Sơ đồ: không.
- Decisions: DD-21
- Nguồn: –
- Yêu cầu: CON-05
- Dữ liệu còn thiếu: Q-11.

#### 11.6 Sao lưu cấu hình và nâng cấp phần mềm
- Mục tiêu: Nguyên tắc (MGMT-RC-04).
- Ý chính: release cố định 24.2.21 (CON-08); quy trình sao lưu/nâng cấp chờ thông tin vận hành; lưu ý bước hw-module profile + reload trên NCS 540 khi dựng mới.
- Sơ đồ: không.
- Decisions: DD-02
- Nguồn: S-10
- Yêu cầu: CON-08
- Dữ liệu còn thiếu: Q-11.

### 12 Scale và tăng trưởng
- Mục tiêu: Đối chiếu mô hình với giới hạn platform.
- Ý chính:
  - Bảng: số node mỗi instance (AGG-ACC 9, CELL-SITE 4) so với khuyến nghị ≤2000 (S-01-E27).
  - Locator mỗi node 4/8; uSID block 4/64; Flex-Algo locator ≤8 (S-03-E06, S-10-E11).
  - Cấu trúc 255 domain x 255 node (S-01-E20).
  - SR policy, SID dịch vụ: TBD (Q-20).
  - N540X-16Z8Q2C-D: không có Verified Scalability Guide công khai -> R-10.
- Sơ đồ: không.
- Decisions: DD-02, DD-03, DD-06
- Nguồn: S-01, S-03, S-10, S-20
- Yêu cầu: FR-16, CON-06, CON-07
- Dữ liệu còn thiếu: Q-17, Q-20.

### 13 Chuyển đổi và triển khai theo giai đoạn
#### 13.1 Thứ tự dựng mới
- Mục tiêu: Không có migration (greenfield); chỉ ghi thứ tự dựng mới khuyến nghị.
- Ý chính: PoC đạt (13.2) -> LLD -> bật hw-module profile NCS 540 + reload; dựng IGP từng instance; redistribution/summary/UPA tại uPE biên; Flex-Algo + đo delay; SR-PCE/BGP-LS; RR (lượt dịch vụ).
- Sơ đồ: không.
- Decisions: DD-01, DD-02
- Nguồn: S-10
- Yêu cầu: FR-08
- Dữ liệu còn thiếu: không.

#### 13.2 PoC trước LLD (điều kiện bắt buộc)
- Mục tiêu: Kiểm chứng trên lab các điểm thiết kế chỉ dựa trên S-01 (kiểm chứng ở 7.8.1) hoặc chỉ có xác nhận internal (INT-01), trước khi viết LLD. Kiến trúc sư chốt PoC là điều kiện trước LLD (Gate 1 Q-30).
- Ý chính:
  - Phạm vi lab tối thiểu: ASR 9010 line card gen 5 + N540X-16Z8Q2C-D, IOS-XR 24.2.21; dựng thu nhỏ 2 instance AGG-ACC/CELL-SITE với 2 uPE biên, link UPEB-1 - UPEB-2 thuộc 2 instance, link AGG-1 - AGG-2; ≥1 SR-PCE.
  - Tiêu chí đạt/không đạt mỗi test do kiến trúc sư duyệt trong kế hoạch PoC; kết quả không đạt -> quay lại decision tương ứng trước LLD.
  - Danh sách test:

| ID | Nội dung test | Decision | Rủi ro / câu hỏi |
| --- | --- | --- | --- |
| PoC-01 | Summary locator /40 theo từng algorithm (Algo 0, 128, 129, 130) và summary loopback tại 2 uPE biên; redistribution 2 chiều giữa 2 IS-IS instance giữ nguyên algorithm trên 24.2.21; route-policy prefix-set/tag chặn quảng bá ngược (kể cả qua link UPEB-1 - UPEB-2 dùng chung) | DD-05, DD-06, DD-08, DD-09 | R-02, R-03, R-12 |
| PoC-02 | UPA (adv-unreachable) trên summary, redistribute qua ranh giới; PE đầu vào ở domain kia chuyển mạch khi PE đích/uPE biên lỗi | DD-05, DD-07 | R-03, R-08, R-18 |
| PoC-03 | Locator/loopback uPE biên đến được từ CSG qua summary AGG-ACC (Q-27); đường đi khi lỗi một uPE biên | DD-05, DD-06 | R-17 |
| PoC-04 | ODN SRv6 PCE-delegated từ CSG và từ uPE/AGG qua SR-PCE, đường inter-domain qua 2 instance (BGP-LS mỗi instance một instance-id); disjoint giữa 2 head-end khác nhau; hành vi policy khi mất 1 và cả 2 SR-PCE | DD-10, DD-09 | R-04, R-05, R-06, Q-31 |
| PoC-05 | TI-LFA SRv6 (link protection, microloop avoidance) trong từng instance cho Algo 0 và 128; TI-LFA trong dual-plane Flex-Algo 129/130 – xác nhận/đo mức mất backup trong plane | DD-07, DD-09 | R-14 |
| PoC-06 | Link delay measurement (performance measurement) trên N540X-16Z8Q2C-D cho Flex-Algo 128 metric delay | DD-08 | R-09, Q-28 |
| PoC-07 | Độ sâu SID trên N540X-16Z8Q2C-D: Max-H-Insert/Max-H-Encap thực tế, cách đếm SID/uSID; repair list TI-LFA dài nhất trên ring CELL-SITE và segment list ODN dài nhất từ CSG | DD-02, DD-07, DD-10 | R-01, Q-29 |
| PoC-08 | SR-PCE (sản phẩm/phiên bản dự kiến – Q-18) tính đường SRv6 multi-domain (đối chiếu S-06-E01 ghi MPLS data plane) | DD-10 | R-04, Q-31 |
| PoC-09 | Các điểm chỉ dựa trên INT-01: uSID F3216 + hw-module profile trên N540X, IS-IS multi-instance trên 2 platform, SRv6-TE/ODN trên N540X; uDT46/EVPN ELAN trên N540X (smoke test, chi tiết ở lượt dịch vụ) | DD-01, DD-02, DD-03, DD-10, DD-14 | R-06, R-07, R-19 |
| PoC-10 | Hành vi khi lỗi link UPEB-1 - UPEB-2 (ảnh hưởng đồng thời 2 instance) và link AGG-1 - AGG-2 | DD-04, DD-07 | R-12, R-14 |

- Sơ đồ: không bắt buộc (topology lab vẽ trong kế hoạch PoC).
- Decisions: DD-01, DD-02, DD-03, DD-04, DD-05, DD-06, DD-07, DD-08, DD-09, DD-10, DD-14
- Nguồn: Gate 1 Q-30; S-01-E01 (CST kiểm chứng 7.8.1); INT-01
- Yêu cầu: FR-04, FR-12, FR-13, FR-14, FR-15, CON-03, CON-08
- Dữ liệu còn thiếu: lịch và nguồn lực lab; sản phẩm SR-PCE (Q-18); tiêu chí đạt (kiến trúc sư duyệt); Q-28, Q-29, Q-31 song song xác minh với Cisco.

### 14 Rủi ro và câu hỏi mở
- Mục tiêu: Ghi gap còn lại theo chỉ đạo "chạy tiếp, ghi rủi ro"; không tự lấp số liệu.
- Ý chính – bảng rủi ro:

| ID | Rủi ro | Ảnh hưởng | Decision | Nguồn | Hướng xử lý |
| --- | --- | --- | --- | --- | --- |
| R-01 | Độ sâu SID trên N540X (ví dụ output Max-H-Insert/H-Encap 3 SID, không ghi model) | TI-LFA repair, SRv6-TE từ CSG | DD-02, DD-07, DD-10 | S-10-E14/E15 | Cisco xác nhận (Q-29) + PoC-07 |
| R-02 | Redistribution Flex-Algo giữa 2 IS-IS instance giữ algorithm chỉ có trong S-01 (không có trong config guide) | Low-latency/disjoint liên domain | DD-05, DD-08, DD-09 | S-01-E07/E15/E16 | PoC-01 (điều kiện trước LLD – Gate 1 Q-30) |
| R-03 | Thiết kế CST SRv6 kiểm chứng ở 7.8.1, dự án 24.2.21 | Toàn bộ giải pháp liên domain | DD-05 | S-01-E01 | PoC-01, PoC-02 (Gate 1 Q-30) |
| R-04 | Chương SR-PCE ASR 9000 ghi SR-PCE hỗ trợ MPLS data plane; chưa có tài liệu SR-PCE/Crosswork đúng phiên bản cho SRv6 | ODN, disjoint giữa head-end | DD-10, DD-09 | S-06-E01 | Q-18, Q-31 + PoC-04, PoC-08 |
| R-05 | SRv6-TE ASR 9000 chỉ PCE-delegated; PCE override không hỗ trợ SRv6; NCS 540 không lập trình CP không active | Phụ thuộc PCE, fallback | DD-10 | S-04-E03/E05/E06, S-06-E07, S-11-E01 | 2 PCE + fallback Flex-Algo; PoC-04 (mất PCE) |
| R-06 | SRv6-TE/ODN trên N540X: không có chương cấu hình riêng, chỉ ví dụ + INT-01 | CSG làm head-end ODN | DD-10 | S-11, INT-01 | PoC-04, PoC-09 |
| R-07 | uDT46/EVPN ELAN trên NCS 540 chỉ có INT-01 | Dịch vụ (lượt sau) | DD-14 | S-10, INT-01 | Lượt dịch vụ |
| R-08 | Không có TI-LFA xuyên ranh giới instance; dựa vào UPA | Hội tụ khi lỗi domain khác | DD-05, DD-07 | S-01-E14, S-05-E04 | Q-15; PoC-02 |
| R-09 | Link delay measurement trên N540X chưa có trích đoạn tier A | Flex-Algo 128 | DD-08 | S-17-E02 | Cisco xác nhận (Q-28) + PoC-06 |
| R-10 | Không có Verified Scalability Guide N540X 24.2.x | Định cỡ mở rộng | DD-06 | S-20 | Q-17 |
| R-11 | Tính năng 24.3.1/24.4.1 không dùng được | Giới hạn lựa chọn | DD-01 | S-16-E02, S-18-E02 | Đã loại trong thiết kế |
| R-12 | Redistribution 2 chiều tại 2 node border; link UPEB-1 - UPEB-2 thuộc cả 2 instance (Gate 1 Q-22) tăng khả năng quảng bá ngược | Loop nếu policy/tag sai | DD-05, DD-04 | S-01-E10, S-03-E11 | Review policy LLD; PoC-01, PoC-10 |
| R-13 | PMTUD SRv6 không hỗ trợ L2VPN trên NCS 540 | Drop gói L2 nếu MTU thiếu | DD-12 | S-10-E23 | Q-19 |
| R-14 | Plane disjoint 129/130 trên ring mất backup TI-LFA trong plane – kiến trúc sư chấp nhận trade-off (Gate 1 Q-23) | Bảo vệ dịch vụ disjoint | DD-09, DD-07 | S-13-E04 | Chấp nhận; giảm thiểu bằng cặp dịch vụ trên 2 plane / SR-PCE tính lại; PoC-05 |
| R-15 | Thiếu NFR: hội tụ, MTU, QoS, OOB/AAA, IPv4/AS, PCE | Nhiều giá trị TBD | nhiều | – | Q-08..Q-19 |
| R-16 | Thiết kế dịch vụ/RR hoãn; chưa có pack sp-services-vpn | FR-09..FR-11 chưa kiểm chứng đầy đủ | DD-11, DD-14 | – | Pack Update Proposal |
| R-17 | Locator/loopback uPE biên trong CELL-SITE đi qua summary AGG-ACC (chốt Gate 1 Q-27): đường CSG -> UPEB-x có thể vào qua uPE biên kia, phụ thuộc UPA khi uPE biên lỗi | Tối ưu đường tới uPE biên từ CSG | DD-05, DD-06 | S-01-E05, S-01-E08 | PoC-03 |
| R-18 | UPA của IOS XR có trước RFC 9929; mức tương thích chưa kiểm chứng | Chỉ interop (mạng thuần Cisco) | DD-05 | S-27 | Thấp, theo dõi |
| R-19 | Một số điểm hỗ trợ chỉ dựa trên xác nhận internal (INT-01) | Độ tin cậy bằng chứng | DD-01, DD-02, DD-03, DD-10, DD-14 | INT-01 | Lưu bản export Feature Navigator; PoC-09 |
| R-20 | DD-17 chỉ ở mức tiêu chí/TBD: mô hình quản trị chưa chốt; quản trị CSG in-band (nếu chọn) mất khi ring cell-site cô lập | Vận hành | DD-17 | – | Q-09 |
| R-21 | DD-11 chỉ ở mức nguyên tắc/TBD: vị trí RR, số AS chưa chốt; chưa có nguồn tier A/B cho BGP SRv6 services/RR | Overlay dịch vụ (lượt sau) | DD-11 | – | Q-14, lượt dịch vụ |
| R-22 | DD-15 chỉ ở mức tiêu chí/TBD: BFD chưa có nguồn tier A/B @24.2.21, danh sách link và timer chưa có | Phát hiện lỗi chậm trên link qua truyền dẫn trung gian | DD-15 | – | Q-08, Q-15 |
| R-23 | DD-16 chỉ ở mức nguyên tắc/TBD: chưa có chính sách lọc SRv6 biên, CoPP/LPTS, xác thực IGP/BGP; SRv6 + IPv6 ACL trên N540X chỉ suy ra từ S-10-E05 | Bảo mật biên AGG - VN-2 và control plane | DD-16 | S-10-E05 | Q-12 |
| R-24 | DD-18 chỉ ở mức tiêu chí/TBD: AAA chưa chốt giao thức/máy chủ | Kiểm soát truy cập thiết bị | DD-18 | – | Q-09 |
| R-25 | DD-19 chỉ ở mức tiêu chí/TBD: nguồn NTP chưa chốt; PTP/SyncE ngoài phạm vi | Tương quan log/telemetry; timing di động chưa thiết kế | DD-19 | – | Q-09; lượt/pack timing riêng |
| R-26 | DD-20 chỉ ở mức tiêu chí/TBD: chưa có hệ thống giám sát và KPI SRv6 (delay Flex-Algo, SR policy, UPA) | Phát hiện chậm lỗi redistribution/UPA | DD-20 | – | Q-10, Q-18 |
| R-27 | DD-21 chỉ ở mức tiêu chí/TBD: chưa chốt tự động hóa; cấu hình thủ công route-policy 2 uPE biên dễ sai | Liên quan R-12 | DD-21 | – | Q-11 |

- Decision chấp nhận ở mức tiêu chí/TBD tại Gate 1 (DD-11, DD-15..DD-21): phần TBD ghi trong từng decision, rủi ro tương ứng R-16, R-20..R-27.
- Câu hỏi mở: tham chiếu 03-design/open_questions.yaml. Q-22..Q-27, Q-30 đã đóng tại Gate 1; Q-28, Q-29, Q-31 còn mở (xác minh Cisco + PoC 13.2); Q-32 và Q-08..Q-21 từ Brief còn mở.
- Sơ đồ: không.
- Decisions: DD-11, DD-15..DD-21 (mức tiêu chí/TBD) và các DD có rủi ro theo bảng
- Nguồn: theo bảng
- Yêu cầu: CON-04
- Dữ liệu còn thiếu: như bảng.

### 15 Phụ lục
- Mục tiêu: Decision Log, Traceability, tài liệu tham chiếu, thuật ngữ.
- Ý chính: bảng DD-01..DD-21; ma trận traceability FR/CON -> section -> DD; danh sách S-01..S-27 và INT-01 với tier; bảng thuật ngữ (uSID, UCF, UPA, FAD, ODN, PCE...).
- Sơ đồ: không.
- Decisions: tất cả
- Nguồn: tất cả
- Yêu cầu: CON-03, CON-05
- Dữ liệu còn thiếu: không.

---

## Danh mục sơ đồ

| ID | Sơ đồ | Section | Nội dung tối thiểu |
| --- | --- | --- | --- |
| SR-D-01 | Topology vật lý | 5.1, 6.1.1 | 2 AGG, 5 uPE, 2 uPE biên, 2 CSG; 2 ring AGG-ACC khép qua link trực tiếp AGG-1 - AGG-2 (Gate 1 Q-26); 1 ring CELL-SITE khép qua link UPEB-1 - UPEB-2; link tới 2 PE VN-2; platform mỗi vai trò |
| SR-D-02 | IGP domain | 6.1.2 | Ranh giới AGG-ACC/CELL-SITE (Level-2-only mỗi instance), uPE biên chạy 2 instance, link UPEB-1 - UPEB-2 đánh dấu thuộc cả 2 instance (Q-22), link AGG-1 - AGG-2 thuộc AGG-ACC |
| SR-D-03 | Locator và summarization | 6.1.4, 6.1.5 | Khối /32 theo algorithm, /40 theo domain, điểm summarize + UPA tại uPE biên |
| SR-D-04 | Luồng end-to-end giữa domain | 7.1, 7.3 | CSG -> uPE biên -> AGG; biến thể ODN qua PCE |
| SR-D-05 | Bảo vệ khi lỗi | 6.1.6, 9 | Primary/backup TI-LFA cho link và node trên mỗi ring; backup qua link AGG-1 - AGG-2 và UPEB-1 - UPEB-2; ca lỗi link AGG-1 - AGG-2 |
| SR-D-06 | Flex-Algo / SR-TE | 6.1.7, 7.2 | Plane Algo 128/129/130, vị trí SR-PCE, phiên BGP-LS/PCEP |
| MGMT-D-01 | Mạng quản trị | 11.1 | OOB/in-band, management VRF – vẽ khi có Q-09 |
| MGMT-D-02 | Luồng dịch vụ quản trị | 11.2-11.4 | AAA, NTP, syslog, telemetry – vẽ khi có Q-09/Q-10 |

## Kiểm tra review_checks (tự đánh giá mức outline)

| Check | Trạng thái | Ghi chú |
| --- | --- | --- |
| SR-RC-01 | Một phần | Tier A + INT-01; R-01, R-06, R-07, R-09 còn mở – đưa vào PoC 13.2 |
| SR-RC-02 | Mở | Nguyên tắc có, giá trị TBD (Q-19) |
| SR-RC-03 | Đạt (mức HLD) | Phân cấp algorithm/domain/node, summarize /40 tại uPE biên |
| SR-RC-04 | Đạt | Dẫn chiếu S-01 + config guide; hành vi lỗi node border ở 6.1.5, 9 |
| SR-RC-05 | Một phần | TI-LFA mọi interface; node/SRLG chờ Q-15 |
| SR-RC-06 | Đạt (mức HLD) | FAD nhất quán, locator riêng, đo delay (R-09) |
| SR-RC-07 | Đạt (mức HLD) | 2 SR-PCE; sản phẩm TBD |
| SR-RC-08 | Đạt | 2 uPE biên |
| SR-RC-09 | Mở | DD-11 chấp nhận mức nguyên tắc/TBD tại Gate 1 (R-21) |
| SR-RC-10 | Một phần | Giới hạn chung có; N540X không có VSG (R-10) |
| MGMT-RC-01..05 | Mở | Chờ Q-09..Q-12 |
