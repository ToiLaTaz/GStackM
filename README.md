# GStackM - Hệ thống Spawner & Stack Chuyên Nghiệp (Folia)

**Developer:** MinhTaz
**Hỗ trợ:** Folia, Paper, Spigot (1.20+)

GStackM là plugin tối ưu hóa hiệu suất server Minecraft bằng cách gộp quái vật, vật phẩm và lồng Spawner một cách thông minh, hỗ trợ hoàn hảo cho các server lớn chạy môi trường Folia.

---

## 🐲 Cơ chế Quái Vật (Mob Stack)
- **Gộp quái tự động:** Quái sinh ra từ lồng sẽ tự động gộp vào 1 con đại diện trong phạm vi 50x50x50.
- **Giới hạn Stack:** Mỗi thực thể đại diện chứa tối đa **5.000** quái.
- **Giới hạn khu vực:** Tối đa **5 con đại diện** trong cùng một khu vực (Tối đa 25.000 quái/vùng). Khi đạt giới hạn, spawner sẽ ngừng sinh quái để chống lag.
- **Cơ chế đánh quái:** Mỗi khi giết 1 con đại diện, số lượng stack sẽ **trừ đi 1**. Thực thể sẽ được hồi máu và tiếp tục tồn tại cho đến khi hết stack.

## 📦 Cơ chế Vật Phẩm (Item Stack)
- **Gộp vật phẩm nâng cao:** Vật phẩm rơi ra từ quái spawner gộp tối đa **256 đơn vị**.
- **Hiển thị thông minh:** Hiện tên thực thể item theo định dạng `Tên Vật Phẩm xSố lượng`.
- **Chỉ áp dụng cho Spawner:** Chỉ các vật phẩm rơi ra từ quái của Spawner mới được kích hoạt cơ chế gộp đặc biệt này.
- **An toàn Tuyệt đối:** Chống dupe, chống exploit, tối ưu hóa thực thể item dưới đất.

## ⛏ Cơ chế Lồng Spawner (Spawner Stack)
- **Gộp lồng:** Cầm lồng Minecraft trên tay + **Shift + Chuột phải** vào lồng đang đặt để gộp chồng lên nhau (Vô hạn hoặc theo config).
- **Hologram:** Hiển thị tên quái và số lượng lồng gộp phía trên khối Spawner (`Quái xSố lượng`).
- **Cơ chế đào lồng:**
    - **Yêu cầu:** Phải có phù phép **Mềm mại (Silk Touch)** để lấy lại vật phẩm lồng.
    - **Có Mềm mại:**
        - Đứng đào: Lấy 1 lồng, trừ 1 stack tại chỗ.
        - Shift đào: Lấy toàn bộ lồng đã gộp.
    - **Không có Mềm mại:**
        - Đứng đào: Phá hủy 1 lồng gộp, rớt EXP Minecraft mặc định.
        - Shift đào: Phá hủy toàn bộ lồng, rớt lượng lớn EXP tương ứng tổng stack.

## 🛠 Lệnh & Quyền hạn
- `/gstack reload` - Tải lại cấu hình plugin (Quyền: `gstack.admin`).
- Tích hợp trực tiếp với lồng Minecraft Vanilla, không cần lệnh lấy lồng riêng.

---

## ⚙ Cấu hình (config.yml)
```yaml
stack-settings:
  max-stack-per-entity: 5000
  max-representatives: 5
  scan-range: {x: 50, y: 50, z: 50}

spawner-settings:
  max-spawner-stack: -1 # -1 là vô hạn
  hologram:
    enabled: true
    format: "§e%type% §fx%amount%"

drop-settings:
  only-spawner-mobs: true
  max-item-stack: 256
  multiply-drops: true
  max-item-drops-to-render: 64
```

---
*Phát triển bởi MinhTaz với sự tối ưu hóa cao nhất cho môi trường đa luồng.*
