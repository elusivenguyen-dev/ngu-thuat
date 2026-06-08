# BỘ CƠ SỞ DỮ LIỆU NGHIÊN CỨU NGŨ THUẬT (五術)
## Giai Đoạn 1: Thu Thập Tài Liệu, Hệ Thống Hóa Lý Thuyết, Xây Dựng Cơ Sở Dữ Liệu

---

## 📁 Danh Sách File

| STT | Tên File | Định Dạng | Mô Tả | Số Bản Ghi |
|-----|----------|-----------|-------|------------|
| 1 | `CS_Tai_Lieu_Tham_Khao.csv` | CSV | Cơ sở dữ liệu tài liệu tham khảo cổ điển | 20 |
| 2 | `CS_Thuat_Ngu_Chuyen_Mon.csv` | CSV | Cơ sở dữ liệu thuật ngữ chuyên môn | 30 |
| 3 | `CS_Mon_Hoc_Ngu_Thuat.csv` | CSV | Cơ sở dữ liệu 5 môn Ngũ Thuật | 5 |
| 4 | `CS_Quan_He_Cac_Mon.csv` | CSV | Cơ sở dữ liệu quan hệ giữa các môn | 15 |
| 5 | `CS_Meta_Architecture.json` | JSON | Kiến trúc meta, lộ trình học, phương pháp luận | 4 layers + 6 steps + 12 levels |
| 6 | `Nghien_Cuu_Phat_Trien_Phuong_Phap_Luan_Ngu_Thuat.md` | Markdown | Tài liệu nghiên cứu tổng hợp | ~36,000 từ |

---

## 📊 Cấu Trúc Từng CSDL

### 1. CS_Tai_Lieu_Tham_Khao.csv
Các trường: `ID`, `Tên_Tiếng_Hán`, `Tên_Tiếng_Việt`, `Tên_Tiếng_Anh`, `Môn_Ngũ_Thuật`, `Thể_Loại`, `Thời_Kỳ`, `Nội_Dung_Chính`, `Mức_Độ_Quan_Trọng`, `Trạng_Thái_Số_Hóa`

### 2. CS_Thuat_Ngu_Chuyen_Mon.csv
Các trường: `ID`, `Thuật_Ngữ_Hán`, `Phiên_Âm`, `Dịch_Nghĩa`, `Phân_Loại`, `Môn_Liên_Quan`, `Giải_Thích_Chi_Tiết`

### 3. CS_Mon_Hoc_Ngu_Thuat.csv
Các trường: `ID`, `Môn`, `Tên_Hán`, `Tên_Việt`, `Tên_Anh`, `Mô_Tả`, `Thành_Phần`, `Lý_Thuyết_Nền`, `Ứng_Dụng`, `Mức_Độ_Phức_Tạp`, `Tài_Liệu_Chính`

### 4. CS_Quan_He_Cac_Mon.csv
Các trường: `Từ_Môn`, `Đến_Môn`, `Loại_Quan_Hệ`, `Mô_Tả`

### 5. CS_Meta_Architecture.json
Cấu trúc:
```json
{
  "framework_name": "Ngũ Thuật Methodology",
  "layers": ["Triết Lý Nền Tảng", "Hệ Thống Ngũ Thuật", "Hệ Thống Phụ Trợ", "Ứng Dụng Hệ Thống"],
  "methodology_model": { "Thiên-Địa-Nhân-Thời-Vị-Hành": 6 bước },
  "learning_pathway": { 12 cấp độ }
}
```

---

## 🔗 Quan Hệ Giữa Các CSDL

```
CS_Tai_Lieu_Tham_Khao
    │
    ├── Liên kết với CS_Mon_Hoc_Ngu_Thuat (qua Môn_Ngũ_Thuật)
    │
CS_Mon_Hoc_Ngu_Thuat
    │
    ├── Liên kết với CS_Quan_He_Cac_Mon (qua Từ_Môn / Đến_Môn)
    │
    ├── Liên kết với CS_Thuat_Ngu_Chuyen_Mon (qua Môn_Liên_Quan)
    │
CS_Thuat_Ngu_Chuyen_Mon
    │
    └── Hỗ trợ tra cứu cho toàn bộ hệ thống
    │
CS_Meta_Architecture
    │
    └── Tổng hợp toàn bộ framework
```

---

## 📝 Hướng Dẫn Sử Dụng

1. **Nghiên cứu lý thuyết**: Đọc `Nghien_Cuu_Phat_Trien_Phuong_Phap_Luan_Ngu_Thuat.md`
2. **Tra cứu tài liệu**: Mở `CS_Tai_Lieu_Tham_Khao.csv` để tìm kinh điển theo môn
3. **Tra cứu thuật ngữ**: Mở `CS_Thuat_Ngu_Chuyen_Mon.csv` để tìm định nghĩa
4. **Phân tích quan hệ**: Mở `CS_Quan_He_Cac_Mon.csv` để hiểu tương tác giữa các môn
5. **Xây dựng ứng dụng**: Đọc `CS_Meta_Architecture.json` để hiểu framework

---

## 🔄 Giai Đoạn Tiếp Theo (Đề Xuất)

- **Giai đoạn 2**: Nghiên cứu định lượng, xây dựng mô hình, kiểm chứng thực nghiệm
- **Giai đoạn 3**: Phát triển ứng dụng, xây dựng phần mềm, triển khai giáo dục
- **Giai đoạn 4**: Hoàn thiện hệ thống, hội nhập quốc tế, phát triển bền vững

---

*Biên soạn: 2026-06-08*
*Framework: Ngũ Thuật Methodology v1.0*
