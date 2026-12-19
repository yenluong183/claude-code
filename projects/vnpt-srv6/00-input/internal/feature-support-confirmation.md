# Xác nhận hỗ trợ tính năng – kiến trúc sư (tier: internal)

Ngày: 2026-12-19
Nguồn: kiến trúc sư xác nhận sau khi tra Cisco Feature Navigator (cfnng.cisco.com), IOS-XR 24.2.21.
Platform: ASR 9010 (line card thế hệ 5 – Lightspeed-Plus) và N540X-16Z8Q2C-D.

Nguyên văn xác nhận của kiến trúc sư: cả 2 platform ASR9010 và N540X-16Z8Q2C-D hỗ trợ các tính năng:

| Tính năng | ASR 9010 (LC gen 5) | N540X-16Z8Q2C-D |
| --- | --- | --- |
| SRv6 uSID (F3216) | Hỗ trợ | Hỗ trợ |
| SRv6 TI-LFA | Hỗ trợ | Hỗ trợ |
| SRv6 Flex-Algo | Hỗ trợ | Hỗ trợ |
| SRv6-TE / ODN | Hỗ trợ | Hỗ trợ |
| IS-IS multi-instance | Hỗ trợ | Hỗ trợ |
| uDT46 / EVPN ELAN trên SRv6 | Hỗ trợ | Hỗ trợ |

- Line card ASR 9010: xác nhận là thế hệ 5 (Lightspeed-Plus).
- Lưu ý: xác nhận này không thay đổi giới hạn đã ghi trong tài liệu official (vd SRv6-TE trên ASR 9000 chỉ hỗ trợ đường do PCE tính). Khi có mâu thuẫn chi tiết, ưu tiên trích đoạn tier A và ghi rủi ro.
- Kiến trúc sư yêu cầu: chạy tiếp, ghi rủi ro cho các gap còn lại.
