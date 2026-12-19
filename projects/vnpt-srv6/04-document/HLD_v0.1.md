# HLD – VNPT SRv6 Aggregation & Access + Cell-Site Router

| Mục | Giá trị |
| --- | --- |
| Dự án | vnpt-srv6 |
| Loại tài liệu | High Level Design (HLD) |
| Phiên bản | v0.1 (bản nháp, chờ review) |
| Ngày | 2026-12-19 |
| Cơ sở | Outline HLD đã duyệt Gate 1; Decision Log DD-01..DD-21 (approved) |
| Packs | sp-core-sr v0.1 (chương 6.1), common-mgmt-ops v0.1 (chương 11) |

## Lịch sử phiên bản

| Phiên bản | Ngày | Người viết | Nội dung thay đổi | Comment review đã xử lý |
| --- | --- | --- | --- | --- |
| v0.1 | 2026-12-19 | Agent 3 (Technical Writer) | Bản đầu, viết theo outline đã duyệt Gate 1 | Không có (lượt đầu) |

---

## 1 Thông tin tài liệu

Tài liệu này là HLD cho transport SRv6 uSID greenfield của VNPT, gồm domain Aggregation & Access và domain Cell-Site Router [DD-01]. Tài liệu chỉ ở mức HLD theo yêu cầu loại tài liệu (CON-05). Địa chỉ từng node, giá trị cấu hình và tên thiết bị thật thuộc LLD.

**Bảng 1 – Phạm vi tài liệu**

| Trong phạm vi | Ngoài phạm vi |
| --- | --- |
| Transport SRv6 uSID trên 2 domain [DD-01] | Mạng VN-2 (non-SR): chỉ ghi điểm handoff tại AGG [DD-13] |
| IS-IS 2 instance và kết nối liên domain [DD-03, DD-05] | Timing PTP/SyncE (CON-10) [DD-19] |
| TI-LFA, Flex-Algo, SR-TE ODN qua SR-PCE [DD-07..DD-10] | Dịch vụ Internet – không có (CON-11) |
| Quy hoạch địa chỉ mức khối tổng và quy tắc [DD-06] | Migration – không áp dụng (greenfield) |
| Nguyên tắc dịch vụ overlay (một section 6.1.8) [DD-14] | Thiết kế dịch vụ chi tiết (VRF/EVI, RT/RD) – lượt sau |
| Quản trị và vận hành mức tiêu chí [DD-17..DD-21] | Địa chỉ từng node, cấu hình – LLD |

**Bảng 2 – Người duyệt**

| Vai trò | Tên | Trạng thái |
| --- | --- | --- |
| Kiến trúc sư giải pháp | TBD | Chờ duyệt Gate 2 |
| Đại diện VNPT | TBD | Chưa có thông tin |
| Mốc thời gian dự án | TBD (Q-13) | – |

**Bảng 3 – Danh mục sơ đồ** (mã Mermaid lưu tại `04-document/diagrams/`, là nguồn duy nhất của sơ đồ)

| Hình | ID | File | Section |
| --- | --- | --- | --- |
| Hình 1 | HLD-D-00 Tổng quan kiến trúc | `diagrams/HLD-D-00_tong-quan.mmd` | 2 |
| Hình 2 | SR-D-01 Topology vật lý | `diagrams/SR-D-01_topology-vat-ly.mmd` | 5.1, 6.1.1, 6.1.10 |
| Hình 3 | SR-D-02 IGP domain | `diagrams/SR-D-02_igp-domain.mmd` | 5.2, 6.1.2 |
| Hình 4 | SR-D-03 Locator và summarization | `diagrams/SR-D-03_locator-summarization.mmd` | 6.1.4, 6.1.5 |
| Hình 5 | SR-D-04a Luồng end-to-end Algo 0 | `diagrams/SR-D-04a_luong-e2e-algo0.mmd` | 6.1.5, 7.1 |
| Hình 6 | SR-D-04b Biến thể ODN qua SR-PCE | `diagrams/SR-D-04b_luong-odn-pce.mmd` | 7.3 |
| Hình 7 | SR-D-05 Bảo vệ khi lỗi | `diagrams/SR-D-05_bao-ve-ti-lfa.mmd` | 6.1.6, 9 |
| Hình 8 | SR-D-06 Flex-Algo / SR-TE | `diagrams/SR-D-06_flex-algo-sr-te.mmd` | 6.1.7, 7.2 |
| Hình 9 | MGMT-D-01 Mạng quản trị (khung) | `diagrams/MGMT-D-01_mang-quan-tri.mmd` | 11.1 |
| Hình 10 | MGMT-D-02 Luồng dịch vụ quản trị (khung) | `diagrams/MGMT-D-02_luong-dich-vu-quan-tri.mmd` | 11.2-11.4 |

Quy ước trích dẫn: [DD-xx] là decision trong `03-design/decision_log.yaml`. [S-xx-Eyy] là trích đoạn trong `02-research/source_registry.yaml`. [INT-01] là xác nhận nội bộ của kiến trúc sư (`00-input/internal/feature-support-confirmation.md`). [Gate 1 Q-xx] là câu trả lời Gate 1 trong `state.yaml`.

---

## 2 Tóm tắt điều hành

Mạng dùng SRv6 uSID F3216 làm data plane duy nhất, chia 2 IS-IS instance và nối 2 domain theo thiết kế Cisco Converged SDN Transport SRv6 [DD-01, DD-02, DD-03, DD-05]. Lựa chọn này đáp ứng yêu cầu greenfield SRv6 và yêu cầu giải pháp liên domain lấy từ tài liệu official Cisco (CON-03) [S-01-E02, S-01-E05].

**Bảng 4 – Các quyết định chính**

| Chủ đề | Quyết định | Tham chiếu |
| --- | --- | --- |
| Data plane | SRv6 uSID F3216 trên ASR 9010 (LC gen 5) và N540X-16Z8Q2C-D, IOS-XR 24.2.21; không MPLS/LDP | [DD-01, DD-02] [S-03-E03, S-10-E06, INT-01] |
| IGP | 2 IS-IS instance AGG-ACC và CELL-SITE, Level-2-only; 2 uPE biên chạy cả hai | [DD-03] [S-01-E02, S-05-E06] |
| Liên domain | Summary locator /40 theo algorithm, redistribution có policy/tag, UPA; ODN qua SR-PCE cho SLA liên domain | [DD-05, DD-10] [S-01-E05, S-01-E09, S-01-E12] |
| Bảo vệ | TI-LFA SRv6 mọi interface, mọi algorithm; microloop avoidance | [DD-07] [S-19-E08] |
| Flex-Algo | 128 low-latency (delay); 129/130 dual-plane disjoint, kết hợp SR-PCE | [DD-08, DD-09] |
| Địa chỉ | ULA ví dụ, phân cấp chức năng / algorithm / domain / node | [DD-06] [S-01-E19, S-01-E20] |

Thiết kế tham chiếu CST SRv6 được kiểm chứng ở IOS-XR 7.8.1, còn dự án dùng 24.2.21 [S-01-E01]. Vì vậy PoC trên 24.2.21 là điều kiện bắt buộc trước LLD (section 13.2) [Gate 1 Q-30]. Rủi ro chính và câu hỏi mở ở chương 14.

**Hình 1 – Tổng quan kiến trúc** – `diagrams/HLD-D-00_tong-quan.mmd`. Hình rút gọn từ SR-D-01: VN-2 (handoff), instance AGG-ACC, 2 uPE biên, instance CELL-SITE, SR-PCE và RR.

---

## 3 Yêu cầu, giả định, ràng buộc

Thiết kế bám theo Requirement Register đã chốt ở Gate 0 (`01-requirements/requirement_register.yaml`) và không tự đặt giá trị phi chức năng (CON-04). Các giá trị chưa có được ghi TBD và theo dõi ở chương 14.

**Bảng 5 – Yêu cầu chức năng (FR)**

| ID | Yêu cầu | Ưu tiên | Section đáp ứng |
| --- | --- | --- | --- |
| FR-01 | Thiết kế HLD mạng SRv6 cho VNPT | Must | 2, 5, 6.1 |
| FR-02 | 2 domain: Aggregation & Access và Cell-Site Router | Must | 5.1, 5.2, 6.1.1, 6.1.2 |
| FR-03 | IGP là IS-IS | Must | 6.1.2 |
| FR-04 | Giải pháp kết nối giữa 2 domain | Must | 5.2, 6.1.5, 7.1, 13.2 |
| FR-05 | Quy hoạch dải IP do thiết kế đề xuất | Must | 6.1.4 |
| FR-06 | 2 AGG nối 2 PE VN-2; chỉ ghi điểm handoff | Should | 5.2, 6.1.10, 7.4 |
| FR-07 | 2 domain chạy SR; domain Cell-Site gồm CSG và uPE biên | Must | 5.1, 6.1.1, 6.1.3 |
| FR-08 | Greenfield, data plane SRv6 uSID | Must | 6.1.3, 6.1.4 |
| FR-09 | Mobile backhaul qua L3VPN | Must | 6.1.8, 7 |
| FR-10 | L2VPN/EVPN | Must | 6.1.8, 6.1.9, 7 |
| FR-11 | L3VPN doanh nghiệp | Must | 6.1.8, 7 |
| FR-12 | Hội tụ nhanh bằng IS-IS + TI-LFA | Must | 6.1.6, 9, 13.2 |
| FR-13 | Flex-Algo cho low-latency và disjoint | Must | 6.1.7, 7.2, 13.2 |
| FR-14 | SR-TE ODN với SR-PCE/Crosswork | Must | 6.1.7, 7.3, 13.2 |
| FR-15 | 2 miền IS-IS riêng; 2 uPE biên thuộc cả 2 | Must | 6.1.2, 6.1.5 |
| FR-16 | Mô hình đại diện 2 AGG, 7 uPE (2 uPE biên), 2 CSG | Must | 5.1, 6.1.1, 12 |

**Bảng 6 – Ràng buộc (CON)**

| ID | Ràng buộc | Section đáp ứng |
| --- | --- | --- |
| CON-01 | Aggregation & Access dùng ASR9K, IOS-XR 24.2.21 | 6.1.1 |
| CON-02 | Cell-Site dùng NCS540, IOS-XR 24.2.21 | 6.1.1 |
| CON-03 | Giải pháp liên domain lấy từ tài liệu official Cisco | 6.1.5, 15 |
| CON-04 | Thông tin chưa rõ phải hỏi lại kiến trúc sư, không tự quyết | 3, 14 |
| CON-05 | Loại tài liệu là HLD | 1, 15 |
| CON-06 | AGG, uPE là ASR 9010, LC Lightspeed-Plus (thế hệ 5) | 6.1.1, 12 |
| CON-07 | CSG là N540X-16Z8Q2C-D | 6.1.1, 12 |
| CON-08 | IOS-XR 24.2.21 cố định cho cả 2 platform | 6.1.1, 6.1.3, 11.6 |
| CON-09 | VN-2 ngoài phạm vi; chỉ ghi handoff tại AGG | 6.1.10, 7.4, 8 |
| CON-10 | Timing PTP/SyncE ngoài phạm vi | 3, 11.3 |
| CON-11 | Không có dịch vụ Internet | 3, 6.1.10, 8 |
| CON-12 | IP plan tự đề xuất, IPv6 ULA làm ví dụ | 6.1.4 |

**Bảng 7 – Giả định**

| ID | Giả định | Trạng thái |
| --- | --- | --- |
| A-01 | Số node trong Topology.jpg là mô hình đại diện; thiết kế theo đúng mô hình | Đã xác nhận (Gate 0) |
| A-02 | Aggregation & Access gồm 2 ring dùng chung 2 AGG | Đã xác nhận (Gate 0) |
| A-03 | Ring CSG khép tại 2 uPE biên; uPE biên là node border | Đã xác nhận (Gate 0) |
| A-04 | AGG, uPE là ASR 9010; CSG là N540X-16Z8Q2C-D | Đã xác nhận (Gate 0) |
| A-05 | "Cell-Site Gateway/Router" và "Cell-Site Router" là cùng domain; CSG = Cell-Site Gateway | Chờ xác nhận (Q-21) |
| A-06 | 2 domain là 2 miền IS-IS riêng biệt | Đã xác nhận (Gate 0) |
| A-07 | VN-2 ngoài phạm vi | Đã xác nhận (Gate 0) |
| A-08 | IP plan dùng IPv6 ULA làm ví dụ | Đã xác nhận (Gate 0) |
| A-09 | Điểm cuối dịch vụ ngoài 2 domain đi qua handoff tại AGG | Chờ xác nhận (Q-21) |
| A-10 | Không có NFR định lượng; HLD ghi TBD, không tự đặt | Chờ xác nhận (Q-21) |

Quy ước tên: tên node dạng `<role>-<số>` (AGG-1/2, UPE-1..5, UPEB-1/2, CSG-1/2) và tên instance AGG-ACC, CELL-SITE là nhãn tạm theo outline. Tên thật theo quy ước VNPT được chốt ở LLD.

**Bảng 8 – Thông số phi chức năng chưa có (TBD)**

| Thông số | Giá trị | Câu hỏi |
| --- | --- | --- |
| Thời gian hội tụ mục tiêu, SLA sẵn sàng | TBD | Q-15 |
| Băng thông, tốc độ link, QoS | TBD | Q-08 |
| MTU end-to-end | TBD | Q-19 |
| Định cỡ mở rộng 3-5 năm | TBD | Q-17 |

---

## 4 Hiện trạng

Không áp dụng: dự án là greenfield SRv6 uSID nên không có mạng hiện hữu trong phạm vi [DD-01]. Do đó tài liệu không có phân tích hiện trạng và không có migration (FR-08).

---

## 5 Kiến trúc tổng thể

### 5.1 Các lớp và vai trò node

Mạng chia 3 lớp vai trò trên topology ring do khách hàng cố định: aggregation (AGG), access (uPE, uPE biên) và cell-site (CSG) [DD-04]. Topology ring two-connected cho phép TI-LFA bảo vệ đầy đủ [DD-04] [S-26-E01].

**Bảng 9 – Vai trò node**

| Vai trò | Số lượng | Platform | Chức năng | Tham chiếu |
| --- | --- | --- | --- | --- |
| AGG | 2 | ASR 9010, LC gen 5 | Điểm tập trung 2 ring AGG-ACC; điểm handoff tới VN-2; node cấp BGP-LS cho AGG-ACC (đề xuất) | [DD-04, DD-10, DD-13] |
| uPE | 5 | ASR 9010, LC gen 5 | PE access trên 2 ring AGG-ACC | [DD-04] |
| uPE biên (UPEB) | 2 | ASR 9010, LC gen 5 | Node border thuộc cả 2 instance; điểm summarize và redistribute | [DD-03, DD-05] |
| CSG | 2 | N540X-16Z8Q2C-D | PE cell-site trên ring khép tại 2 uPE biên | [DD-04] |
| SR-PCE | 2 | TBD (Q-18) | Tính đường SRv6-TE ODN, gồm liên domain | [DD-10] |
| RR | >= 2 | TBD | Route Reflector cho BGP overlay; vị trí TBD | [DD-11] |

Line card ASR 9010 được kiến trúc sư xác nhận là thế hệ 5 [INT-01]. Line card thế hệ 5 tương thích ASR 9010 [S-21-E01] và ASR 9000 hỗ trợ SRv6 trên line card thế hệ 3/4/5 [S-03-E01]. N540X-16Z8Q2C-D nằm trong danh sách PID của release 24.2.21 [S-16-E03].

Topology vật lý gồm 2 ring AGG-ACC dùng chung cặp AGG, khép qua link trực tiếp AGG-1 - AGG-2 [DD-04] [Gate 1 Q-26]. Ring CELL-SITE UPEB-1 - CSG-1 - CSG-2 - UPEB-2 khép kín bằng link UPEB-1 - UPEB-2 [DD-04] [Gate 1 Q-22]. Tốc độ link: TBD (Q-08).

**Hình 2 – SR-D-01 Topology vật lý** – `diagrams/SR-D-01_topology-vat-ly.mmd`. Nội dung: 2 AGG, 5 uPE, 2 uPE biên, 2 CSG kèm platform; ring trong (AGG-1 - UPE-1 - UPE-2 - UPE-3 - AGG-2); ring ngoài (AGG-1 - UPE-4 - UPEB-1 - UPEB-2 - UPE-5 - AGG-2); link AGG-1 - AGG-2; ring cell-site khép qua link UPEB-1 - UPEB-2; link AGG-1 - PE VN-2 số 1 và AGG-2 - PE VN-2 số 2.

### 5.2 Domain và điểm giao tiếp

Hai domain giao tiếp duy nhất tại 2 uPE biên, nên ranh giới không có single point of failure [DD-03, DD-05]. Giao tiếp ra ngoài phạm vi chỉ có 2 điểm handoff tại AGG [DD-13].

**Bảng 10 – Điểm giao tiếp**

| Loại | Điểm giao tiếp | Cơ chế | Tham chiếu |
| --- | --- | --- | --- |
| AGG-ACC <-> CELL-SITE | UPEB-1, UPEB-2 | 2 IS-IS instance trên cùng node; summary + redistribution có policy + UPA | [DD-03, DD-05] [S-05-E06, S-01-E05] |
| Ra ngoài phạm vi | AGG-1 -> PE VN-2 số 1; AGG-2 -> PE VN-2 số 2 | Chỉ ghi điểm handoff, không thiết kế interworking | [DD-13] |
| Control plane SR-TE | Head-end -> SR-PCE (PCEP); node cấp BGP-LS -> SR-PCE | Topology mỗi instance qua BGP-LS, instance-id riêng | [DD-10] [S-02-E02] |
| Control plane overlay | PE -> RR (BGP) | Peer bằng loopback; vị trí RR TBD | [DD-11] |

Vị trí đặt SR-PCE và RR: TBD (Q-18, DD-11). Sơ đồ ranh giới instance ở Hình 3 (SR-D-02, chi tiết tại 6.1.2).

---

## 6 Thiết kế chi tiết theo domain

## 6.1 Thiết kế SR transport (pack sp-core-sr)

### 6.1.1 Kiến trúc transport và phân vai node

**Quyết định – Lý do – Hệ quả – Tham chiếu**

- **Quyết định:** SRv6 uSID là data plane duy nhất trên cả 2 domain; không chạy MPLS, LDP hay SR-MPLS [DD-01].
- **Lý do:** khách hàng chọn greenfield SRv6 uSID (FR-08); thiết kế tham chiếu CST SRv6 chỉ dùng uSID [S-01-E18]; VN-2 ngoài phạm vi nên không cần interworking MPLS (CON-09).
- **Hệ quả:** mọi tính năng transport dùng biến thể SRv6; không dùng tính năng release 24.3.1/24.4.1 vì 24.2.21 là service pack không có tính năng mới [S-16-E02, S-18-E02].
- **Tham chiếu:** [DD-01, DD-04] [S-01, S-03, S-10, S-16, S-18, S-21, INT-01].

**Bảng 11 – Vai trò, platform và instance**

| Vai trò | Platform | Release | Instance tham gia |
| --- | --- | --- | --- |
| AGG-1, AGG-2 | ASR 9010, LC gen 5 | IOS-XR 24.2.21 | AGG-ACC |
| UPE-1..UPE-5 | ASR 9010, LC gen 5 | IOS-XR 24.2.21 | AGG-ACC |
| UPEB-1, UPEB-2 | ASR 9010, LC gen 5 | IOS-XR 24.2.21 | AGG-ACC và CELL-SITE |
| CSG-1, CSG-2 | N540X-16Z8Q2C-D | IOS-XR 24.2.21 | CELL-SITE |

Bảng 12 đối chiếu hỗ trợ tính năng theo platform. Cột "INT-01" là xác nhận Feature Navigator của kiến trúc sư; điểm đánh dấu (*) chỉ có xác nhận internal, chưa có trích đoạn tier A nêu rõ.

**Bảng 12 – Xác nhận hỗ trợ tính năng theo platform**

| Tính năng | ASR 9010 – tier A | N540X-16Z8Q2C-D – tier A | INT-01 | Rủi ro |
| --- | --- | --- | --- | --- |
| SRv6 uSID F3216 | S-03-E01, S-03-E02, S-03-E03 | S-10-E01, S-10-E06 (NCS 540 chung, không nêu đích danh PID) (*) | Hỗ trợ cả 2 | R-19 |
| IS-IS multi-instance | S-05-E06, S-09-E01, S-09-E02 | S-12-E05, S-15-E01 | Hỗ trợ cả 2 | R-19 |
| Summarization locator | S-03-E10 | S-10-E10 | – | – |
| UPA (từ 7.8.1) | S-05-E01, S-05-E05 | S-12-E01, S-12-E04 | – | R-18 |
| TI-LFA SRv6 | S-03-E18 | S-10-E13 | Hỗ trợ cả 2 | R-01 |
| Flex-Algo SRv6 | S-03-E16, S-03-E17 | S-10-E11 | Hỗ trợ cả 2 | – |
| SRv6-TE / ODN | S-04-E03 (chỉ PCE-delegated) | S-11-E02, S-11-E03 (chỉ ví dụ output) (*) | Hỗ trợ cả 2 | R-05, R-06 |
| Link delay measurement cho Flex-Algo | S-07-E04 (metric delay dùng giá trị quảng bá) | Chưa có trích đoạn tier A (S-17-E02 chỉ nói IP endpoint) | Không nêu | R-09 |
| uDT46 / EVPN ELAN | S-03-E24, S-03-E26 | Chưa có trích đoạn tier A (*) | Hỗ trợ cả 2 | R-07 |

Topology transport gồm 2 ring AGG-ACC và 1 ring CELL-SITE, cả hai instance đều two-connected [DD-04]. Link AGG-1 - AGG-2 thuộc AGG-ACC và là đoạn chung của 2 ring [Gate 1 Q-26]. Link UPEB-1 - UPEB-2 thuộc cả 2 instance, nhờ đó ring CELL-SITE khép kín trong IGP [Gate 1 Q-22] [S-09-E02].

Lưu ý SRLG: link AGG-1 - AGG-2 là đoạn chung của 2 ring AGG-ACC. Nếu link này đi chung cáp hoặc duct với link khác thì phải khai báo SRLG; dữ liệu cáp/duct chờ Q-15 [DD-04].

Dữ liệu còn thiếu: PID line card và loại RSP của ASR 9010. Mục này không chặn thiết kế vì INT-01 đã xác nhận line card thế hệ 5.

Sơ đồ: Hình 2 (SR-D-01).

### 6.1.2 Thiết kế IGP và ranh giới domain

**Quyết định – Lý do – Hệ quả – Tham chiếu**

- **Quyết định:** hai IS-IS instance riêng: AGG-ACC (2 AGG + 5 uPE + 2 uPE biên) và CELL-SITE (2 CSG + 2 uPE biên); mỗi instance Level-2-only, instance-id duy nhất [DD-03] [Gate 1 Q-25].
- **Lý do:** khách hàng yêu cầu 2 miền IS-IS riêng, uPE biên thuộc cả hai (FR-15). CST dùng IGP instance riêng để phân đoạn mạng, mỗi domain một instance identifier [S-01-E02, S-01-E03].
- **Hệ quả:** reachability giữa 2 instance chỉ qua redistribution có kiểm soát tại uPE biên (6.1.5); TI-LFA tính trong từng instance, không xuyên ranh giới (R-08).
- **Tham chiếu:** [DD-03, DD-04] [S-01, S-02, S-05, S-09, S-12, S-15].

Quy mô 9 node (AGG-ACC) và 4 node (CELL-SITE) rất nhỏ so với khuyến nghị không quá 2000 router mỗi IGP domain [S-01-E27]. Lý do tách instance là cô lập lỗi và yêu cầu khách hàng, không phải scale [DD-03].

**Bảng 13 – Nguyên tắc IGP**

| Hạng mục | Nguyên tắc HLD | Tham chiếu |
| --- | --- | --- |
| Level | Level-2-only mỗi instance; không route leaking L1/L2 | [DD-03] [Gate 1 Q-25] |
| Node border | UPEB-1/2 chạy 2 instance trên cùng loopback | [DD-03] [S-05-E06, S-12-E05, S-02-E01] |
| NET | NET riêng cho mỗi instance | [DD-03] [S-15-E01] |
| Administrative distance | AD khác nhau giữa 2 instance trên uPE biên | [DD-03] [S-09-E04] |
| Instance-id | Duy nhất mỗi instance, dùng cho BGP-LS tới SR-PCE | [DD-03] [S-02-E02] |
| Link UPEB-1 - UPEB-2 | Tham gia cả 2 instance (1 interface, 2 adjacency L2); prefix link không redistribute | [DD-03, DD-04, DD-05] [S-09-E02] |
| Link AGG-1 - AGG-2 | Chỉ thuộc AGG-ACC | [DD-04] [Gate 1 Q-26] |
| Metric style, overload bit, hello/timer | Thống nhất trong mỗi instance; giá trị chốt ở LLD | [DD-03] |
| Metric trên link dùng chung 2 instance | Chốt riêng cho từng instance ở LLD | [DD-03, DD-04] |

IOS XR cho phép nhiều IS-IS instance dùng chung một interface khi instance-id khác nhau [S-09-E02]. Hỗ trợ multi-instance trên cả 2 platform được xác nhận qua INT-01. Hành vi multi-instance với link dùng chung được kiểm chứng trong PoC-01 và PoC-10 (13.2).

**Hình 3 – SR-D-02 IGP domain** – `diagrams/SR-D-02_igp-domain.mmd`. Nội dung: ranh giới instance AGG-ACC và CELL-SITE (Level-2-only); UPEB-1/2 là node border chạy 2 instance; link UPEB-1 - UPEB-2 đánh dấu thuộc cả 2 instance; link AGG-1 - AGG-2 trong AGG-ACC.

### 6.1.3 Segment Routing / SRv6

**Quyết định – Lý do – Hệ quả – Tham chiếu**

- **Quyết định:** uSID F3216 thống nhất toàn mạng (cả 2 instance, mọi algorithm): block 32 bit, node uSID 16 bit, locator /48 trên mọi node [DD-02].
- **Lý do:** một SRv6 uSID domain phải dùng một UCF format duy nhất [S-03-E04]; F3216 là định dạng mặc định trên NCS 540 [S-10-E06]; locator /48 bắt buộc với F3216 [S-01-E17, S-03-E05].
- **Hệ quả:** quy hoạch địa chỉ (6.1.4) xây trên block /32 và node uSID 16 bit; CSG phải bật hw-module profile và reload trước khi cấu hình SRv6.
- **Tham chiếu:** [DD-01, DD-02] [S-01, S-03, S-10, S-19, S-25, INT-01].

Trên N540X-16Z8Q2C-D phải bật hw-module profile `segment-routing srv6 mode micro-segment format f3216` trước [S-10-E02]. Sau khi bật phải reload router [S-10-E03].

**Bảng 14 – Cấu trúc uSID carrier F3216**

| Thành phần | Độ dài | Ý nghĩa | Tham chiếu |
| --- | --- | --- | --- |
| uSID block | 32 bit | Block chung theo algorithm (6.1.4) | [S-19-E01, S-03-E03] |
| uSID | 16 bit mỗi uSID | Node uSID của locator, hoặc uSID chức năng | [S-19-E01] |
| Locator node | /48 = block 32 + node uSID 16 | Mỗi node, mỗi algorithm một locator | [S-01-E17, DD-02] |
| Carrier | 128 bit = block 32 + 6 uSID x 16 | Tối đa 6 uSID mỗi carrier | [S-03-E29] |

Cấu trúc minh họa của một carrier: `| uSID block 32 bit | uSID 1 | uSID 2 | ... | uSID 6 |`, mỗi uSID 16 bit.

**Bảng 15 – Behavior SRv6 theo vai trò**

| Nhóm | Behavior | Dùng cho | Vai trò | Tham chiếu |
| --- | --- | --- | --- | --- |
| Transport | uN (node) | Đường tới node theo locator | Mọi node | [DD-02] [S-03-E15] |
| Transport | uA (adjacency) | TI-LFA repair, SRv6-TE | Mọi node | [DD-07] [S-03-E15] |
| Transport | uB6 (Insert.Red) | Binding SID cho SRv6-TE policy | Head-end SR-TE (CSG, uPE, AGG) | [DD-10] [S-10-E17, S-11-E02] |
| Dịch vụ (chi tiết 6.1.8) | uDT4 / uDT6 / uDT46 | L3VPN per-VRF | PE | [DD-14] |
| Dịch vụ (chi tiết 6.1.8) | uDX2 | EVPN VPWS | PE | [DD-14] |
| Dịch vụ (chi tiết 6.1.8) | uDT2U / uDT2M | EVPN ELAN | PE | [DD-14] |

Ngân sách SID giới hạn số uSID trong repair list TI-LFA và segment list SRv6-TE. Trên CSG, giới hạn chưa được xác nhận cho đúng PID (R-01).

**Bảng 16 – Ngân sách SID theo platform**

| Platform | Underlay H-Insert | Overlay H-Encaps | Ghi chú | Tham chiếu |
| --- | --- | --- | --- | --- |
| ASR 9000 | 12 SID (2 carrier x 6) | 3 SID (1 carrier x 3) | MSD mặc định 12 | [S-03-E19, S-03-E20, S-04-E07] |
| NCS 540 | 3 SID (ví dụ output) | 3 SID (ví dụ output) | Output không ghi model; cần Cisco xác nhận và PoC-07 | [S-10-E14, S-10-E15] R-01, Q-29 |

Quan hệ chuẩn: uSID là cách gọi của Cisco; chuẩn IETF tương ứng là NEXT-CSID flavor trong RFC 9800 [S-25-E01]. RFC 9800 yêu cầu hỗ trợ LBL 32 bit và CSID 16 bit, khớp định dạng F3216 [S-25-E02].

Dữ liệu còn thiếu: độ sâu SID thực tế trên N540X-16Z8Q2C-D (Q-29).

### 6.1.4 Quy hoạch địa chỉ và locator

**Quyết định – Lý do – Hệ quả – Tham chiếu**

- **Quyết định:** dùng IPv6 ULA, chia theo chức năng; khối SRv6 /24 chia mỗi algorithm một uSID block /32, node uSID 16 bit = domain-id 8 bit + node-id 8 bit; summary /40 theo domain theo algorithm; locator node /48 [DD-06].
- **Lý do:** khách hàng cho tự thiết kế với ULA ví dụ (CON-12); Cisco cho phép locator từ ULA [S-19-E02] và khuyến nghị khối cha /24 chỉ dùng cho SRv6 [S-01-E19]; cấu trúc domain/node 8 bit theo CST [S-01-E20].
- **Hệ quả:** mỗi node có 4 locator (Algo 0/128/129/130); mỗi uPE biên có 2 nhóm summary cần redistribute (locator theo algorithm và loopback). Khối thật, IPv4 và số AS chốt ở LLD (Q-14).
- **Tham chiếu:** [DD-06, DD-02] [S-01, S-03, S-07, S-10, S-19] [Gate 1 Q-24, Q-27].

**Mọi địa chỉ trong section này là ví dụ.** Khối ví dụ là `fdbb::/16`; khối ULA thật chốt ở LLD (Q-14). HLD không liệt kê địa chỉ từng node.

**Bảng 17 – Khối chức năng (ví dụ)**

| Chức năng | Khối ví dụ | Phân cấp | Ghi chú | Tham chiếu |
| --- | --- | --- | --- | --- |
| SRv6 locator | fdbb:0000::/24 | /32 mỗi algorithm, /40 mỗi domain, /48 mỗi node | Chỉ dùng cho SRv6 | [DD-06] [S-01-E19] |
| Loopback | fdbb:1000::/24 | /40 mỗi domain, /128 mỗi node | Ngoài locator; summarize tại uPE biên | [DD-06] [Gate 1 Q-24] |
| Link p2p | fdbb:2000::/24 | /40 mỗi domain; độ dài prefix link ở LLD | Không redistribute giữa instance | [DD-06] |
| Quản trị | fdbb:3000::/24 | Dự phòng | Phụ thuộc mô hình quản trị (Q-09) | [DD-06, DD-17] |
| IPv4 | TBD | TBD | Q-14 | [DD-06] |

**Bảng 18 – uSID block và summary theo algorithm (ví dụ)**

| Algorithm | uSID block /32 | Summary AGG-ACC /40 | Summary CELL-SITE /40 |
| --- | --- | --- | --- |
| Algo 0 (IGP) | fdbb:0::/32 | fdbb:0:100::/40 | fdbb:0:200::/40 |
| Flex-Algo 128 (low-latency) | fdbb:1::/32 | fdbb:1:100::/40 | fdbb:1:200::/40 (*) |
| Flex-Algo 129 (plane A) | fdbb:2::/32 | fdbb:2:100::/40 (*) | fdbb:2:200::/40 (*) |
| Flex-Algo 130 (plane B) | fdbb:3::/32 | fdbb:3:100::/40 (*) | fdbb:3:200::/40 (*) |

(*) Giá trị suy theo cùng quy tắc của DD-06 (domain-id ví dụ 01 = AGG-ACC, 02 = CELL-SITE); chỉ để minh họa.

Quy tắc phân cấp locator được tóm tắt như sau [DD-06]:
- Node uSID 16 bit gồm domain-id 8 bit và node-id 8 bit, cho tối đa 255 domain và 255 node mỗi domain [S-01-E20].
- Mỗi domain được summarize ở /40 cho từng algorithm [S-01-E16]. Mỗi Flex-Algo dùng locator riêng [S-07-E01, S-19-E07].
- Locator node là /48, mẫu `fdbb:<block algo>:<domain-id><node-id>::/48`; giá trị cụ thể ở LLD.

uPE biên lấy locator và loopback từ domain AGG-ACC [DD-06]. Trong CELL-SITE, chúng đến được qua summary AGG-ACC do 2 uPE biên quảng bá (6.1.5) [DD-05] [Gate 1 Q-27].

**Bảng 19 – Đối chiếu giới hạn platform**

| Giới hạn | Giá trị thiết kế | Giới hạn công bố | Tham chiếu |
| --- | --- | --- | --- |
| uSID locator mỗi node | 4 | 8 | [S-03-E06, S-10-E11] |
| uSID block toàn mạng | 4 | 64 | [S-03-E07, S-10-E08] |
| Độ dài SID block | 32 bit | <= 40 bit | [S-10-E07] |
| Byte general-use trên NCS | 0 | Phải bằng 0 | [S-01-E21] |

Quy tắc dải node-id theo vai trò và kiểm tra dải node uSID không chồng dải local uSID thuộc LLD [DD-06].

**Hình 4 – SR-D-03 Locator và summarization** – `diagrams/SR-D-03_locator-summarization.mmd`. Nội dung: cây phân cấp khối ví dụ (/16 -> /24 chức năng -> /32 algorithm -> /40 domain -> /48 node); điểm summarize, redistribute và UPA tại UPEB-1/2 theo 2 chiều.

Dữ liệu còn thiếu: khối thật, IPv4, AS (Q-14); định cỡ mở rộng (Q-17).

### 6.1.5 Kết nối giữa các domain

**Quyết định – Lý do – Hệ quả – Tham chiếu**

- **Quyết định:** phương án kết hợp theo Cisco Converged SDN Transport SRv6. Summary locator /40 theo từng algorithm và summary loopback được redistribute hai chiều tại 2 uPE biên, có route-policy và UPA. ODN qua SR-PCE dùng cho dịch vụ cần SLA liên domain [DD-05, DD-10].
- **Lý do:** CON-03 yêu cầu giải pháp từ tài liệu official Cisco. Theo S-01, khác biệt chính của thiết kế SRv6 multi-instance là summarization, redistribution giữa instance và UPA [S-01-E04].
- **Hệ quả:** 2 uPE biên là điểm redistribution hai chiều nên có rủi ro loop nếu policy sai (R-12); summarization ẩn trạng thái prefix con nên phụ thuộc UPA [S-01-E13].
- **Tham chiếu:** [DD-05, DD-03, DD-06, DD-10] [S-01, S-02, S-03, S-04, S-05, S-09, S-10, S-12, S-19, S-24, S-27].

Dẫn chiếu thiết kế: Cisco Converged SDN Transport SRv6 HLD (S-01, kiến trúc sư duyệt tier A). Các thành phần được đối chiếu với config guide cisco.com 24.x (S-03, S-05, S-09, S-10, S-12).

**Bảng 20 – Thành phần giải pháp liên domain**

| Thành phần | Mô tả | Tham chiếu |
| --- | --- | --- |
| Summary locator | Tại mỗi ranh giới, khối locator được summarize và redistribute sang domain kề | [S-01-E05, S-03-E10, S-10-E10] |
| Summary theo algorithm | Gắn algorithm vào summary; summarize mỗi Flex-Algo ở /40 | [S-01-E15, S-01-E16, S-03-E14] |
| Summary loopback | Khối loopback mỗi domain summarize và redistribute cùng cơ chế | [DD-05, DD-06] |
| Route-policy | Redistribution luôn dùng route-policy với prefix-set hoặc tag | [S-01-E09, S-09-E05] |
| Chặn loop | Locator phải nằm trong policy redistribution giữa instance | [S-03-E11, S-03-E12, S-10-E09] |
| UPA | Summary bật UPA; prefix UPA được redistribute qua ranh giới | [S-01-E12, S-05-E01, S-12-E01] |
| ODN qua SR-PCE | Đường SLA liên domain do SR-PCE tính (chi tiết 6.1.7) | [DD-10] [S-01-E23, S-01-E24] |
| Không redistribute link | Prefix link không redistribute, kể cả link UPEB-1 - UPEB-2 | [DD-05] |

Reachability end-to-end có được nhờ redistribution summary từ đầu đến cuối [S-01-E06]. SRv6 dựng đường end-to-end chỉ dựa trên reachability IPv6 [S-19-E06] và forward theo longest-prefix-match [S-03-E13].

**Locator và loopback của uPE biên trong CELL-SITE.** Theo khuyến nghị CST, chúng nằm trong summary AGG-ACC (theo từng algorithm) và summary loopback AGG-ACC mà cả 2 uPE biên quảng bá vào CELL-SITE kèm UPA [DD-05] [Gate 1 Q-27] [S-01-E05, S-01-E08]. Hệ quả: đường CSG -> UPEB-1 có thể vào qua UPEB-2 rồi đi tiếp trong AGG-ACC, tùy metric (R-17). Cách cấu hình cụ thể trên uPE biên chốt ở LLD và kiểm chứng PoC-03.

**Link UPEB-1 - UPEB-2 dùng chung 2 instance.** Policy redistribution phải bảo đảm route học qua instance này không bị quảng bá ngược qua cùng link ở instance kia [DD-05] (R-12).

**Phân tích loop khi redistribute 2 điểm, 2 chiều.** Một prefix CELL-SITE được UPEB-1 redistribute vào AGG-ACC sẽ được UPEB-2 học trong AGG-ACC. Nếu UPEB-2 redistribute ngược prefix này vào CELL-SITE thì có thể gây loop [S-01-E10]. Biện pháp theo tài liệu Cisco được liệt kê ở Bảng 21.

**Bảng 21 – Biện pháp chống loop**

| Biện pháp | Tham chiếu |
| --- | --- |
| Gắn tag khi redistribute; policy chiều ngược loại route mang tag của domain đích | [S-01-E09, S-09-E05] |
| Prefix-set chỉ cho phép khối summary của domain nguồn (locator theo algorithm và loopback) | [DD-05, DD-06] [S-01-E09] |
| Đưa locator vào policy redistribution | [S-03-E11, S-10-E09] |
| AD khác nhau giữa 2 instance trên uPE biên | [DD-03] [S-09-E04] |
| Cẩn trọng khi redistribute giữa instance; review policy bắt buộc ở LLD | [S-09-E03] [DD-05] |

Giá trị tag, prefix-set và AD cụ thể chốt ở LLD và kiểm chứng PoC-01, PoC-10.

**Bảng 22 – Hành vi khi lỗi tại ranh giới**

| Sự cố | Hành vi thiết kế | Tham chiếu | Kiểm chứng |
| --- | --- | --- | --- |
| Mất 1 uPE biên | uPE biên còn lại vẫn quảng bá summary 2 chiều, reachability giữ nguyên. Trong CELL-SITE, UPA của uPE biên còn lại báo locator của node lỗi không đến được | [DD-05] [S-01-E14] | PoC-02, PoC-03 |
| Mất link UPEB-1 - UPEB-2 | Lỗi đồng thời ở 2 instance. AGG-ACC: ring ngoài vẫn liên thông qua cặp AGG. CELL-SITE: ring thành chuỗi UPEB-1 - CSG-1 - CSG-2 - UPEB-2. TI-LFA mỗi instance tự xử lý | [DD-04, DD-07] | PoC-10 |
| Mất PE đích ở domain kia | UPA qua ranh giới, PE đầu vào chuyển mạch nhanh sang đường khác | [S-01-E14, S-05-E04] | PoC-02 |
| Split ring cell-site (lỗi kép) | Summary vẫn được cả 2 uPE biên quảng bá nhưng ẩn trạng thái prefix con [S-01-E13]; hành vi phụ thuộc UPA, chưa có tài liệu tier A mô tả chi tiết | [DD-05] | Xem "Đề xuất bổ sung" |

UPA của IOS XR có từ 7.8.1, trước khi RFC 9929 phát hành; mức tương thích chỉ ảnh hưởng interop, mạng thuần Cisco nên rủi ro thấp (R-18) [S-27-E02].

**Hình 4 – SR-D-03** (điểm summarize) và **Hình 5 – SR-D-04a** (luồng end-to-end) minh họa section này.

Kiểm chứng: thiết kế tham chiếu kiểm chứng ở 7.8.1 [S-01-E01]; PoC-01, PoC-02, PoC-03 trên 24.2.21 là điều kiện trước LLD (13.2) cho R-02, R-03, R-17.

### 6.1.6 Bảo vệ và hội tụ

**Quyết định – Lý do – Hệ quả – Tham chiếu**

- **Quyết định:** bật TI-LFA SRv6 trên mọi interface transport của cả 2 instance, cho Algo 0 và mọi Flex-Algo; mặc định link protection; bật microloop avoidance SR [DD-07].
- **Lý do:** FR-12 yêu cầu IS-IS + TI-LFA. TI-LFA kèm microloop avoidance cho 100% topology coverage [S-19-E08]; TI-LFA bảo đảm coverage trong mạng two-connected [S-26-E01].
- **Hệ quả:** cả 2 instance two-connected nên mọi link đơn có backup trong instance. Lỗi ở domain khác dựa vào UPA vì không có TI-LFA xuyên instance (R-08).
- **Tham chiếu:** [DD-07, DD-15, DD-05] [S-01, S-03, S-04, S-05, S-10, S-14, S-19, S-26, INT-01].

**Bảng 23 – Cơ chế bảo vệ**

| Cơ chế | Thiết kế | Tham chiếu |
| --- | --- | --- |
| TI-LFA SRv6 | Mọi interface transport, mọi algorithm; link protection mặc định | [DD-07] [S-01-E26, S-10-E13] |
| Node / SRLG protection | Cần tiebreaker – chưa chốt; tiêu chí: mục tiêu hội tụ và dữ liệu cáp/duct (Q-15) | [DD-07] [S-03-E18, S-14-E01] |
| Microloop avoidance | Bật | [DD-07] [S-19-E08] |
| SRv6-TE / ODN | Policy dùng protected segments | [DD-07, DD-10] [S-04-E09] |
| Qua ranh giới instance | UPA + chuyển mạch tại PE đầu vào; không có TI-LFA xuyên instance | [DD-05, DD-07] [S-01-E14] R-08 |
| Phát hiện lỗi link (BFD) | Mức tiêu chí: BFD cho IS-IS trên link không có phát hiện lỗi vật lý trực tiếp; danh sách link, timer TBD | [DD-15] R-22 |
| Mục tiêu hội tụ | TBD | Q-15 |

Topology sau Gate 1 làm cả 2 instance two-connected [DD-07]. Ring CELL-SITE khép qua link UPEB-1 - UPEB-2 [Gate 1 Q-22]; ring AGG-ACC khép qua link AGG-1 - AGG-2 [Gate 1 Q-26].

Trong plane Flex-Algo 129/130, topology mỗi plane bị cắt nên có thể không có backup TI-LFA trong plane [DD-09]. Kiến trúc sư chấp nhận trade-off này (R-14) [Gate 1 Q-23]; hành vi được đo trong PoC-05.

Trên CSG, backup path chèn SRH (H-Insert). Ring 4 node cho repair list ngắn, nhưng độ sâu SID trên N540X-16Z8Q2C-D cần xác minh [DD-07] (R-01, Q-29, PoC-07).

**Hình 7 – SR-D-05 Bảo vệ khi lỗi** – `diagrams/SR-D-05_bao-ve-ti-lfa.mmd`. Nội dung minh họa với giả định metric đồng nhất (metric thật ở LLD):
- (a) Ring trong AGG-ACC, lỗi link UPE-1 - UPE-2: backup UPE-1 - AGG-1 - AGG-2 - UPE-3 - UPE-2, qua link AGG-1 - AGG-2. Ca node UPE-2 lỗi với đích UPE-3: đường backup cũng tránh UPE-2.
- (b) Ring CELL-SITE, lỗi link UPEB-1 - CSG-1: backup CSG-1 - CSG-2 - UPEB-2 - UPEB-1, qua link UPEB-1 - UPEB-2 trong CELL-SITE. Ca node CSG-1 lỗi: UPEB-1 tới CSG-2 qua UPEB-2.
- (c) Lỗi link AGG-1 - AGG-2: 2 ring vẫn liên thông qua nhau, backup đi vòng ring (dài hơn).

Dữ liệu còn thiếu: Q-15 (mục tiêu hội tụ, SRLG), Q-29 (độ sâu SID), nguồn BFD (Q-32).

### 6.1.7 Flex-Algo và SR-TE/ODN/PCE

**Quyết định – Lý do – Hệ quả – Tham chiếu**

- **Quyết định:** Flex-Algo 128 cho low-latency (metric delay); Flex-Algo 129/130 dual-plane theo affinity cho disjoint, kết hợp SR-PCE cho disjoint giữa head-end khác nhau. SRv6-TE ODN dùng đường PCE-delegated với 2 SR-PCE [DD-08, DD-09, DD-10] [Gate 1 Q-23].
- **Lý do:** FR-13, FR-14. ASR 9000 24.x chỉ hỗ trợ SRv6 policy với dynamic path PCE-delegated [S-04-E03]; không hỗ trợ head-end computed và PCE-initiated qua PCEP [S-04-E05, S-04-E06].
- **Hệ quả:** ODN SRv6 phụ thuộc SR-PCE (R-05); disjoint trong plane có thể mất backup TI-LFA (R-14); cần đo delay trên mọi link, gồm N540X (R-09).
- **Tham chiếu:** [DD-08, DD-09, DD-10] [S-01, S-02, S-03, S-04, S-06, S-07, S-10, S-11, S-13, S-17, INT-01].

**Bảng 24 – Algorithm**

| Algorithm | Mục đích | Metric / ràng buộc | Phạm vi | Tham chiếu |
| --- | --- | --- | --- | --- |
| Algo 0 | Lưu lượng mặc định | IGP metric | Toàn bộ 2 instance | [DD-08] |
| Flex-Algo 128 | Low-latency | Metric delay | Mọi node 2 instance | [DD-08] [S-07-E04] |
| Flex-Algo 129 | Disjoint – plane A | Affinity (exclude), tô màu nửa ring A | Mọi node 2 instance | [DD-09] [S-13-E04] |
| Flex-Algo 130 | Disjoint – plane B | Affinity (exclude), tô màu nửa ring B | Mọi node 2 instance | [DD-09] [S-13-E04] |

Giá trị algorithm nằm trong dải 128-255 [S-03-E17, S-13-E03]. FAD phải giống hệt trên mọi node của 2 instance [S-07-E03, S-13-E02]; thiếu FAD hợp lệ thì Flex-Algo không hoạt động [S-07-E05]. Summary theo algorithm tại uPE biên theo 6.1.5 [DD-05].

Đo delay link (performance measurement) bật trên mọi link transport [DD-08]. Trên N540X-16Z8Q2C-D chưa có trích đoạn tier A xác nhận link delay measurement (R-09, Q-28); kiểm chứng PoC-06.

Không dùng generic metric vì tính năng 24.2.1 không gồm N540X-16Z8Q2C-D [S-13-E05]. Không dùng Flex-Algo bandwidth optimization vì là tính năng 24.4.1 [DD-08].

**Quy tắc tô màu link cho plane 129/130** [DD-09]:
- Tô màu link theo 2 nửa ring ở cả 2 domain; gán màu từng link ở LLD.
- Xét riêng link AGG-1 - AGG-2 và link UPEB-1 - UPEB-2: gán cho một plane hoặc dùng chung; dùng chung làm giảm tính disjoint.
- Mỗi plane phải liên thông qua ranh giới, qua uPE biên khác nhau.
- Trade-off mất backup TI-LFA trong plane đã được chấp nhận (R-14) [Gate 1 Q-23].

**Bảng 25 – SR-PCE và BGP-LS**

| Hạng mục | Thiết kế | Tham chiếu |
| --- | --- | --- |
| Mô hình ODN | Chỉ PCE-delegated; không head-end computed, không PCE-initiated | [DD-10] [S-04-E03, S-04-E05, S-04-E06] |
| Số SR-PCE | 2, dự phòng | [DD-10] |
| Sản phẩm | SR-PCE trên XRv 9000 (nền tảng khuyến nghị) hoặc SR-PCE thuộc Crosswork – TBD | [DD-10] [S-06-E05] Q-18 |
| Vị trí PCE | TBD | Q-18 |
| Topology liên domain | BGP-LS, mỗi IS-IS instance một instance-id | [DD-10] [S-04-E10, S-02-E02, S-06-E04] |
| Node cấp BGP-LS | Tối thiểu 2 mỗi instance; đề xuất AGG-1/2 cho AGG-ACC, UPEB-1/2 cho CELL-SITE | [DD-10] |
| Head-end | CSG, uPE, AGG | [DD-10] |
| Báo cáo SR policy | Qua BGP-LS khi Crosswork cần (NCS 540 từ 24.1.1) | [DD-10] [S-11-E04] |
| Disjoint giữa head-end | SR-PCE tính | [DD-09, DD-10] |

SR-PCE dùng được Flex-Algo để tính đường multi-domain [S-06-E03]. Tuy nhiên chương SR-PCE trong config guide ASR 9000 ghi SR-PCE hỗ trợ MPLS data plane [S-06-E01]; cần tài liệu SR-PCE/Crosswork đúng phiên bản cho SRv6 (R-04, Q-31, PoC-08).

**Bảng 26 – Ánh xạ ý định SLA -> cơ chế** (giá trị color cụ thể ở LLD)

| Ý định SLA | Cơ chế | SID dịch vụ | Tham chiếu |
| --- | --- | --- | --- |
| Mặc định | Algo 0, không steering | Locator Algo 0 | [DD-08, DD-14] |
| Low-latency | Automated Steering color -> Flex-Algo 128 | Locator Algo 128 | [DD-08] [S-10-E21] |
| Low-latency có ràng buộc E2E bổ sung | ODN qua SR-PCE | Theo policy | [DD-08, DD-10] |
| Disjoint cho cặp dịch vụ cố định | Mỗi dịch vụ vào một plane 129 / 130 | Locator Algo 129 / 130 | [DD-09] |
| Disjoint giữa head-end khác nhau | ODN qua SR-PCE với ràng buộc disjoint | Theo policy | [DD-09, DD-10] |

**Fallback khi mất SR-PCE.** ODN SRv6 phụ thuộc hoàn toàn SR-PCE, nên dịch vụ cần có đường fallback qua Flex-Algo hoặc Algo 0 [DD-10]. Hành vi policy đã có khi mất cả 2 PCE cần xác minh (R-05, Q-31, PoC-04). NCS 540 không hỗ trợ lập trình candidate path không active với SRv6-TE [S-11-E01].

**Hình 8 – SR-D-06 Flex-Algo / SR-TE** – `diagrams/SR-D-06_flex-algo-sr-te.mmd`. Nội dung: topology theo Algo 0/128/129/130; quy tắc tô màu; 2 SR-PCE; phiên BGP-LS từ AGG-1/2 và UPEB-1/2; phiên PCEP từ head-end; bảng steering theo color.

Dữ liệu còn thiếu: Q-18 (PCE), Q-28 (delay N540X), Q-31 (SR-PCE SRv6 multi-domain).

### 6.1.8 BGP overlay, Route Reflector và nguyên tắc dịch vụ

Theo Gate 0 Q-16, section này chỉ nêu nguyên tắc. Dịch vụ overlay dùng BGP SRv6 services qua tối thiểu 2 RR, với behavior uSID theo loại dịch vụ [DD-11, DD-14].

**Quyết định – Lý do – Hệ quả – Tham chiếu**

- **Quyết định:** tối thiểu 2 RR ở 2 failure domain khác nhau; mọi PE peer tới cả 2 RR bằng loopback. Vị trí RR và số AS quyết định ở lượt dịch vụ [DD-11].
- **Lý do:** cần RR dự phòng, không chung failure domain; dịch vụ chỉ ở mức nguyên tắc (Gate 0 Q-16).
- **Hệ quả:** phiên BGP từ CSG tới RR phụ thuộc summary loopback qua uPE biên [DD-05]. DD-11 chỉ ở mức nguyên tắc/TBD (R-21).
- **Tham chiếu:** [DD-11, DD-14] [S-03, S-10, S-23, INT-01].

**Bảng 27 – Behavior SRv6 theo loại dịch vụ (nguyên tắc)**

| Dịch vụ | Behavior | ASR 9010 | N540X-16Z8Q2C-D | Tham chiếu |
| --- | --- | --- | --- | --- |
| L3VPN Mobile backhaul, doanh nghiệp | uDT4 / uDT6 per-VRF, hoặc uDT46 cho VRF dual-stack | S-03-E22, S-03-E23, S-03-E24 | uDT6: S-10-E19; uDT46: chỉ INT-01 | [DD-14] R-07 |
| EVPN VPWS | uDX2 | S-03-E25 | S-10-E18 | [DD-14] |
| EVPN ELAN | uDT2U / uDT2M | S-03-E26 | Chỉ INT-01 | [DD-14] R-07 |

Behavior chuẩn tương ứng được định nghĩa trong RFC 8986 (End.DT4, End.DT6, End.DX2, End.DT2M) [S-23-E01, S-23-E02, S-23-E03, S-23-E04].

Nguyên tắc cấp SID và steering [DD-14]:
- SID dịch vụ cấp từ locator Algo 0 hoặc locator Flex-Algo theo SLA.
- Steering theo color: Automated Steering tới Flex-Algo hoặc ODN (Bảng 26) [S-04-E08].

**Bảng 28 – Phần TBD của overlay**

| Hạng mục | Trạng thái |
| --- | --- |
| Vị trí RR (in-path trên AGG hay out-of-path) | TBD – lượt dịch vụ |
| Sản phẩm/nền tảng RR | TBD |
| Số AS | TBD (Q-14) |
| Address-family, cấu trúc peering | TBD |
| Số VRF/EVI, RT/RD, multihoming | TBD (Q-20) |
| Nguồn tier A/B cho BGP SRv6 services, RR | Chưa có (Q-32) |

Chi tiết dịch vụ để lượt thiết kế sau; hiện chưa có pack sp-services-vpn (Pack Update Proposal, R-16). Sơ đồ: dùng lại Hình 5 và Hình 6.

### 6.1.9 MTU

**Quyết định – Lý do – Hệ quả – Tham chiếu**

- **Quyết định:** một giá trị MTU thống nhất trên mọi link transport của cả 2 domain, gồm link liên domain và link uPE biên [DD-12].
- **Lý do:** Path MTU Discovery SRv6 trên NCS 540 không hỗ trợ dịch vụ L2VPN [S-10-E23], nên MTU phải thiết kế tĩnh.
- **Hệ quả:** thiếu MTU gây drop gói L2VPN/EVPN (R-13). Giá trị cụ thể: TBD (Q-19).
- **Tham chiếu:** [DD-12] [S-03, S-10].

**Bảng 29 – Tiêu chí MTU**

| Thành phần | Nội dung | Tham chiếu |
| --- | --- | --- |
| Công thức | MTU transport >= MTU dịch vụ lớn nhất + IPv6 header 40 byte + SRH khi chèn (TI-LFA H-Insert, SRv6-TE nhiều carrier) | [DD-12] |
| Overhead SRH | 6 uSID mỗi carrier: 18 waypoint chỉ tốn 40 byte SRH | [S-03-E29] |
| PMTUD | Không dựa vào PMTUD cho dịch vụ L2 | [DD-12] [S-10-E23] |
| Giá trị MTU | TBD | Q-19 |

### 6.1.10 Giao tiếp với mạng ngoài phạm vi

HLD chỉ ghi điểm handoff tới VN-2 và không thiết kế interworking, vì VN-2 ngoài phạm vi (CON-09) [DD-13]. Khối nội bộ không được quảng bá ra VN-2 [DD-13, DD-16].

**Bảng 30 – Điểm handoff**

| Node trong phạm vi | Node ngoài phạm vi | Thiết kế |
| --- | --- | --- |
| AGG-1 | PE VN-2 số 1 | Chỉ ghi điểm handoff; phương thức TBD lượt sau |
| AGG-2 | PE VN-2 số 2 | Chỉ ghi điểm handoff; phương thức TBD lượt sau |

Không quảng bá khối SRv6 locator, loopback, link ra VN-2, trừ khi lượt thiết kế dịch vụ yêu cầu [DD-13]. Lọc biên liên quan được nêu ở chương 8 [DD-16]. Sơ đồ: Hình 2 (SR-D-01).

Dữ liệu còn thiếu: xác nhận A-09 (Q-21).

---

## 7 Luồng lưu lượng và dịch vụ đầu-cuối

### 7.1 Luồng transport Algo 0 CSG -> AGG/uPE (liên domain)

Lưu lượng liên domain đi theo summary locator do 2 uPE biên quảng bá, nên CSG không cần biết từng locator của AGG-ACC [DD-05]. Đường đi dựa trên forward longest-prefix-match của SRv6 [S-03-E13].

**Bảng 31 – Các bước luồng Algo 0**

| Bước | Vị trí | Hành vi | Tham chiếu |
| --- | --- | --- | --- |
| 1 | CSG-1 | Encap SRv6, địa chỉ đích là uSID locator của PE đích, nằm trong summary AGG-ACC (ví dụ fdbb:0:100::/40) | [DD-05, DD-02, DD-06] |
| 2 | CELL-SITE | Gói đi theo summary AGG-ACC tới UPEB-1 hoặc UPEB-2 | [DD-05] [S-01-E05] |
| 3 | UPEB-x | Forward theo longest-prefix-match tới route /48 cụ thể trong AGG-ACC | [S-03-E13] |
| 4 | PE đích | Xử lý SID dịch vụ (nguyên tắc 6.1.8) | [DD-14] |
| Ngược | AGG-ACC -> CSG | Theo summary CELL-SITE (ví dụ fdbb:0:200::/40) do 2 uPE biên quảng bá | [DD-05] |

**Hình 5 – SR-D-04a Luồng end-to-end Algo 0** – `diagrams/SR-D-04a_luong-e2e-algo0.mmd`.

### 7.2 Luồng low-latency và disjoint

Dịch vụ cần low-latency hoặc disjoint được cấp SID từ locator Flex-Algo tương ứng, nên đường đi theo topology của algorithm đó qua summary theo algorithm [DD-08, DD-09]. Cặp dịch vụ disjoint đi 2 plane 129/130; disjoint giữa head-end khác nhau do SR-PCE tính [Gate 1 Q-23].

**Bảng 32 – Luồng theo algorithm**

| Loại | Cơ chế | Đi qua ranh giới | Tham chiếu |
| --- | --- | --- | --- |
| Low-latency | SID từ locator Algo 128; Automated Steering tới Flex-Algo | Summary Algo 128 /40 tại uPE biên | [DD-08] [S-01-E15, S-10-E21] |
| Disjoint cặp dịch vụ | Dịch vụ 1 dùng locator Algo 129, dịch vụ 2 dùng Algo 130 | Summary Algo 129, 130 tại uPE biên khác nhau | [DD-09] [S-13-E04] |
| Disjoint giữa head-end | ODN với ràng buộc disjoint, SR-PCE tính | Topology 2 instance qua BGP-LS | [DD-09, DD-10] [S-06-E03] |

Redistribution summary theo algorithm giữa 2 instance chỉ có trong S-01 (R-02); kiểm chứng PoC-01. Delay trên N540X chưa được xác nhận (Q-28, PoC-06). Sơ đồ: Hình 8 (SR-D-06).

### 7.3 Luồng ODN qua SR-PCE

ODN SRv6 dùng SR-PCE tính đường cho cả intra-domain và inter-domain, theo thiết kế CST [S-01-E23, S-01-E24] và giới hạn PCE-delegated của ASR 9000 [S-04-E03]. Head-end delegate tính đường vì không có đủ topology liên domain [S-04-E11].

**Bảng 33 – Chuỗi sự kiện ODN**

| Bước | Sự kiện | Tham chiếu |
| --- | --- | --- |
| 1 | PE đích quảng bá route dịch vụ BGP kèm color, qua RR | [DD-10, DD-11, DD-14] |
| 2 | Head-end nhận route; color khớp ODN template, tạo SRv6 policy | [DD-10] |
| 3 | Head-end delegate tính đường tới SR-PCE qua PCEP | [S-04-E03, S-04-E11] |
| 4 | SR-PCE tính đường trên topology 2 instance học qua BGP-LS | [S-04-E10, S-06-E02] |
| 5 | Head-end nhận segment list uSID (protected segments), cài policy với binding SID uB6 | [S-04-E09, S-11-E02] |
| 6 | Automated Steering đưa lưu lượng dịch vụ vào policy | [S-04-E08] |

Phụ thuộc và fallback: mất 1 SR-PCE thì dùng SR-PCE còn lại; mất cả 2 thì fallback Flex-Algo hoặc Algo 0, hành vi policy cần xác minh [DD-10] (R-05, Q-31, PoC-04).

**Hình 6 – SR-D-04b Biến thể ODN qua SR-PCE** – `diagrams/SR-D-04b_luong-odn-pce.mmd`.

Dữ liệu còn thiếu: Q-18, Q-31.

### 7.4 Điểm handoff VN-2

Lưu lượng dịch vụ ra ngoài phạm vi đi qua AGG-1 hoặc AGG-2 theo giả định A-09 [DD-13]. Phương thức handoff dịch vụ để lượt sau; A-09 chờ xác nhận (Q-21).

---

## 8 Bảo mật

Bảo mật ở mức nguyên tắc: lọc biên SRv6 tại AGG hướng VN-2 và bảo vệ control/management plane trên mọi node [DD-16]. Lý do: AGG - VN-2 là điểm biên duy nhất ra ngoài (CON-09) và không có Internet (CON-11).

**Quyết định – Lý do – Hệ quả – Tham chiếu**

- **Quyết định:** (1) không quảng bá và lọc gói có đích thuộc khối SRv6 locator, loopback, link tại interface AGG hướng VN-2; (2) bảo vệ control plane và management plane trên mọi node; (3) xác thực IS-IS và BGP, mức độ chờ Q-12 [DD-16].
- **Lý do:** điểm biên duy nhất là AGG - VN-2; chưa có yêu cầu bảo mật cụ thể (Q-12).
- **Hệ quả:** DD-16 ở mức nguyên tắc/TBD (R-23).
- **Tham chiếu:** [DD-16] [S-10-E05].

Lưu ý platform: một số biến thể NCS 540 không cho SRv6 và IPv6 ACL cùng hoạt động [S-10-E05]. N540X-16Z8Q2C-D không nằm trong danh sách loại trừ đó; điều này chỉ là suy ra, cần kiểm tra (R-23).

**Bảng 34 – Phần TBD bảo mật**

| Hạng mục | Trạng thái |
| --- | --- |
| Chính sách lọc chi tiết, vị trí áp dụng ngoài AGG | TBD (Q-12) |
| Bảo vệ control plane (LPTS/CoPP) và giá trị | TBD (Q-12) |
| Mức xác thực IS-IS/BGP | TBD (Q-12) |
| Nguồn tier A/B cho lọc SRv6 biên | Chưa có (Q-32) |

---

## 9 High availability và failure domain

Thiết kế loại bỏ single point of failure bằng ring two-connected, cặp AGG, cặp uPE biên, 2 SR-PCE và tối thiểu 2 RR [DD-04, DD-05, DD-10, DD-11]. Bảo vệ trong instance dùng TI-LFA; qua ranh giới dùng UPA [DD-07, DD-05].

**Bảng 35 – Failure domain và hành vi khi lỗi**

| Sự cố | Cơ chế | Kết quả | Tham chiếu |
| --- | --- | --- | --- |
| Link trên ring AGG-ACC hoặc CELL-SITE | TI-LFA link protection | Chuyển sang backup trong instance | [DD-07] |
| Node uPE / CSG | TI-LFA (link protection mặc định; node protection chờ Q-15) | Lưu lượng qua node khác trên ring | [DD-07] [S-03-E18] |
| Một uPE biên | uPE biên còn lại giữ summary 2 chiều; UPA cho locator node lỗi | Reachability liên domain giữ nguyên | [DD-05] [S-01-E14] |
| Một AGG | AGG còn lại | Handoff VN-2 còn 1 đường | [DD-04, DD-13] |
| Link AGG-1 - AGG-2 | TI-LFA sang đường dài hơn qua ring | 2 ring AGG-ACC vẫn liên thông qua nhau | [DD-04] |
| Link UPEB-1 - UPEB-2 | Lỗi đồng thời 2 instance; TI-LFA mỗi instance tự xử lý | Ring CELL-SITE thành chuỗi, vẫn liên thông | [DD-04, DD-07] |
| Một SR-PCE | SR-PCE thứ hai | ODN tiếp tục | [DD-10] |
| Cả 2 SR-PCE | Fallback Flex-Algo / Algo 0 | Hành vi policy cần xác minh | [DD-10] R-05 |
| Một RR | RR thứ hai | Overlay tiếp tục | [DD-11] |
| Lỗi kép trên cùng ring | – | Node giữa 2 điểm lỗi bị cô lập (ghi nhận) | [DD-04] |
| Mục tiêu hội tụ / SLA | – | TBD | Q-15 |

Sơ đồ: Hình 7 (SR-D-05). Dữ liệu còn thiếu: Q-15.

---

## 10 QoS và hiệu năng

Chương này chưa thiết kế QoS vì chưa có class dịch vụ, băng thông và tốc độ link (Q-08). Thiết kế chỉ nêu tiêu chí cần thu thập, không tự đặt giá trị (CON-04).

**Bảng 36 – Tiêu chí cần thu thập**

| Tiêu chí | Trạng thái |
| --- | --- |
| Class dịch vụ: Mobile backhaul, L3VPN doanh nghiệp, EVPN | TBD (Q-08) |
| Băng thông, tốc độ link từng lớp, mô hình lưu lượng | TBD (Q-08) |
| Cách marking khi encap SRv6 | TBD (Q-08) |
| Yêu cầu độ trễ cho dịch vụ low-latency | TBD (Q-08) |

---

## 11 Quản trị, giám sát, tự động hóa (pack common-mgmt-ops)

Toàn bộ chương này ở mức tiêu chí/TBD, được kiến trúc sư approve tại Gate 1 [DD-17..DD-21]. Lý do: chưa có dữ liệu OOB, AAA, NTP, NMS và tự động hóa (Q-09, Q-10, Q-11).

### 11.1 Mạng quản trị (OOB / in-band)

Mô hình quản trị chưa chốt; hướng tạm là OOB tại site AGG/uPE nếu có sẵn và in-band qua management VRF cho CSG [DD-17]. Lựa chọn phụ thuộc hạ tầng OOB hiện có (Q-09).

**Bảng 37 – Tiêu chí chọn mô hình quản trị**

| Tiêu chí | Ghi chú |
| --- | --- |
| Cần truy cập khi data plane lỗi | Ưu tiên OOB |
| Có mạng OOB sẵn ở site AGG/uPE/CSG | Q-09 |
| Chi phí cáp tại cell-site | Ảnh hưởng lựa chọn cho CSG |

Rủi ro: nếu CSG chỉ quản trị in-band thì mất quản trị khi ring cell-site bị cô lập (R-20). Khối địa chỉ quản trị dự phòng ở Bảng 17 [DD-06].

**Hình 9 – MGMT-D-01 Mạng quản trị** – `diagrams/MGMT-D-01_mang-quan-tri.mmd`. Sơ đồ khung theo hướng tạm, vẽ lại khi có Q-09.

### 11.2 AAA và kiểm soát truy cập thiết bị

Thiết bị dùng 2 máy chủ AAA và luôn có tài khoản local fallback; giao thức chưa chốt [DD-18]. Tiêu chí chọn: hệ thống AAA hiện có của VNPT, nhu cầu command authorization và accounting (Q-09).

Phần TBD: giao thức (TACACS+ hay RADIUS), máy chủ và vị trí, mức authorization/accounting (R-24). Sơ đồ: Hình 10 (MGMT-D-02, phần AAA).

### 11.3 Đồng bộ thời gian

Đồng hồ thiết bị dùng NTP với tối thiểu 2 nguồn độc lập; PTP/SyncE ngoài phạm vi HLD (CON-10) [DD-19]. Máy chủ NTP và phân cấp chờ Q-09.

Nếu mạng di động cần phase sync thì phải có lượt hoặc pack riêng; HLD này không thiết kế timing (R-25). Sơ đồ: Hình 10 (MGMT-D-02, phần NTP).

### 11.4 Giám sát, logging, telemetry

Mô hình giám sát chưa chốt; tiêu chí gồm NMS/OSS hiện có, độ phân giải dữ liệu và nhu cầu giám sát riêng SRv6 [DD-20]. Hệ thống cụ thể chờ Q-10.

**Bảng 38 – KPI giám sát riêng SRv6 (tiêu chí)**

| KPI | Mục đích | Liên quan |
| --- | --- | --- |
| Delay link cho Flex-Algo 128 | Theo dõi đường low-latency | [DD-08] |
| Trạng thái SR policy (qua SR-PCE/Crosswork nếu dùng) | Theo dõi ODN | [DD-10] Q-18 |
| Sự kiện UPA | Phát hiện lỗi PE đích, uPE biên | [DD-05] |
| Adjacency 2 instance tại uPE biên | Phát hiện lỗi ranh giới | [DD-03] |

Rủi ro: thiếu giám sát đặc thù SRv6 làm chậm phát hiện lỗi redistribution/UPA (R-26). Sơ đồ: Hình 10 (MGMT-D-02).

**Hình 10 – MGMT-D-02 Luồng dịch vụ quản trị** – `diagrams/MGMT-D-02_luong-dich-vu-quan-tri.mmd`. Sơ đồ khung: AAA x2 + local fallback, NTP x2, collector syslog/SNMP/telemetry, giám sát SR policy; PTP/SyncE ngoài phạm vi.

### 11.5 Tự động hóa và quản lý cấu hình

Mức tự động hóa chưa chốt; tiêu chí là kỹ năng đội vận hành, công cụ hiện có và API NETCONF/YANG của IOS XR [DD-21]. Dữ liệu chờ Q-11.

Rủi ro: cấu hình thủ công route-policy/prefix-set redistribution 2 chiều tại 2 uPE biên dễ sai (R-27, liên quan R-12).

### 11.6 Sao lưu cấu hình và nâng cấp phần mềm

Release phần mềm cố định IOS-XR 24.2.21 cho cả 2 platform (CON-08) [DD-01, DD-02]. Quy trình sao lưu và nâng cấp chờ thông tin vận hành (Q-11).

Khi dựng mới CSG, phải bật hw-module profile micro-segment f3216 rồi reload trước khi cấu hình SRv6 [S-10-E02, S-10-E03].

---

## 12 Scale và tăng trưởng

Mô hình đại diện nằm rất xa giới hạn công bố của platform, nên scale không phải ràng buộc của thiết kế hiện tại [DD-02, DD-03, DD-06]. Định cỡ mở rộng chưa làm được vì chưa có dự báo (Q-17).

**Bảng 39 – Đối chiếu scale**

| Hạng mục | Thiết kế | Giới hạn / khuyến nghị | Tham chiếu |
| --- | --- | --- | --- |
| Node trong instance AGG-ACC | 9 | <= 2000 router mỗi IGP domain | [S-01-E27] |
| Node trong instance CELL-SITE | 4 | <= 2000 router mỗi IGP domain | [S-01-E27] |
| IS-IS instance trên uPE biên | 2 | Tới 32 instance | [S-09-E01] |
| uSID locator mỗi node | 4 | 8 | [S-03-E06, S-10-E11] |
| Locator Flex-Algo | 3 (128/129/130) | 8 | [S-03-E16, S-10-E11] |
| uSID block toàn mạng | 4 | 64 | [S-03-E07, S-10-E08] |
| Cấu trúc domain x node | 2 domain | 255 domain x 255 node | [S-01-E20] |
| SR policy, SID dịch vụ | TBD | TBD | Q-20 |
| Scale N540X-16Z8Q2C-D (FIB, SID, policy) | – | Không có Verified Scalability Guide công khai | [S-20] R-10 |

Khi thêm ring CSG mới, có thể thêm node vào CELL-SITE hoặc cấp domain-id mới; quyết định khi có Q-17 [DD-06].

---

## 13 Chuyển đổi và triển khai theo giai đoạn

### 13.1 Thứ tự dựng mới

Không có migration vì dự án là greenfield; section này chỉ nêu thứ tự dựng mới khuyến nghị [DD-01]. Thứ tự đặt PoC trước LLD và bật hw-module profile trên CSG trước khi cấu hình SRv6 [DD-02] [S-10-E02].

**Bảng 40 – Thứ tự dựng mới**

| Bước | Nội dung | Tham chiếu |
| --- | --- | --- |
| 1 | PoC đạt (13.2) | [Gate 1 Q-30] |
| 2 | Viết LLD | – |
| 3 | Bật hw-module profile micro-segment f3216 trên NCS 540, reload | [S-10-E02, S-10-E03] |
| 4 | Dựng IS-IS từng instance (AGG-ACC, CELL-SITE) | [DD-03] |
| 5 | Redistribution, summary, UPA tại uPE biên | [DD-05] |
| 6 | Flex-Algo và đo delay | [DD-08, DD-09] |
| 7 | SR-PCE và BGP-LS | [DD-10] |
| 8 | RR (lượt dịch vụ) | [DD-11] |

### 13.2 PoC trước LLD (điều kiện bắt buộc)

PoC trên lab là điều kiện bắt buộc trước khi viết LLD, theo quyết định của kiến trúc sư [Gate 1 Q-30]. Lý do: giải pháp liên domain dựa trên S-01 kiểm chứng ở 7.8.1 [S-01-E01], và một số điểm hỗ trợ chỉ có xác nhận internal [INT-01].

Phạm vi lab tối thiểu:
- ASR 9010 line card thế hệ 5 và N540X-16Z8Q2C-D, IOS-XR 24.2.21.
- Dựng thu nhỏ 2 instance AGG-ACC/CELL-SITE với 2 uPE biên, link UPEB-1 - UPEB-2 thuộc 2 instance và link AGG-1 - AGG-2.
- Tối thiểu 1 SR-PCE.

Tiêu chí đạt/không đạt của từng test do kiến trúc sư duyệt trong kế hoạch PoC. Kết quả không đạt thì quay lại decision tương ứng trước LLD.

**Bảng 41 – Danh sách test PoC**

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

Dữ liệu còn thiếu: lịch và nguồn lực lab; sản phẩm SR-PCE (Q-18); tiêu chí đạt (kiến trúc sư duyệt). Q-28, Q-29, Q-31 xác minh song song với Cisco.

---

## 14 Rủi ro và câu hỏi mở

Các gap còn lại được ghi thành rủi ro theo chỉ đạo "chạy tiếp, ghi rủi ro" của kiến trúc sư; HLD không tự lấp số liệu (CON-04). Các decision DD-11, DD-15..DD-21 được approve ở mức tiêu chí/TBD tại Gate 1; rủi ro tương ứng là R-16, R-20..R-27.

**Bảng 42 – Rủi ro**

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

**Bảng 43 – Câu hỏi mở** (chi tiết tại `03-design/open_questions.yaml`)

| ID | Nội dung tóm tắt | Trạng thái |
| --- | --- | --- |
| Q-22..Q-27, Q-30 | Câu hỏi thiết kế Gate 1 | Đã đóng tại Gate 1 |
| Q-28 | Link delay measurement trên N540X-16Z8Q2C-D | Mở – xác minh Cisco + PoC-06 |
| Q-29 | Độ sâu SID trên N540X-16Z8Q2C-D | Mở – xác minh Cisco + PoC-07 |
| Q-31 | Tài liệu SR-PCE/Crosswork cho SRv6 multi-domain; hành vi khi mất cả 2 PCE | Mở – xác minh Cisco + PoC-04, PoC-08 |
| Q-32 | Bổ sung nguồn cho BFD, RR, bảo vệ biên, quản trị | Mở – Gate 1 quyết định không research thêm ở lượt HLD |
| Q-08 | Băng thông, tốc độ link, QoS | Mở |
| Q-09 | OOB, AAA, NTP | Mở |
| Q-10 | Giám sát, logging, telemetry | Mở |
| Q-11 | Tự động hóa | Mở |
| Q-12 | Yêu cầu bảo mật | Mở |
| Q-13 | Mốc thời gian, ngân sách | Mở |
| Q-14 | IPv4, số AS, khối ULA thật | Mở |
| Q-15 | Mục tiêu hội tụ, mức bảo vệ, SRLG | Mở |
| Q-17 | Định cỡ mở rộng | Mở |
| Q-18 | SR-PCE/Crosswork: sản phẩm, vị trí | Mở |
| Q-19 | MTU end-to-end | Mở |
| Q-20 | Số VRF/EVI, loại EVPN | Mở |
| Q-21 | Xác nhận A-05, A-09 (và A-10) | Mở |

---

## 15 Phụ lục

### 15.1 Decision Log

**Bảng 44 – Tóm tắt Decision Log** (đầy đủ tại `03-design/decision_log.yaml`; tất cả `approved` tại Gate 1)

| ID | Chủ đề | Quyết định tóm tắt | Category | Section |
| --- | --- | --- | --- | --- |
| DD-01 | Data plane | SRv6 uSID duy nhất, greenfield | PROJECT | 6.1.1, 6.1.3 |
| DD-02 | Định dạng SID | uSID F3216, locator /48; hw-module profile trên NCS 540 | REQD | 6.1.3 |
| DD-03 | IGP domain | 2 IS-IS instance, Level-2-only, uPE biên chạy cả hai | RCMD | 6.1.2 |
| DD-04 | Topology | 2 ring AGG-ACC + link AGG-1 - AGG-2; ring CELL-SITE + link UPEB-1 - UPEB-2 (2 instance) | PROJECT | 5.1, 6.1.1, 6.1.2 |
| DD-05 | Liên domain | Summary /40 theo algorithm + loopback, redistribution có policy/tag, UPA; ODN qua SR-PCE | RCMD | 6.1.5, 7.1, 9 |
| DD-06 | IP plan | ULA ví dụ, phân cấp chức năng/algorithm/domain/node | PROJECT | 6.1.4, 12 |
| DD-07 | Bảo vệ | TI-LFA mọi interface, mọi algorithm; microloop avoidance | RCMD | 6.1.6, 9 |
| DD-08 | Flex-Algo low-latency | Flex-Algo 128 metric delay | PROJECT | 6.1.7, 7.2 |
| DD-09 | Flex-Algo disjoint | Dual-plane 129/130 + SR-PCE disjoint giữa head-end | PROJECT | 6.1.7, 7.2 |
| DD-10 | SR-TE/ODN/PCE | ODN PCE-delegated, 2 SR-PCE, BGP-LS mỗi instance | REQD | 6.1.7, 7.3, 9 |
| DD-11 | RR | >= 2 RR, 2 failure domain (nguyên tắc/TBD) | PROJECT | 6.1.8 |
| DD-12 | MTU | Một MTU thống nhất; giá trị TBD | PROJECT | 6.1.9 |
| DD-13 | Ngoài phạm vi | Chỉ ghi handoff AGG - VN-2 | PROJECT | 6.1.10, 7.4 |
| DD-14 | Dịch vụ | Nguyên tắc behavior uSID theo dịch vụ | PROJECT | 6.1.8 |
| DD-15 | BFD | Tiêu chí/TBD | PROJECT | 6.1.6, 9 |
| DD-16 | Bảo mật biên | Nguyên tắc lọc biên, bảo vệ CP/MP (TBD) | PROJECT | 8 |
| DD-17 | Mạng quản trị | Tiêu chí/TBD | PROJECT | 11.1 |
| DD-18 | AAA | Tiêu chí/TBD | PROJECT | 11.2 |
| DD-19 | Đồng bộ thời gian | NTP >= 2 nguồn; PTP/SyncE ngoài phạm vi | PROJECT | 11.3 |
| DD-20 | Giám sát | Tiêu chí/TBD | PROJECT | 11.4 |
| DD-21 | Tự động hóa | Tiêu chí/TBD | PROJECT | 11.5 |

### 15.2 Ma trận traceability

**Bảng 45 – Yêu cầu -> section -> decision**

| Yêu cầu | Ưu tiên | Section | Decision |
| --- | --- | --- | --- |
| FR-01 | Must | 2, 5, 6.1 | DD-01, DD-02, DD-03, DD-05 |
| FR-02 | Must | 5.1, 5.2, 6.1.1, 6.1.2 | DD-03, DD-04 |
| FR-03 | Must | 6.1.2 | DD-03 |
| FR-04 | Must | 5.2, 6.1.5, 7.1, 13.2 | DD-05, DD-03, DD-06, DD-08, DD-10 |
| FR-05 | Must | 6.1.4 | DD-06, DD-02 |
| FR-06 | Should | 5.2, 6.1.10, 7.4 | DD-13 |
| FR-07 | Must | 5.1, 6.1.1, 6.1.3 | DD-01, DD-04, DD-05 |
| FR-08 | Must | 6.1.3, 6.1.4 | DD-01, DD-02, DD-06, DD-12 |
| FR-09 | Must | 6.1.8, 7 | DD-14, DD-11 |
| FR-10 | Must | 6.1.8, 6.1.9, 7 | DD-14, DD-11, DD-12 |
| FR-11 | Must | 6.1.8, 7 | DD-14, DD-11 |
| FR-12 | Must | 6.1.6, 9, 13.2 | DD-07, DD-15, DD-05, DD-04 |
| FR-13 | Must | 6.1.7, 7.2, 13.2 | DD-08, DD-09, DD-06 |
| FR-14 | Must | 6.1.7, 7.3, 13.2 | DD-10, DD-14 |
| FR-15 | Must | 6.1.2, 6.1.5 | DD-03, DD-05, DD-10 |
| FR-16 | Must | 5.1, 6.1.1, 12 | DD-04, DD-03, DD-06, DD-07 |
| CON-01 | Must | 6.1.1 | DD-01 |
| CON-02 | Must | 6.1.1 | DD-01 |
| CON-03 | Must | 6.1.5, 15 | DD-05 |
| CON-04 | Must | 3, 14 | DD-07, DD-10, DD-12 |
| CON-05 | Must | 1, 15 | – (ràng buộc loại tài liệu, đáp ứng bằng việc giữ nội dung ở mức HLD) |
| CON-06 | Must | 6.1.1, 12 | DD-01, DD-02 |
| CON-07 | Must | 6.1.1, 12 | DD-01, DD-02 |
| CON-08 | Must | 6.1.1, 6.1.3 | DD-01, DD-02 |
| CON-09 | Must | 6.1.10, 7.4, 8 | DD-13, DD-16 |
| CON-10 | Must | 3, 11.3 | DD-19 |
| CON-11 | Must | 3, 6.1.10, 8 | DD-13, DD-16 |
| CON-12 | Must | 6.1.4 | DD-06 |

### 15.3 Tài liệu tham chiếu

**Bảng 46 – Nguồn tham chiếu** (chi tiết và trích đoạn tại `02-research/source_registry.yaml`)

| ID | Tài liệu | Phiên bản | Tier |
| --- | --- | --- | --- |
| S-01 | Cisco Converged SDN Transport SRv6 Transport High Level Design (CST SRv6 1.0) – xrdocs.io | IOS-XR 7.8.1 | A (kiến trúc sư duyệt; registry ghi C) |
| S-02 | Converged SDN Transport Implementation Guide 5.0 – xrdocs.io | IOS-XR 7.5.2 | A (kiến trúc sư duyệt; registry ghi C) |
| S-03 | SR Configuration Guide ASR 9000 – Configure SRv6 with Micro-SIDs | 24.1.x-24.4.x | A |
| S-04 | SR Configuration Guide ASR 9000 – Configure SRv6 Traffic Engineering | 24.1.x-24.4.x | A |
| S-05 | SR Configuration Guide ASR 9000 – Configure SR for IS-IS | 24.1.x-24.4.x | A |
| S-06 | SR Configuration Guide ASR 9000 – Configure SR-PCE | 24.1.x-24.4.x | A |
| S-07 | SR Configuration Guide ASR 9000 – Enabling SR Flexible Algorithm | 24.1.x-24.4.x | A |
| S-08 | SR Configuration Guide ASR 9000 – Configure TI-LFA | 24.1.x-24.4.x | A |
| S-09 | Routing Configuration Guide ASR 9000 – Implementing IS-IS | 24.1.x-24.4.x | A |
| S-10 | SR Configuration Guide NCS 540 – Configure SRv6 | 24.1.x-24.4.x | A |
| S-11 | SR Configuration Guide NCS 540 – Configure SR-TE Policies | 24.1.x-24.4.x | A |
| S-12 | SR Configuration Guide NCS 540 – Configure SR for IS-IS | 24.1.x-24.4.x | A |
| S-13 | SR Configuration Guide NCS 540 – Enabling SR Flexible Algorithm | 24.1.x-24.4.x | A |
| S-14 | SR Configuration Guide NCS 540 – Configure TI-LFA | 24.1.x-24.4.x | A |
| S-15 | Routing Configuration Guide NCS 540 – Implementing IS-IS | 24.1.x-24.4.x | A |
| S-16 | Release Notes NCS 540, IOS XR 24.2.21 | 24.2.21 | A |
| S-17 | Release Notes NCS 540, IOS XR 24.2.1 | 24.2.1 | A |
| S-18 | Release Notes ASR 9000, IOS XR 24.2.21 | 24.2.21 | A |
| S-19 | Cisco TechNote 220485 – SRv6 Design and Migration Best Practices | Rev 1.0 | A |
| S-20 | Cisco NCS 540 Medium Density Routers Data Sheet | 2024-02-06 | A |
| S-21 | Cisco ASR 9000 5th Gen High-Density Multi-Rate Line Cards Data Sheet | Data sheet | A |
| S-22 | Cisco Feature Navigator | – (không trích tự động) | A |
| S-23 | RFC 8986 – SRv6 Network Programming | RFC | B |
| S-24 | RFC 9352 – IS-IS Extensions for SRv6 | RFC | B |
| S-25 | RFC 9800 – Compressed SRv6 Segment List Encoding | RFC | B |
| S-26 | RFC 9855 – TI-LFA using Segment Routing | RFC | B |
| S-27 | RFC 9929 – IGP Unreachable Prefix Announcement | RFC | B |
| INT-01 | Xác nhận hỗ trợ tính năng của kiến trúc sư (Feature Navigator), `00-input/internal/feature-support-confirmation.md` | 24.2.21 | internal |

### 15.4 Thuật ngữ

**Bảng 47 – Thuật ngữ và viết tắt**

| Thuật ngữ | Giải thích |
| --- | --- |
| AD | Administrative Distance – độ ưu tiên route giữa các nguồn định tuyến |
| AGG | Aggregation router – node tập trung của domain Aggregation & Access |
| AS (steering) | Automated Steering – tự động đưa lưu lượng dịch vụ vào SR policy/Flex-Algo theo color |
| BGP-LS | BGP Link-State – phân phối topology IGP tới SR-PCE |
| BFD | Bidirectional Forwarding Detection – phát hiện lỗi đường nhanh |
| CSG | Cell-Site Gateway – router tại trạm (N540X-16Z8Q2C-D) |
| CST | Cisco Converged SDN Transport – thiết kế tham chiếu của Cisco |
| ELAN / VPWS | Dịch vụ EVPN đa điểm / điểm-điểm |
| F3216 | Định dạng uSID: block 32 bit, uSID 16 bit |
| FAD | Flexible Algorithm Definition – định nghĩa metric/ràng buộc của Flex-Algo |
| Flex-Algo | Flexible Algorithm – tính đường IGP theo metric/ràng buộc riêng |
| H-Insert / H-Encaps | Chèn SRH vào gói / đóng gói IPv6 mới kèm SRH tại head-end |
| LPTS / CoPP | Cơ chế bảo vệ control plane trên IOS XR / Control Plane Policing |
| Locator | Prefix IPv6 định danh node trong SRv6 |
| MSD | Maximum SID Depth – số SID tối đa node xử lý được |
| NET | Network Entity Title – định danh IS-IS của node |
| ODN | On-Demand Next-hop – tạo SR policy theo color của route BGP |
| OOB | Out-of-band – mạng quản trị tách khỏi data plane |
| PCEP | Path Computation Element Protocol |
| PLR | Point of Local Repair – node thực hiện chuyển mạch bảo vệ |
| PoC | Proof of Concept – thử nghiệm lab trước LLD |
| RR | Route Reflector |
| SR-PCE | Segment Routing Path Computation Element |
| SRH | Segment Routing Header |
| SRLG | Shared Risk Link Group – nhóm link chung rủi ro (cùng cáp/duct) |
| TI-LFA | Topology Independent Loop-Free Alternate |
| UCF | uSID Carrier Format |
| ULA | Unique Local Address – dải IPv6 riêng (fc00::/7) |
| UPA | Unreachable Prefix Announcement – báo prefix con trong summary không đến được |
| uPE / UPEB | PE access / uPE biên (node border 2 instance) |
| uSID | Micro-SID – SID nén 16 bit của SRv6 (tương ứng NEXT-CSID của RFC 9800) |
| uN, uA, uB6 | Behavior uSID: node, adjacency, binding SID |
| uDT4/uDT6/uDT46, uDX2, uDT2U/uDT2M | Behavior uSID dịch vụ L3VPN, VPWS, ELAN |

---

## Đề xuất bổ sung (cho Agent 2)

Các mục dưới đây là điểm Agent 3 phát hiện khi viết, không tự quyết định. Đề nghị Agent 2 xem xét và cập nhật Decision Log, outline hoặc open_questions nếu phù hợp.

| # | Vấn đề | Vị trí | Đề xuất |
| --- | --- | --- | --- |
| P-01 | Tên behavior uN, uA được outline yêu cầu trích từ S-03-E15, nhưng registry chỉ có câu dẫn của section này, chưa có trích đoạn nguyên văn tên behavior | 6.1.3, Bảng 15 | Agent 1 bổ sung trích đoạn S-03 (và S-10) nêu đúng tên uN, uA cho 2 platform |
| P-02 | Ca split ring cell-site (lỗi kép, ví dụ link CSG-1 - CSG-2 và link UPEB-1 - UPEB-2): cả 2 uPE biên vẫn quảng bá summary CELL-SITE nhưng chỉ một bên đến được từng CSG. Hành vi UPA khi một ABR mất prefix còn ABR kia vẫn đến được chưa có tài liệu tier A. Registry có S-12-E06 "IS-IS Partition Detection and Leakage of Specific Route Advertisements" (7.10.1) có thể liên quan | 6.1.5 Bảng 22, 9 | Agent 2 đánh giá có cần decision/PoC bổ sung (vd thêm test vào PoC-02 hoặc PoC-10) và xem xét S-12-E06; hiện HLD chỉ ghi nhận |
| P-03 | Microloop avoidance SRv6 chỉ dẫn được S-19-E08 (TechNote chung, không gắn release, không nêu NCS 540); INT-01 không liệt kê microloop avoidance | 6.1.6 | Agent 1 bổ sung nguồn tier A cho microloop avoidance SRv6 trên ASR 9000 và NCS 540 @24.x; hoặc thêm vào PoC-05 (đã có trong nội dung test) |
| P-04 | DD-03 yêu cầu AD khác nhau giữa 2 instance trên uPE biên nhưng chưa nêu nguyên tắc instance nào được ưu tiên | 6.1.2, 6.1.5 | Agent 2 nêu nguyên tắc ưu tiên ở mức HLD hoặc ghi rõ để LLD |
| P-05 | Style guide yêu cầu ghi quy ước tên tạm vào assumptions; Brief chưa có assumption về tên node `<role>-<số>` và tên instance AGG-ACC/CELL-SITE | 3 | Agent 0/2 bổ sung assumption (vd A-11) |
| P-06 | Section 2 cần "hình tổng quan rút gọn từ SR-D-01" nhưng danh mục sơ đồ của outline không có ID cho hình này; Agent 3 đặt ID HLD-D-00 | 1 Bảng 3, 2 | Agent 2 bổ sung HLD-D-00 vào danh mục sơ đồ của outline |
| P-07 | DD-06 chỉ cho ví dụ /40 của Algo 0 (2 domain) và Algo 128 AGG-ACC; các /40 còn lại trong Bảng 18 suy theo quy tắc. Khối loopback và link không có ví dụ /40 nên HLD không ghi | 6.1.4 Bảng 18 | Agent 2 xác nhận các giá trị suy ra, hoặc bổ sung ví dụ /40 cho loopback/link vào DD-06 nếu muốn hiển thị |
| P-08 | Đường đi của Algo 129/130 qua ranh giới: DD-09 yêu cầu mỗi plane liên thông qua uPE biên khác nhau, nhưng summary theo algorithm được cả 2 uPE biên quảng bá (DD-05) | 6.1.7, 7.2 | Agent 2 làm rõ quan hệ giữa tô màu link và summary 129/130 tại 2 uPE biên (ở mức nguyên tắc), kiểm chứng PoC-01 |
| P-09 | MGMT-D-01 và MGMT-D-02 được vẽ ở dạng khung theo hướng tạm của DD-17..DD-20 vì pack yêu cầu bộ sơ đồ bắt buộc; điểm nối management VRF in-band tới hệ thống quản trị chưa có decision | 11.1, 11.4 | Vẽ lại khi có Q-09, Q-10; Agent 2 đưa "điểm thoát của management VRF" vào tiêu chí DD-17 |
| P-10 | State ghi kiến trúc sư cần xác nhận cách hiểu Q-27 (DD-05 mục e, R-17) ở Gate 2 | 6.1.5 | Người điều phối nêu điểm này khi trình Gate 2 |
