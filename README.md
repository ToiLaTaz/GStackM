# GStackM Wiki - Hệ thống Spawner & Stack Folia

**Developer:** MinhTaz
**Hỗ trợ:** Folia, Paper, Spigot (1.20+)
**Phiên bản:** 1.1

## 🌟 Giới thiệu
GStackM là giải pháp tối ưu hóa hiệu suất server Minecraft hàng đầu cho môi trường đa luồng (Folia). Plugin tập trung vào việc xử lý thông minh các thực thể (mobs), vật phẩm (items) và lồng sinh quái (spawners) để giảm thiểu tài nguyên sử dụng trong khi vẫn giữ nguyên trải nghiệm gameplay hấp dẫn.

---

## � Tính năng

### 1. Hệ thống Spawner Stack
- **Gộp lồng thủ công:** Người chơi cầm Spawner trên tay và **Shift + Chuột phải** vào Spawner đã đặt để gộp.
- **Tăng tốc độ sinh quái:** Thay vì spawn nhiều quái, spawner gộp sẽ tăng số lượng mob sinh ra trong một lần hoặc gộp mob ngay khi sinh ra.
- **Hologram:** Hiển thị thông tin trực quan trên lồng (Ví dụ: `Zombie x10`).
- **Cơ chế thu hoạch (Silk Touch):**
  - **Đứng đào:** Lấy 1 spawner từ stack.
  - **Shift + Đào:** Lấy toàn bộ stack spawner.
  - *Không có Silk Touch sẽ chỉ nhận được EXP.*

### 2. Hệ thống Mob Stack
- **Chỉ gộp quái Spawner:** Quái tự nhiên được giữ nguyên để bảo đảm trải nghiệm survival.
- **Spawn theo Timer:** Sử dụng cơ chế timer định kỳ (mặc định 40s) thay vì sinh quái ngẫu nhiên liên tục, giúp giảm lag đáng kể.
- **Cơ chế cộng dồn:** Khi đến chu kỳ spawn, plugin tìm mob gần đó để cộng thêm chỉ số stack thay vì tạo entity mới.
- **Despawn:** Tự động xóa mob spawner nếu không có người chơi gần đó trong thời gian dài (Configurable).

### 3. Hệ thống Item Stack
- **Gộp thông minh:** Tự động gộp vật phẩm rơi ra từ quái spawner.
- **Hiển thị:** Tên vật phẩm + số lượng (Ví dụ: `Thịt thối x64`).
- **Tối ưu:** Giảm số lượng entity item trên mặt đất.

---

## ⚙ Cấu hình & Tùy chỉnh

### 📄 `config.yml`
File cấu hình chính của plugin.

```yaml
# Cài đặt Mob Stack
stack-settings:
  max-stack-per-entity: 5000     # Số lượng stack tối đa cho 1 mob
  max-representatives: 5         # Số lượng mob đại diện tối đa trong 1 vùng
  mob-stack-radius: 5            # Bán kính tìm mob để gộp

# Cài đặt Spawner
spawner-settings:
  max-spawner-stack: -1          # Giới hạn gộp lồng (-1 là không giới hạn)
  spawn-period: 800              # Chu kỳ spawn (ticks). 20 ticks = 1s.
  activation-range: 16           # Khoảng cách người chơi cần đứng gần để spawner hoạt động
  hologram:
    enabled: true                # Bật/tắt hologram trên spawner
    format: "&e%type% &fx%amount%" # Định dạng hologram

# Cài đặt Despawn (Xóa quái)
despawn-settings:
  enabled: true                  # Bật tính năng
  time: 600                      # Thời gian (giây) không có người chơi sẽ xóa mob
  player-check-range: 32         # Phạm vi kiểm tra người chơi

# Cài đặt Drop
drop-settings:
  only-spawner-mobs: true        # Chỉ gộp item từ quái spawner
```

### 📄 `mobs.yml` (Tùy chỉnh Hiển thị)
Tại đây bạn có thể dịch tên quái, lore của lồng spawner và định dạng tên lồng.

```yaml
# Định dạng tên hiển thị của Spawner Item
# %name% sẽ được thay thế bằng tên mob (ở dưới)
display-name: "&e&l%name% &fSpawner"

# Lore (mô tả) của Spawner Item
spawner-lore:
  - ""
  - "&7> Ngồi để gộp lồng"
  - "&7> Ngồi để tháo toàn bộ"
  - ""
  - "&e> bbinverse.site"

# Tên hiển thị của từng loại Mob
names:
  PIG: "Heo"
  ZOMBIE: "Thây Ma"
  SKELETON: "Bộ Xương"
  # Thêm các mob khác tại đây...
```

---

## � Lệnh & Quyền hạn (Commands & Permissions)

| Lệnh | Mô tả | Quyền hạn |
|------|-------|-----------|
| `/gstack reload` | Tải lại toàn bộ file cấu hình (`config.yml`, `mobs.yml`, `data`). | `gstack.admin` |
| `/gstack give <player> <type> [amount]` | Trao Spawner cho người chơi với tên và lore chuẩn. | `gstack.admin` |

---

## ❓ Câu hỏi thường gặp (FAQ)

**Q: Plugin có hỗ trợ Paper/Spigot thường không?**
A: Có! Tuy được tối ưu cho Folia, GStackM vẫn hoạt động tốt trên Paper và Spigot 1.20+.

**Q: Tại sao quái tự nhiên không gộp?**
A: Đây là tính năng. Plugin tập trung tối ưu hóa farm quái (spawners) mà không làm ảnh hưởng đến trải nghiệm sinh tồn tự nhiên.

**Q: Làm sao để đổi tên Spawner thành tiếng Việt?**
A: Bạn hãy chỉnh sửa file `mobs.yml`. Thay đổi `display-name` và danh sách `names`.

---
*Wiki được cập nhật lần cuối cho phiên bản 1.1.*
