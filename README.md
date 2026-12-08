# MARS – Sửa lỗi công cụ MIPS X-Ray

Bản sửa lỗi công cụ mô phỏng datapath **MIPS X-Ray** trong MARS 

**Sinh viên:** Bạch Thành Đức – MSSV: 25520318 | **Môn:** Thực hành Kiến trúc máy tính (UIT)

## Nội dung chính đã sửa
- **Sơ đồ nền (`datapath.png`):** Đấu lại đúng dây `Jump` và `PCSrc`, thêm hằng số `4` và nhãn chân `0`/`1` cho 5 bộ MUX.
- **Tín hiệu & đường dữ liệu (`XML`):** Sửa trạng thái tín hiệu (`RegDst`, `ALUSrc`, `MemtoReg`, `ALUOp`, `Jump`), tắt các nhánh không dùng, sửa mã `$s6` gây crash và 3 sơ đồ con (`Control`, `ALU Control`, `Registers`).
- **Logic hiển thị (`Java`):** Branch rẽ nhánh theo giá trị thanh ghi thật, sửa in lệnh/offset âm, khắc phục rò rỉ Timer và lỗi vẽ đè giao diện *(tất cả vị trí sửa đều có ghi chú `// Fix:`)*.

## Cách chạy thử
1. Giải nén `MARS-main.zip` vào thư mục **không dấu tiếng Việt**.
2. Mở `Mars.jar` (nhấp đúp hoặc chạy `java -jar Mars.jar`).
3. Mở `test_mips_xray.asm` → nhấn **F3** → **Tools → MIPS X-Ray** → **Connect to MIPS** → nhấn **F7** để xem từng lệnh.
