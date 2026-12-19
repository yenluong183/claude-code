# HLD extension – sp-core-sr
<!-- Điểm chèn: chương 6 của khung HLD chung, một chương "Thiết kế SR transport" -->

## Section
### 6.x.1 Kiến trúc transport và phân vai node – SR-DC-01, SR-DC-04
- Vai trò từng lớp (core/aggregation/access/cell-site), platform mỗi vai trò, data plane.
### 6.x.2 Thiết kế IGP và ranh giới domain – SR-DC-03
- Instance/level, node border, metric, overload bit, hello/timer.
### 6.x.3 Segment Routing / SRv6 – SR-DC-01, SR-DC-02
- Định dạng SID, loại SID dùng (End, End.X, End.DT4/DT6/DT46, End.DX2…), behavior trên từng vai trò.
### 6.x.4 Quy hoạch địa chỉ và locator – SR-DC-06
- Phân cấp khối địa chỉ, locator theo domain/vùng/node/Flex-Algo, summarization. Chỉ quy tắc và khối tổng ở HLD; địa chỉ từng node để LLD.
### 6.x.5 Kết nối giữa các domain – SR-DC-05
- Cơ chế đạt reachability end-to-end, hành vi khi lỗi, dẫn chiếu thiết kế của vendor.
### 6.x.6 Bảo vệ và hội tụ – SR-DC-07
### 6.x.7 Flex-Algo và SR-TE/ODN/PCE – SR-DC-08, SR-DC-09
### 6.x.8 BGP overlay và Route Reflector – SR-DC-10
### 6.x.9 MTU – SR-DC-11
### 6.x.10 Giao tiếp với mạng ngoài phạm vi – SR-DC-12

## Bộ sơ đồ bắt buộc
| ID | Sơ đồ | Loại | Nội dung tối thiểu |
| --- | --- | --- | --- |
| SR-D-01 | Topology vật lý | physical | Mọi vai trò node, ring, link giữa domain, platform |
| SR-D-02 | IGP domain | logical | Ranh giới domain/level, node border |
| SR-D-03 | Locator và summarization | logical | Khối locator theo domain/vùng, điểm summarize |
| SR-D-04 | Luồng end-to-end giữa domain | logical | Đường dịch vụ từ access tới aggregation, SID list/ODN nếu có |
| SR-D-05 | Bảo vệ khi lỗi | logical | Đường primary và backup TI-LFA cho link/node điển hình trên ring |
| SR-D-06 | Flex-Algo / SR-TE | logical | Plane theo Flex-Algo, vị trí PCE (nếu dùng) |
