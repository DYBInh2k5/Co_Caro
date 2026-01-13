# 🎯 Cờ Caro - Game Online

Trò chơi Cờ Caro (Tic-tac-toe & Gomoku) với nhiều chế độ chơi thú vị, được phát triển bằng HTML, CSS và JavaScript thuần túy.

## 🌟 Tính năng nổi bật

### 🎮 Nhiều chế độ chơi
- **🎯 Cờ Caro Cổ điển (3x3)**: Cần 3 quân liên tiếp để thắng
- **🏆 Gomoku (15x15)**: Cần 5 quân liên tiếp để thắng  
- **🖥️ Chơi với Máy**: 3 độ khó - Ngẫu nhiên, Phòng thủ, Tấn công
- **🤖 Chơi với AI**: AI thông minh với thuật toán Minimax
- **👥 2 Người chơi**: Chơi cùng bạn bè

### ✨ Tính năng nâng cao
- **🎵 Âm thanh**: Hiệu ứng âm thanh cho mỗi hành động
- **⏱️ Đếm thời gian**: Timer cho mỗi ván đấu
- **📊 Thống kê chi tiết**: Tỷ lệ thắng, thời gian trung bình, chuỗi thắng
- **💾 Lưu trữ**: Tự động lưu điểm số và thống kê
- **🔄 Hoàn tác**: Undo nước đi (chế độ AI/Máy)
- **💡 Gợi ý**: Hint nước đi tốt nhất
- **📱 Responsive**: Tối ưu cho mọi thiết bị

### 🎨 Giao diện đẹp
- **🌈 Gradient background**: Màu sắc hiện đại
- **✨ Animation**: Hiệu ứng mượt mà
- **🎯 UX/UI**: Thiết kế thân thiện người dùng
- **🌙 Fullscreen**: Chế độ toàn màn hình

## 🚀 Demo

### 🎮 Phiên bản đầy đủ
Mở file `caro-final.html` trong trình duyệt để trải nghiệm đầy đủ tính năng.

### 🎯 Phiên bản đơn giản  
Mở file `caro-simple.html` để chơi nhanh với máy.

## 📖 Cách chơi

### 🎯 Cờ Caro Cổ điển (3x3)
- Hai người chơi lần lượt đặt X và O
- Người đầu tiên có 3 quân liên tiếp (ngang/dọc/chéo) thắng

### 🏆 Gomoku (15x15)
- Tương tự nhưng cần 5 quân liên tiếp để thắng
- Chiến thuật phức tạp hơn với bàn cờ lớn

### 🤖 Chơi với AI
- **Dễ**: AI chơi ngẫu nhiên
- **Trung bình**: AI thỉnh thoảng mắc lỗi
- **Khó**: AI sử dụng thuật toán Minimax, rất khó thắng

### 🖥️ Chơi với Máy
- **Ngẫu nhiên**: Máy chọn nước đi ngẫu nhiên
- **Phòng thủ**: Máy ưu tiên chặn người chơi
- **Tấn công**: Máy ưu tiên thắng và chọn vị trí chiến lược

## ⌨️ Phím tắt

| Phím | Chức năng |
|------|-----------|
| `R` | Reset game |
| `H` | Hiện/ẩn luật chơi |
| `U` | Hoàn tác (chế độ AI/Máy) |
| `Space` | Gợi ý nước đi |
| `S` | Bật/tắt âm thanh |
| `F` | Chế độ toàn màn hình |

## 🛠️ Công nghệ sử dụng

- **HTML5**: Cấu trúc trang web
- **CSS3**: Styling và animation
- **JavaScript ES6+**: Logic game và AI
- **LocalStorage**: Lưu trữ dữ liệu
- **Web Audio API**: Âm thanh
- **Responsive Design**: Tương thích mobile

## 📁 Cấu trúc project

```
Co_Caro/
├── caro-final.html      # Phiên bản đầy đủ tính năng
├── caro-simple.html     # Phiên bản đơn giản
├── test-computer.html   # File test chế độ máy
├── README.md           # Tài liệu dự án
└── LICENSE            # Giấy phép MIT
```

## 🎯 Thuật toán AI

### Minimax Algorithm
- Sử dụng thuật toán Minimax với Alpha-Beta pruning
- Đánh giá tất cả nước đi có thể
- Chọn nước đi tối ưu nhất

### Computer Logic
- **Ngẫu nhiên**: `Math.random()`
- **Phòng thủ**: Kiểm tra và chặn nước thắng của người chơi
- **Tấn công**: Ưu tiên thắng → chặn → vị trí chiến lược

## 🌟 Screenshots

### 🎮 Giao diện chính
![Main Interface](https://via.placeholder.com/600x400/667eea/ffffff?text=Cờ+Caro+Pro)

### 🤖 Chế độ AI
![AI Mode](https://via.placeholder.com/600x400/e74c3c/ffffff?text=AI+Mode)

### 📊 Thống kê
![Statistics](https://via.placeholder.com/600x400/2ecc71/ffffff?text=Statistics)

## 🚀 Cài đặt và chạy

### Cách 1: Tải về và chạy local
```bash
# Clone repository
git clone https://github.com/DYBInh2k5/Co_Caro.git

# Vào thư mục
cd Co_Caro

# Mở file trong trình duyệt
# Cách 1: Double-click vào caro-final.html
# Cách 2: Dùng Live Server (VS Code extension)
```

### Cách 2: GitHub Pages
Truy cập: `https://dybinhk5.github.io/Co_Caro/caro-final.html`

## 🤝 Đóng góp

Mọi đóng góp đều được chào đón! Hãy:

1. Fork repository
2. Tạo branch mới (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Mở Pull Request

## 📝 Roadmap

### 🔮 Tính năng sắp tới
- [ ] 🌐 **Multiplayer Online**: Chơi online với bạn bè
- [ ] 🏆 **Tournament Mode**: Giải đấu với nhiều người
- [ ] 🎨 **Themes**: Nhiều giao diện đẹp
- [ ] 🔊 **Sound Pack**: Bộ âm thanh đa dạng
- [ ] 📱 **PWA**: Progressive Web App
- [ ] 🤖 **AI Levels**: Thêm nhiều độ khó AI
- [ ] 📈 **Analytics**: Phân tích chi tiết gameplay
- [ ] 🏅 **Achievements**: Hệ thống thành tựu

### 🐛 Bug fixes
- [ ] Tối ưu hiệu suất trên mobile cũ
- [ ] Cải thiện AI response time
- [ ] Fix minor UI glitches

## 📄 License

Dự án này được phân phối dưới giấy phép MIT. Xem file `LICENSE` để biết thêm chi tiết.

## 👨‍💻 Tác giả

**DYBInh2k5**
- GitHub: [@DYBInh2k5](https://github.com/DYBInh2k5)
- Email: [your-email@example.com]

## 🙏 Cảm ơn

- Cảm ơn cộng đồng JavaScript Việt Nam
- Inspiration từ các game Cờ Caro cổ điển
- Icons từ Unicode Emoji

## ⭐ Hỗ trợ dự án

Nếu bạn thích dự án này, hãy cho một ⭐ trên GitHub!

---

**🎯 Chơi ngay và thử thách bản thân với AI thông minh!**