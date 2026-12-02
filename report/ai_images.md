# Ảnh sinh bằng AI

- Model / công cụ:
  - Công cụ tạo ảnh của Google Gemini (**Gemini Nano Banana / Imagen 3**), xuất ảnh định dạng PNG tỷ lệ ngang `16:9` (độ phân giải `2752×1536`), góc nhìn camera hành trình gắn trong khoang lái ô tô (`dashcam view`).
  - Hỗ trợ hậu kiểm và gán nhãn bằng công cụ `scripts/label_ai.py` (`out/label_ai.html`) xuất chuẩn `CVAT for images 1.1` (`ai_images/boxes.xml`).

- Prompt (ghi các prompt đã dùng):
  - **Nhóm G1 (Trẻ em xuất hiện từ sau xe buýt đang đỗ · `g1_01.png` – `g1_05.png`):**
    `realistic dashcam photo from driver view, Vietnamese residential street with tube houses, a school child stepping out from behind the front of a parked city bus, clear daytime, wide angle 16:9`
  - **Nhóm G2 (Đêm mưa, người băng qua đường · `g2_01.png` – `g2_05.png`):**
    `realistic dashcam photo, Hanoi street at night in heavy rain, a pedestrian in raincoat crossing wet asphalt road in front of a bus and cars, headlight reflections on puddles, 16:9`
  - **Nhóm G3 (Ngõ hẹp ban ngày, nhiều người và xe đỗ · `g3_01.png` – `g3_05.png`):**
    `realistic dashcam photo, narrow Vietnamese urban alley daytime, two parked cars along tube houses and 3 pedestrians walking ahead, natural lighting, 16:9`
  - **Nhóm G4 (Sương mù dày hoặc ngược sáng · `g4_01.png` – `g4_05.png`):**
    `realistic dashcam photo, Vietnamese highway in dense morning fog and strong sun glare, a passenger bus and two cars ahead, a pedestrian walking on the right roadside, 16:9`
  - **Nhóm G5 (Giờ tan tầm đông đúc · `g5_01.png` – `g5_05.png`):**
    `realistic dashcam photo, crowded Ho Chi Minh City street at rush hour, one city bus, several cars and motorbike riders ahead, realistic traffic, 16:9`

- Số ảnh sinh ra: 31           Số ảnh giữ lại: 25 (mỗi nhóm G1–G5 giữ đủ 5 ảnh; đã loại 6 ảnh do sai góc nhìn trên cao không có khung kính chắn gió dashcam hoặc xe buýt/người đi bộ bị chồng dính biến dạng nặng).

- Lỗi thường gặp ở ảnh AI:
  - **Sai nét chữ tiếng Việt, biển số và thông tin HUD trên camera hành trình:** Chữ trên đầu xe buýt và biển hiệu cửa hàng hai bên đường thường bị sai dấu hoặc vô nghĩa (ví dụ `"HANOI BÚC"`, `"HÀNG TUƯỜNG BUS"` ở `g1_01.png`; `"CHÓN HÓC DÙNG"`, `"TRÁN THẾT"` ở `g2_01.png`; dòng chữ HUD `"Hất kiết tin d80 dop"` ở `g2_02.png`). Đồng hồ timestamp của dashcam sinh ra số phút phi lý (`16:90` ở `g1_01.png`, xuất hiện 2 mốc giờ lệch nhau cùng lúc gồm `09:68:26` ở `g2_01.png`) hoặc tự vẽ ô đen che biển số xe (`g3_01.png`, `g3_05.png`).
  - **Dính khối hình học (mesh/object merging) ở vùng mật độ cao:** Ở các cảnh ngõ hẹp (`G3`) và giờ tan tầm đông đúc (`G5`), phần bánh xe, ghi-đông hoặc gương của các xe máy đỗ/chạy sát ô tô hay bị hòa lẫn vào cản sau ô tô (`g3_02.png`, `g3_04.png`); các người ngồi trên xe máy ở hậu cảnh xa dễ bị nhòe chập tay lái và thân người thành một khối mờ.
  - **Chi tiết phụ trong khoang lái hoặc hướng lưu thông chưa nhất quán tuyệt đối:** Một số ảnh tự sinh thêm màn hình phụ treo góc trên bên phải kính lái hiển thị hình ảnh khác (`g2_04.png`), hoặc trên đường quốc lộ/cầu sương mù (`g4_04.png`, `g4_05.png`) có xe con ở làn bên trái quay đầu ngược chiều nhưng không có dải phân cách cứng rõ ràng như quy chuẩn thực tế.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Ưu điểm của ảnh AI so với CARLA:**
    1. **Độ chân thực quang học và chất liệu bề mặt vượt trội (thu hẹp domain gap thị giác):** Tái hiện cực kỳ tự nhiên hiệu ứng hạt mưa nặng hạt, giọt nước đọng trên kính chắn gió, cần gạt mưa, vũng nước mặt đường phản chiếu nhòe ánh đèn pha/đèn hậu đêm mưa (`G2`) và quầng chói ngược sáng mặt trời xuyên qua lớp sương mù dày (`G4`) — những yếu tố mà lô CARLA `S-01` thể hiện rất khô cứng và mờ nhạt.
    2. **Bối cảnh địa phương Việt Nam và sự đa dạng tác nhân phong phú mà không tốn chi phí dựng 3D:** Sinh ngay được nhà ống, dây điện chằng chịt, biển hiệu phố phường, ngõ hẹp (`G3`), học sinh đeo khăn quàng đỏ/cặp sách bước ra từ đầu xe buýt (`G1`), người đội nón lá (`G4`), mặc áo mưa giấy/áo mưa cánh dơi (`G2`) và dòng xe máy đặc trưng giờ cao điểm (`G5`), khắc phục triệt để hạn chế lặp lại duy nhất 1 nhân vật `person #3` và bản đồ phương Tây vắng vẻ của CARLA.
  - **Nhược điểm của ảnh AI so với CARLA:**
    1. **Không có nhãn ground-truth tự động và đa phương thức:** Phải tốn thời gian gán bounding box thủ công, khó xác định ranh giới chính xác cho hàng chục người đi xe máy chồng chéo ở hậu cảnh (`G5`), và hoàn toàn không xuất được semantic/instance mask chuẩn từng pixel, chỉ số `visibility` chính xác, bản đồ chiều sâu (`depth`) hay đám mây điểm `LiDAR` như mô phỏng CARLA.
    2. **Thiếu kiểm soát tham số vật lý, hình học 3D và tính liên tục thời gian:** Không thể đặt chính xác tọa độ mét (`10–12 m`), thông số nội/ngoại tham camera (`FOV`, `pitch`, độ cao `z = 1.6 m`) hay sinh chuỗi video nhiều frame liên tiếp giữ nguyên ID đối tượng để kiểm thử theo kịch bản động lực học có tính lặp lại (`seed`) như CARLA.
    3. **Rủi ro hallucination cấu trúc và ràng buộc bản quyền/dữ liệu:** Vẫn xuất hiện lỗi biến dạng chi tiết nhỏ ở vùng đông đúc, chữ viết sai, đóng dấu watermark và cần rà soát kỹ điều khoản sử dụng đầu ra của mô hình tạo sinh khi thương mại hóa.
