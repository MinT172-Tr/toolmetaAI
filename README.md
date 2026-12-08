# FB News Agent

Tool tự động cào tin, chấm điểm, tóm tắt/dịch, viết bài theo văn phong từng kênh và đăng lên nhiều Facebook Page qua Meta Graph API.

## Tính năng
1. Cào tin từ các nguồn đã cấu hình (RSS/API)
2. Viết bài theo văn phong bài mẫu của từng kênh
3. Chấm điểm tin, ưu tiên tin điểm cao
4. Quản lý nhiều Facebook Page (Graph API) — mỗi kênh là một Agent tùy chỉnh
5. Gắn frame, logo lên ảnh
6. Tóm tắt và dịch tin sang tiếng Việt
7. Lịch đăng cho từng kênh
8. Log, thống kê, báo cáo

## Cấu trúc
- `backend/` — API, crawler, pipeline AI, scheduler
- `frontend/` — giao diện quản trị
- `docs/` — tài liệu

## Bắt đầu
```bash
cp .env.example .env   # điền key
```
