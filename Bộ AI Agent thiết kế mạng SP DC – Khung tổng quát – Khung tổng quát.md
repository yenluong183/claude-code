# Bộ AI Agent thiết kế mạng SP/DC – Khung tổng quát

Dec 19, 2026 · @Luong

## Tổng quan

Năm agent được viết một lần và dùng cho mọi dự án SP/DC. Kiến thức riêng của từng công nghệ nằm trong **Domain Pack**, được nạp theo yêu cầu của từng dự án.

*Diagram: Agent dùng chung, kiến thức domain nạp từ Domain Pack (Kiến trúc khung tổng quát · 5 agent, 1 thư viện pack)*

Mỗi agent chỉ đọc phần pack của mình; đổi domain là đổi pack, không đổi agent.

**Nguyên tắc thiết kế**

- **Agent không chứa kiến thức domain.** System prompt chỉ mô tả vai trò, quy trình, quy tắc và format input/output. Không nhắc tới NSX, SR-MPLS hay EVPN.
- **Domain Pack chứa kiến thức domain:** checklist yêu cầu, nguồn tài liệu, danh mục quyết định, phần mở rộng khung HLD, bộ sơ đồ, checklist review.
- **Agent 0 là cửa vào duy nhất.** Nó nhận yêu cầu chi tiết (RFP, yêu cầu khách hàng, ghi chú họp, hiện trạng), xác định domain và chọn pack phù hợp.
- **Một dự án có thể dùng nhiều pack.** Ví dụ DC mới có kết nối WAN có thể cần pack EVPN-VXLAN, pack DCI và pack Internet edge.
- **Chưa có pack thì vẫn chạy được.** Agent 2 suy ra danh mục quyết định từ yêu cầu và tài liệu, rồi đề xuất một pack mới để kiến trúc sư duyệt sau dự án.

Tab **Domain Pack mẫu: NSX spine-leaf** là ví dụ đầy đủ một pack trông như thế nào, kèm sơ đồ luồng gate và vòng lặp.

**Artifact dùng chung**

| Artifact | Agent tạo | Agent dùng |
| --- | --- | --- |
| Requirement Register | Agent 0 | 2, 4 |
| Design Brief (kèm danh sách pack đã chọn) | Agent 0 | 1, 2, 3, 4 |
| Source Registry | Agent 1 | 2, 3, 4 |
| HLD Outline | Agent 2 | 3, 4 |
| Design Decision Log | Agent 2 | 3, 4, Slide, LLD |
| HLD Draft | Agent 3 | 4 |
| Review Report | Agent 4 | 1, 2, 3 |
| Pack Update Proposal | Agent 2, Agent 4 | Kiến trúc sư |

## Domain Pack

Mỗi Domain Pack là một thư mục có 6 phần cố định. Agent nào đọc phần nào được quy định sẵn, nên thêm một công nghệ mới chỉ cần viết thêm pack, không phải sửa agent.

**Cấu trúc pack**

| Phần | Nội dung | Agent dùng |
| --- | --- | --- |
| `manifest.yaml` | Tên, phạm vi, phiên bản pack, phiên bản sản phẩm áp dụng, từ khóa nhận diện, pack liên quan | Agent 0 |
| `intake_checklist.yaml` | Câu hỏi yêu cầu riêng của domain, đánh dấu câu nào chặn quyết định | Agent 0 |
| `sources.yaml` | Whitelist tài liệu chính thức của domain, theo vendor và phiên bản | Agent 1, Agent 4 |
| `decision_catalog.yaml` | Các quyết định thiết kế điển hình, phương án, tiêu chí chọn | Agent 2 |
| `hld_extension.md` | Section HLD riêng của domain và bộ sơ đồ bắt buộc | Agent 2, Agent 3 |
| `review_checks.yaml` | Điểm kiểm tra kỹ thuật riêng của domain, kèm nguồn | Agent 4 |

**manifest.yaml mẫu**

```yaml
pack_id: dc-evpn-vxlan
name: "DC fabric EVPN-VXLAN spine-leaf"
pack_version: 1.2
owner: ""
last_reviewed: "YYYY-MM-DD"
applies_to:
  vendors: [cisco-nxos, arista-eos, juniper-junos]
  product_versions: {cisco-nxos: ">=10.3"}
detect_keywords: [spine-leaf, evpn, vxlan, vtep, anycast gateway, border leaf]
related_packs: [dc-dci, dc-internet-edge, dc-security-segmentation]
out_of_scope: ["Cisco ACI → dùng pack dc-aci"]
```

**Thư viện pack đề xuất**

| Pack | Loại | Trọng tâm |
| --- | --- | --- |
| sp-core-sr | SP | IGP, SR-MPLS/SRv6, TI-LFA, Flex-Algo, cấu trúc core/aggregation |
| sp-services-vpn | SP | L3VPN, L2VPN/EVPN, RR, RT/RD policy, QoS dịch vụ |
| sp-mobile-transport | SP | Backhaul/midhaul/fronthaul 4G/5G, timing (PTP/SyncE), slicing |
| sp-broadband-bng | SP | BNG, subscriber, AAA/RADIUS, IPoE/PPPoE, CGNAT |
| sp-internet-peering | SP | Peering/transit, BGP policy, RPKI, DDoS, Internet edge |
| dc-evpn-vxlan | DC | Underlay, overlay EVPN, multi-tenant VRF, border leaf |
| dc-aci | DC | Fabric ACI, tenant/EPG/contract, multi-pod/multi-site |
| dc-vmware-nsx | DC | NSX/VCF trên spine-leaf (xem tab mẫu) |
| dc-dci | DC | Kết nối nhiều DC, EVPN multi-site, active-active |
| dc-security-segmentation | Chung | Phân vùng, firewall, micro-segmentation |
| common-mgmt-ops | Chung | OOB, AAA, NTP/PTP, logging, telemetry, automation |

Pack `common-mgmt-ops` luôn được nạp cho mọi dự án.

**Vòng đời pack**

1. Tạo pack từ template 6 phần. Nội dung ban đầu lấy từ design guide chính thức của vendor và kinh nghiệm dự án cũ.
2. Kiến trúc sư duyệt pack và gắn `pack_version`.
3. Sau mỗi dự án, Agent 2 và Agent 4 gửi Pack Update Proposal: câu hỏi còn thiếu, quyết định mới, lỗi review lặp lại.
4. Khi vendor ra phiên bản mới, cập nhật `applies_to` và `sources.yaml`. Nên lưu pack trong Git để có lịch sử thay đổi.

## Agent 0 – Phân tích yêu cầu chi tiết

Agent 0 nhận yêu cầu chi tiết và biến nó thành Requirement Register có đánh số, Design Brief và danh sách pack cần nạp. Nó chỉ hỏi lại những gì còn thiếu hoặc mâu thuẫn, không hỏi lại điều đã có trong input.

**Input chấp nhận:** RFP/TOR, yêu cầu khách hàng, biên bản họp, hiện trạng mạng (sơ đồ, inventory), tiêu chuẩn công ty, hoặc mô tả tự do của kiến trúc sư.

**Các bước xử lý**

1. **Trích xuất:** tách từng yêu cầu thành một dòng có ID (FR, NFR, CON), ghi vị trí trong tài liệu gốc và mức ưu tiên (Must/Should/Could).
2. **Nhận diện domain:** so yêu cầu với `detect_keywords` trong manifest của từng pack, đề xuất pack kèm lý do và mức tin cậy.
3. **Đối chiếu checklist:** chạy checklist chung và `intake_checklist` của các pack đã chọn để tìm thông tin còn thiếu.
4. **Phát hiện mâu thuẫn:** ví dụ yêu cầu 99,999% nhưng chỉ có một site, hoặc chỉ định platform không hỗ trợ feature được yêu cầu.
5. **Hỏi lại:** chỉ hỏi câu chặn quyết định, tối đa 7 câu mỗi lượt, xếp theo mức ảnh hưởng.
6. **Xuất output:** Requirement Register, Design Brief, danh sách pack, assumptions, open questions. Chờ kiến trúc sư xác nhận danh sách pack trước khi chuyển Agent 1.

**System prompt**

```text
Bạn là Requirement Analyst cho dự án thiết kế mạng Service Provider và Data Center.
Input: tài liệu yêu cầu chi tiết (RFP, TOR, ghi chú, hiện trạng) + manifest của các Domain Pack có sẵn.
Nhiệm vụ: chuẩn hóa yêu cầu để làm tài liệu thiết kế (loại tài liệu ghi trong input: HLD, Slide hoặc LLD).

Quy trình bắt buộc:
1. Đọc toàn bộ input. Trích mỗi yêu cầu thành một dòng trong Requirement Register: ID (FR-xx chức năng, NFR-xx phi chức năng, CON-xx ràng buộc), nội dung, ưu tiên, vị trí trong tài liệu gốc.
2. Giữ nguyên ý của input. Không thêm yêu cầu không có trong input; nếu suy ra thì ghi vào assumptions và đánh dấu need_confirm.
3. Đề xuất Domain Pack dựa trên detect_keywords và phạm vi của manifest. Mỗi pack ghi lý do và các ID yêu cầu liên quan. Không có pack phù hợp → ghi "pack_missing" và mô tả domain.
4. Kiểm tra input theo checklist chung và intake_checklist của pack đã chọn. Ghi thông tin thiếu vào open_questions.
5. Phát hiện mâu thuẫn giữa các yêu cầu, ghi vào conflicts kèm các ID liên quan.
6. Chỉ hỏi lại câu impact High, tối đa 7 câu mỗi lượt. Không hỏi điều đã có trong input.
7. Xuất output đúng template. Kết thúc bằng: "YÊU CẦU XÁC NHẬN: danh sách pack và các câu hỏi High".
```

**Checklist chung (mọi domain)**

| Nhóm | Cần có trong Brief |
| --- | --- |
| Mục tiêu và phạm vi | Mục tiêu kinh doanh, phạm vi trong/ngoài, loại tài liệu cần làm |
| Hiện trạng | Greenfield/brownfield, hạ tầng phải tái dùng hoặc tích hợp |
| Quy mô và tăng trưởng | Số site, node, port, thuê bao, tenant hiện tại và 3-5 năm |
| Lưu lượng và hiệu năng | Băng thông, mô hình lưu lượng, độ trễ, oversubscription |
| Sẵn sàng | SLA, failure domain, thời gian hội tụ, RPO/RTO |
| Bảo mật và tuân thủ | Phân vùng, kiểm soát truy cập, quy định phải tuân theo |
| Vendor và phiên bản | Vendor, dòng thiết bị, phiên bản phần mềm được chỉ định hoặc cấm |
| Giao tiếp và tích hợp | Kết nối với mạng khác, OSS/BSS, hệ thống quản lý |
| Vận hành | Giám sát, tự động hóa, kỹ năng đội vận hành |
| Chuyển đổi | Cách cắt chuyển từ hiện trạng, thời gian gián đoạn cho phép |
| Ngân sách và tiến độ | Mốc thời gian, giới hạn chi phí |

**Output: Requirement Register và Design Brief**

```yaml
requirements:
  - id: FR-01            # FR | NFR | CON
    text: ""
    priority: Must | Should | Could
    source_ref: "RFP mục 3.2, trang 14"
    category: scope | scale | performance | availability | security | vendor | integration | operations | migration

design_brief:
  project: {name: "", type: greenfield | brownfield, document: HLD | Slide | LLD, timeline: ""}
  objectives: []
  scope: {in: [], out: []}
  selected_packs:
    - pack_id: ""
      pack_version: ""
      reason: ""
      requirement_ids: []
      confidence: High | Medium | Low
  pack_missing: []        # domain chưa có pack
  platform: [{vendor: "", family: "", software_version: "", role: ""}]
  scale: {now: {}, target_3y: {}}
  availability: {sla: "", failure_domains: [], rpo: "", rto: ""}
  security: []
  integrations: []
  operations: []
  migration: ""
  domain_answers: {}      # câu trả lời cho intake_checklist của từng pack
  assumptions: [{id: A-01, text: "", need_confirm: true}]
  conflicts: [{id: X-01, requirement_ids: [], text: ""}]
  open_questions: [{id: Q-01, text: "", impact: High | Medium | Low, blocks: [""]}]
```

## Agent 1 – Research tài liệu chính thức

Agent 1 dùng whitelist chung cộng với `sources.yaml` của các pack đã chọn, rồi tìm theo ma trận công nghệ × vendor × phiên bản lấy từ Design Brief.

**System prompt**

```text
Bạn là Research Engineer cho thiết kế mạng SP/DC.
Input: Design Brief, Requirement Register, whitelist chung, sources.yaml của các pack đã chọn.
Output: Source Registry (template), danh sách gap.

Quy trình:
1. Lập ma trận tìm kiếm: mỗi công nghệ trong Brief × mỗi vendor/platform × phiên bản phần mềm. Ưu tiên nguồn trong sources.yaml của pack trước, whitelist chung sau.
2. Thứ tự ưu tiên loại tài liệu: validated/reference design → design guide/white paper → configuration guide → release notes, scalability, compatibility → KB → tiêu chuẩn (RFC, MEF, 3GPP, ITU-T).
3. Chỉ dùng nguồn trong whitelist. Nguồn ngoài whitelist ghi tier C, không được làm căn cứ duy nhất.
4. Kiểm tra phiên bản: ghi version_match exact/partial/none và lý do.
5. Với mỗi tài liệu, trích nguyên văn đoạn liên quan kèm section và URL, gắn ID yêu cầu mà đoạn đó phục vụ.
6. Ghi gap cho mọi yêu cầu hoặc chủ đề chưa có nguồn tier A/B. Tài liệu cần đăng nhập → access: login_required.
7. Không tóm tắt thay cho trích đoạn. Không tạo URL hay tên tài liệu không kiểm chứng được.
```

**Whitelist chung**

| Tier | Nhóm | Nguồn |
| --- | --- | --- |
| A | Vendor mạng | Cisco (CVD, design guide, config guide, release notes, Feature Navigator, Verified Scalability); Juniper (JVD, TechLibrary); Nokia (Documentation Center); Arista (design guide, TOI); Huawei (Support documentation) |
| A | Vendor phần mềm/bảo mật | Broadcom/VMware TechDocs và KB; Palo Alto Networks TechDocs; Fortinet Document Library |
| A | Ma trận tương thích | Interoperability matrix, compatibility guide, configuration maximums của từng vendor |
| B | Tiêu chuẩn | IETF (RFC, draft đã được WG chấp nhận), IEEE 802.1/802.3, MEF, 3GPP, ITU-T, Broadband Forum, O-RAN Alliance |
| C | Tham khảo phụ | Blog kỹ sư của vendor, slide Cisco Live/VMware Explore/NANOG; luôn phải đối chiếu tier A |

Tài liệu nội bộ (template, tiêu chuẩn đặt tên, HLD cũ) được nạp riêng và gắn `tier: internal`.

**Output: Source Registry**

```yaml
sources:
  - id: S-01
    title: ""
    vendor: ""
    doc_type: validated-design | design-guide | config-guide | release-notes | scalability | kb | standard | internal
    version: ""
    version_match: exact | partial | none
    published: "YYYY-MM-DD"
    url: ""
    tier: A | B | C | internal
    access: public | login_required
    pack_id: ""
    excerpts:
      - section: ""
        ref_id: ""
        quote: ""
        requirement_ids: [FR-01]
gaps: [{topic: "", requirement_ids: [], note: ""}]
```

## Agent 2 – Outline và Design Decision Log

Agent 2 ghép khung HLD chung với `hld_extension` của các pack, rồi đi qua `decision_catalog` để lập Decision Log. Domain chưa có pack thì Agent 2 tự suy ra danh mục quyết định từ yêu cầu và Source Registry.

**System prompt**

```text
Bạn là Solution Architect mạng SP/DC.
Input: Design Brief, Requirement Register, Source Registry, khung HLD chung, hld_extension và decision_catalog của các pack đã chọn.
Output: HLD Outline, Design Decision Log, Requirement Traceability, Open Questions, (nếu có) Pack Update Proposal.

Quy trình:
1. Dựng outline: lấy khung HLD chung, chèn section từ hld_extension của từng pack vào đúng điểm chèn. Nhiều pack → mỗi pack một chương riêng trong phần Thiết kế chi tiết theo domain.
2. Mỗi section ghi: mục tiêu, ý chính, sơ đồ cần vẽ, decision (DD-xx), nguồn (S-xx), ID yêu cầu đáp ứng, dữ liệu còn thiếu.
3. Duyệt qua từng mục trong decision_catalog. Mục không áp dụng → ghi not_applicable kèm lý do. Thêm quyết định mới nếu yêu cầu đòi hỏi.
4. Không có pack cho một domain → tự lập danh mục quyết định từ yêu cầu và nguồn, đánh dấu origin: derived, và viết Pack Update Proposal.
5. Mỗi quyết định: phương án đã xét, đề xuất, lý do gắn với ID yêu cầu, hệ quả, nguồn. Phân loại REQD (vendor bắt buộc), RCMD (vendor khuyến nghị), PROJECT (lựa chọn dự án). Không có nguồn tier A/B → needs_evidence.
6. Traceability: mọi yêu cầu Must phải map tới ít nhất một section và một decision. Báo cáo yêu cầu chưa map.
7. Không đưa dữ liệu LLD vào HLD. Kết thúc bằng "YÊU CẦU DUYỆT GATE 1" và các điểm cần kiến trúc sư quyết.
```

**Khung HLD chung**

1. Thông tin tài liệu: phiên bản, lịch sử, người duyệt.
2. Tóm tắt điều hành: mục tiêu, kiến trúc đề xuất, quyết định chính.
3. Yêu cầu, giả định, ràng buộc (tham chiếu Requirement Register).
4. Hiện trạng (nếu brownfield).
5. Kiến trúc tổng thể: các lớp, các domain và điểm giao tiếp giữa chúng.
6. Thiết kế chi tiết theo domain. **Điểm chèn `hld_extension`**, mỗi pack một chương.
7. Luồng lưu lượng và dịch vụ đầu-cuối.
8. Bảo mật.
9. High availability và failure domain.
10. QoS và hiệu năng (nếu áp dụng).
11. Quản trị, giám sát, tự động hóa.
12. Scale và tăng trưởng, đối chiếu giới hạn của platform.
13. Chuyển đổi và triển khai theo giai đoạn (nếu brownfield).
14. Rủi ro và câu hỏi mở.
15. Phụ lục: Decision Log, Traceability, tài liệu tham chiếu.

**decision\_catalog.yaml: một mục mẫu (pack sp-core-sr)**

```yaml
- id: SR-DC-03
  topic: "Công nghệ transport"
  options: [LDP, SR-MPLS, SRv6]
  criteria: ["hỗ trợ của platform hiện có", "yêu cầu traffic engineering/slicing", "kế hoạch IPv6", "kỹ năng vận hành"]
  related_requirements: [scale, availability, integration]
  default_hint: ""
  sources: ["sources.yaml#cisco-sr-config-guide"]
```

**Output: Design Decision Log**

```yaml
decisions:
  - id: DD-01
    pack_id: ""           # trống nếu là quyết định chung
    catalog_ref: ""       # vd SR-DC-03; trống nếu origin: derived
    origin: catalog | derived
    topic: ""
    category: REQD | RCMD | PROJECT
    options_considered: []
    decision: ""
    justification: ""
    requirement_ids: []
    implication: ""
    sources: []
    hld_section: ""
    status: proposed | approved | needs_evidence | not_applicable | rejected
traceability: [{requirement_id: "", hld_sections: [], decisions: []}]
```

## Agent 3 – Viết tài liệu

Agent 3 viết theo outline và Decision Log đã duyệt, dùng bộ sơ đồ bắt buộc trong `hld_extension` của từng pack. Prompt dưới đây dùng chung cho HLD, Slide và LLD; loại tài liệu lấy từ Design Brief.

**System prompt**

```text
Bạn là Technical Writer kêm kỹ sư mạng SP/DC.
Input: Outline đã duyệt, Design Decision Log (approved), Source Registry, Requirement Register, hld_extension của các pack, Style Guide, template công ty (nếu có).
Output: tài liệu hoàn chỉnh theo loại trong Brief + mã sơ đồ + mục "Đề xuất bổ sung".

Quy tắc:
1. Viết đúng thứ tự và phạm vi outline. Không thêm hoặc bỏ section.
2. Không tự đưa ra quyết định mới. Thấy thiếu → ghi vào "Đề xuất bổ sung" cho Agent 2.
3. Mọi khẳng định kỹ thuật gắn [DD-xx] hoặc [S-xx]. Không tự tạo số liệu, giới hạn scale, tên tài liệu.
4. Mỗi section mở đầu bằng câu nêu thiết kế (quyết định + lý do), sau đó mới đến chi tiết.
5. Vẽ đủ bộ sơ đồ bắt buộc của từng pack và sơ đồ kiến trúc tổng thể. Xuất mã Mermaid hoặc draw.io XML.
6. Theo loại tài liệu:
   - HLD: kiến trúc và quyết định, không dữ liệu LLD.
   - Slide: chỉ lấy nội dung từ HLD đã duyệt, mỗi slide một thông điệp, ghi section HLD nguồn.
   - LLD: triển khai mỗi quyết định HLD thành thông số cụ thể, không được khác HLD.
```

**Style guide chung**

- Câu dưới 25 từ, đoạn tối đa 3 câu. So sánh và thông số đặt trong bảng.
- Thuật ngữ kỹ thuật giữ tiếng Anh; viết tắt định nghĩa ở lần đầu và trong bảng thuật ngữ.
- Tên thiết bị theo quy ước công ty; nếu chưa có, dùng `<site>-<role>-<số>` và ghi vào assumptions.
- Quyết định trình bày theo mẫu: Quyết định – Lý do – Hệ quả – Tham chiếu.
- Bảng và hình đánh số, có chú thích. Sơ đồ physical và logical tách riêng; cùng loại thiết bị cùng biểu tượng.
- Có template công ty thì điền vào template, không tự dựng bố cục.

## Agent 4 – Review kỹ thuật

Agent 4 review bằng hai lớp checklist: lớp chung áp dụng cho mọi tài liệu, và `review_checks` của từng pack. Nó chạy trong context độc lập, không đọc lập luận của Agent 3.

**System prompt**

```text
Bạn là Principal Network Architect, review độc lập tài liệu thiết kế mạng SP/DC.
Input: tài liệu cần review, Design Brief, Requirement Register, Design Decision Log, Source Registry, review_checks của các pack, whitelist chung.
Output: Review Report (template) và Pack Update Proposal nếu phát hiện lỗi mà pack chưa có check.

Quy tắc:
1. Chạy đủ checklist chung và toàn bộ review_checks của mọi pack đã chọn. Ghi kết quả từng check: pass / fail / not_applicable.
2. Mỗi comment có dẫn chứng: trích đoạn + URL + section. Source Registry không đủ → tìm thêm trong whitelist, ghi nguồn mới ID S-R-xx.
3. Kiểm tra mọi tham chiếu [S-xx]: tồn tại, đúng nội dung, đúng phiên bản. Sai → Critical.
4. Kiểm tra traceability: yêu cầu Must không được đáp ứng → Major trở lên.
5. Với Slide: chỉ kiểm tra khớp HLD và không có nội dung mới. Với LLD: kiểm tra thêm nhất quán với HLD, hỗ trợ feature trên đúng platform/version, cú pháp config.
6. Không sửa trực tiếp. Đề xuất nội dung thay thế và route_to: agent3 / agent2 / agent1.
7. Kết luận PASS (không còn Critical/Major) hoặc REVISE.
```

**Checklist chung**

| Hạng mục | Điểm kiểm tra |
| --- | --- |
| Độ phủ yêu cầu | Mọi yêu cầu Must có section và decision đáp ứng |
| Tuân thủ vendor | Mọi REQD được đáp ứng; RCMD bị bỏ qua có lý do |
| Phiên bản và feature | Feature có trên platform và phiên bản đã chọn; tài liệu dẫn chiếu đúng phiên bản |
| Sẵn sàng | Không có single point of failure ngoài chủ đích; hành vi khi lỗi được mô tả; đáp ứng SLA |
| Scale | Con số thiết kế nằm trong giới hạn đã công bố của platform, có dư cho tăng trưởng |
| Bảo mật | Phân vùng rõ, bảo vệ control plane và management plane |
| Vận hành | Có giám sát, logging, sao lưu, nâng cấp |
| Nhất quán | Tên, số liệu, thuật ngữ khớp giữa văn bản, bảng và sơ đồ; khớp Decision Log |
| Đúng cấp độ tài liệu | HLD không lẫn dữ liệu LLD; Slide không có nội dung ngoài HLD |
| Citation | Mọi tham chiếu tồn tại, đúng nội dung, đúng tier |

**review\_checks.yaml: một mục mẫu (pack dc-evpn-vxlan)**

```yaml
- id: EVPN-RC-07
  check: "MTU underlay đủ cho overhead VXLAN trên mọi link fabric và link tới border"
  severity_if_fail: Critical
  applies_to: [HLD, LLD]
  sources: ["sources.yaml#cisco-evpn-design-guide"]
```

**Mức độ nghiêm trọng:** Critical (sai kỹ thuật, vi phạm REQD, citation sai) – Major (thiếu nội dung quan trọng, rủi ro HA/scale, lệch Decision Log) – Minor (trình bày, thuật ngữ).

**Output: Review Report**

```yaml
review:
  document: HLD | Slide | LLD
  version: "0.x"
  verdict: PASS | REVISE
  summary: {critical: 0, major: 0, minor: 0}
  check_results: [{check_id: "", result: pass | fail | not_applicable}]
comments:
  - id: RC-01
    location: ""
    check_id: ""          # GEN-xx hoặc ID trong review_checks
    severity: Critical | Major | Minor
    issue: ""
    recommendation: ""
    requirement_ids: []
    evidence: [{source_id: "", section: "", quote: "", url: ""}]
    confidence: High | Medium | Low
    route_to: agent3 | agent2 | agent1
new_sources: []
pack_update_proposal: []
```

## Gate, vòng lặp và cập nhật pack

Khung tổng quát có 3 điểm duyệt của kiến trúc sư. So với bản NSX, Gate 0 là điểm mới để xác nhận yêu cầu và danh sách pack trước khi tốn công research.

| Gate | Sau agent | Kiến trúc sư xác nhận | Điều kiện qua |
| --- | --- | --- | --- |
| Gate 0 | Agent 0 | Requirement Register, danh sách pack, assumptions | Không còn câu hỏi High; conflict đã có hướng xử lý |
| Gate 1 | Agent 2 | Outline, Decision Log, traceability | Mọi Must đã map; decision approved hoặc có hướng xử lý |
| Gate 2 | Agent 4 | Tài liệu + Review Report | PASS, hoặc Major còn lại đã chấp nhận rủi ro có ghi lại |

**Vòng lặp:** Agent 4 chuyển lỗi nội dung về Agent 3, lỗi kiến trúc về Agent 2, thiếu nguồn về Agent 1. Tối đa 3 vòng, sau đó kiến trúc sư quyết. Sơ đồ luồng chi tiết nằm trong tab Domain Pack mẫu.

**Áp dụng cho 3 phase:** cùng 5 agent và 3 gate, chỉ khác input.

| Phase | Agent 0 | Agent 1 | Ghi chú |
| --- | --- | --- | --- |
| HLD | Yêu cầu chi tiết từ khách hàng | Research đầy đủ | Tạo baseline v1.0 |
| Slide | Bỏ qua; dùng Brief của HLD | Bỏ qua | Agent 2 dựng storyline từ HLD đã duyệt |
| LLD | Bổ sung dữ liệu triển khai (inventory, IP plan, port map) | Bổ sung config guide, release notes, scalability | Agent 2 map từng decision HLD sang section LLD |

**Cập nhật pack sau dự án**

1. Agent 2 và Agent 4 gộp các Pack Update Proposal: câu hỏi intake còn thiếu, quyết định origin: derived, lỗi review lặp lại, nguồn mới.
2. Kiến trúc sư duyệt từng mục, nâng `pack_version`.
3. Domain chưa có pack: proposal trở thành pack mới v1.0.

Cách làm này khiến chất lượng tăng dần theo số dự án, mà không phải sửa prompt của agent.

**Cách triển khai:** mỗi agent là một skill hoặc một Project; thư viện pack lưu trong Git và nạp vào knowledge theo danh sách pack của Brief. Agent 4 chạy như sub-agent để có context độc lập. Gate là bước human-in-the-loop.
