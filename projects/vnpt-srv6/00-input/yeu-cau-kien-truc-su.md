# Yêu cầu của kiến trúc sư – 2026-12-19

Nguồn: kiến trúc sư nhập trực tiếp qua lệnh /network-design (nguyên văn).

Thiết kế HLD mạng SRv6 cho VNPT với các input sau:
- file Topology.jpg là mô hình mạng, gồm 2 domain Cisco Aggregation & Access và Cisco Cell-Site Router
- Cisco Aggregation & Access là các router ASR9K chạy IOS-XR version 24.2.21
- Cisco Cell-Site Router là router NCS540 chạy IOS-XR 24.2.21
- IGP sử dụng IS-IS
- Tìm giải pháp kết nối giữa 2 domain từ tài liệu official của Cisco.
- Tự Thiết kế range IP
- Các thông tin nào chưa rõ hay hỏi thay vì tự ra quyết định
