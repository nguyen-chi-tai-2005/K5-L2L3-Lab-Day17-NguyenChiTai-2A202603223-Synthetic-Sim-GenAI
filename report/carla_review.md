# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ngã tư rộng thoáng (tòa nhà nhiều tầng màu nâu đỏ bên trái, nhà gạch thấp bên phải) lúc chập tối (`−8°`), mặt đường hơi bóng nhẹ dưới đèn pha xe ego nhưng gần như không thấy hạt mưa rơi hay sương mù, và toàn bộ 14 đối tượng phụ (`11 car, 3 person`) đều nằm ngoài khung hình (`visibility = 0.0`). Xe buýt `bus #1` tắt hoàn toàn đèn pha lẫn đèn khoang khách, đỗ chắn ngang đè lên vạch đôi vàng phân làn giữa đường rất phi thực tế, còn `person #3` (nữ mặc đồ bảo hộ nâu vàng) bước sang trái hoàn toàn phía trước giữa thân xe buýt thay vì lấp ló từ sau mép xe như mục tiêu kịch bản `S-01`.
- Nhận xét nhãn: `bus #1` (`bbox = [224, 73, 579, 242]`, `vis = 0.986`) và `person #3` (`bbox = [528, 208, 42, 128]`, `vis = 1.0`) có mask phân đoạn bám sát biên vật thể, không bỏ sót đối tượng nào nhìn thấy; tuy nhiên box của `bus #1` bị kéo rộng sang phải khoảng `30 px` vùng nền trống do bao luôn cần gương chiếu hậu vươn dài phía trước. Cả hai nhãn đều rõ nét nên giữ lại huấn luyện tốt, nhưng khung hình thiếu hẳn mẫu lớp `car` do cả 11 ô tô (gồm `car #2` phía trước) đều có `bbox_xywh = null`.
- Cần cải thiện kịch bản: Đặt góc xe buýt dừng dọc lề phải hoặc rẽ chéo hợp lý tại giao lộ kết hợp dịch vị trí xe con phía trước (`car #2`) lệch làn để lộ một phần thân xe, đồng thời tăng `weather.rain` lên `75–85` kèm độ đọng nước mặt đường (`precipitation_deposits`, `wetness`) và bật hệ thống đèn của xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đoạn đường trũng sát tường chắn đá bên phải và dải phân cách trồng cây bên trái; có 1 đèn đường bật sáng phía trên nóc xe buýt và vệt phản sáng trên mặt nhựa ẩm nhưng không thấy tia mưa rơi, và dù spawn tới 41 đối tượng nhưng 29 `car` cùng 10 `person` đều bị ẩn (`visibility = 0.0`). Ảnh mắc lỗi va chạm vật lý nghiêm trọng: bánh sau `bus #1` leo hẳn lên gờ bê tông dải phân cách, thân sau xe xuyên thẳng qua gốc cây xanh mọc từ gầm lên cửa kính xe, đầu xe dí sát tường đá phải, còn `person #3` bước sang phải gần bánh trước (`vis = 1.0`).
- Nhận xét nhãn: Mask của `bus #1` (`bbox = [96, 52, 659, 271]`, `vis = 0.938`) bị khoét lỗ chỗ ở góc trên bên trái đúng theo tán lá và thân cây xuyên qua thân xe, trong khi box vẫn bao trọn chiều dài xe cộng thêm cần gương phải; nhãn `person #3` (`bbox = [620, 207, 48, 145]`, `vis = 1.0`) chuẩn xác và sát người. Do lỗi cây mọc xuyên qua thân xe tạo đặc trưng hình ảnh giả tạo (simulation artifact), nên loại bỏ frame này khỏi tập huấn luyện chuẩn để tránh làm nhiễu mô hình.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm hình học (`collision check`) và ràng buộc toàn bộ thân xe buýt nằm trọn trong làn `Driving` để không đè lên dải phân cách hay cây xanh, đồng thời gom bán kính spawn của 39 xe/người bị ẩn về vùng `15–40 m` trước camera.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ nhiều làn có cột đèn đường hai bên bật sáng, tòa nhà trắng và đèn tín hiệu giao thông đỏ ở xa phía sau đầu xe buýt; mặt đường chỉ hơi ẩm bóng với vài vệt mưa cực mảnh khó nhận biết ở góc trái dưới, cả 5 chiếc `car` sinh ra đều có `visibility = 0.0`. Xe buýt `bus #1` tắt tối om toàn bộ đèn, nằm chắn ngang qua vạch kép màu vàng chia hai chiều đường và `person #3` (vẫn cùng một nhân vật nữ mặc đồ nâu) bước sang trái ngay giữa thân xe mà chưa tạo được tình huống che khuất tầm nhìn ở mép xe.
- Nhận xét nhãn: Chỉ có 2 đối tượng hiển thị là `bus #1` (`bbox = [133, 75, 569, 240]`, `vis = 0.987`) và `person #3` (`bbox = [394, 210, 40, 120]`, `vis = 0.999`), cả hai đều có mask và box khớp sát phần nhìn thấy (box xe buýt dư nhẹ phần gọng gương phải). Không có vật thể thừa hay thiếu nhãn (cụm đèn giao thông đỏ sau gương xe không thuộc 3 lớp mục tiêu), giữ tốt cả hai nhãn.
- Cần cải thiện kịch bản: Đa dạng hóa blueprint người đi bộ (`walker.pedestrian.*` gồm nam, nữ, trẻ em, trang phục tối màu/áo khoác mưa) và thiết lập quỹ đạo xuất phát từ phía sau mũi xe buýt bước ra làn xe ego thay vì đi ngang giữa hông xe.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Lặp lại đoạn đường trũng sát tường chắn đá có lối nhập làn bên phải (cùng khu vực với ảnh 02), có chiếc coupe thể thao màu đỏ sẫm `car #16` đang di chuyển ở nhánh phải, trong khi 23 `car` và 11 `person` khác nằm ngoài tầm nhìn (`visibility = 0.0`). Tán cây trên dải phân cách trái che một phần góc trên đuôi `bus #1`, bánh sau xe buýt đè sát vạch vàng gờ phân cách, mặt đường có ánh đèn pha và đèn hắt tường đá nhưng hạt mưa rất mờ; `person #3` bước sang phải ở khu vực bánh sau xe buýt.
- Nhận xét nhãn: Ba đối tượng hiển thị gồm `bus #1` (`bbox = [175, 86, 533, 230]`, `vis = 0.926`), `person #3` (`bbox = [264, 200, 44, 123]`, `vis = 1.0`) và `car #16` (`bbox = [774, 227, 129, 39]`, `vis = 1.0`) đều có box và mask chính xác, phần tán cây che góc trái trên của xe buýt đã được trừ chuẩn khỏi mask. Cả 3 nhãn đều có diện tích lớn (`> 5000 px²`) và rõ nét, nên giữ toàn bộ để bổ sung mẫu lớp `car` ban đêm.
- Cần cải thiện kịch bản: Giảm tần suất lấy mẫu lặp trên đoạn đường tường đá của `Town03`, bật đèn pha chiếu sáng cho `car #16` lẫn `bus #1`, và thêm một người đi bộ thứ hai đang lấp ló ở mép phải đầu xe buýt (`visibility` khoảng `0.3–0.5`).

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường đôi cạnh quảng trường lát gạch bên phải có dãy chậu hoa tròn màu đen và chung cư phía sau; xe buýt đặt khá gần camera (`~9–10 m`, rộng `713×316 px`), mũi xe tiến sát sạt chậu hoa trên vỉa hè phải và thân xe chắn ngang vạch đôi vàng. Trời chập tối có đèn đường phía xa, mặt đường bóng nhẹ nhưng thiếu hiệu ứng mưa rơi; `person #3` bước sang phải giữa thân xe buýt, còn xe con phía trước (`car #4`) bị xe buýt che gần kín mít, chỉ lọt khe gầm sát mặt đường.
- Nhận xét nhãn: `bus #1` (`bbox = [20, 25, 713, 316]`, `vis = 0.987`) và `person #3` (`bbox = [409, 205, 46, 156]`, `vis = 0.999`) có nhãn sát và chuẩn; riêng `car #4` (`bbox = [444, 295, 77, 5]`, diện tích `385 px²`, mask chỉ `55 px`, `vis = 0.012`) là một dải ngang siêu mỏng 5 pixel chiều cao dưới gầm xe buýt không còn hình dạng nhận diện ô tô. Bắt buộc **lọc bỏ `car #4`** bằng ngưỡng `min_visible >= 0.20` (hoặc `min_area_px2 >= 400`), chỉ giữ `bus #1` và `person #3` (quầy sạp đỏ phía xa bên phải mũi xe là vật tĩnh trang trí nên không gán nhãn là đúng).
- Cần cải thiện kịch bản: Dịch vị trí `car #4` lệch sang làn trái hoặc phải để lộ đầu/đuôi xe thay vì đặt khuất thẳng sau bụng xe buýt, đồng thời lùi `bus #1` sang trái `1,5 m` để mũi xe không chạm vào chậu cây trên vỉa hè.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường cong gần ngã rẽ với tường chắn xa bên trái và dãy nhà mái đỏ có hàng rào bên phải; khung cảnh tối sẫm do ít đèn đường gần, chỉ có đèn pha xe ego rọi sáng gầm xe buýt và lề phải, không thấy hạt mưa rõ rệt và cả 10 đối tượng phụ (`8 car, 2 person`) đều có `visibility = 0.0`. Xe buýt `bus #1` tắt hết đèn đỗ chắn ngang vạch đứt phân làn rẽ, còn `person #3` bước sang phải gần cửa lên xuống phía trước (`vis = 1.0`).
- Nhận xét nhãn: Hai nhãn `bus #1` (`bbox = [180, 69, 628, 255]`, `vis = 0.985`) và `person #3` (`bbox = [560, 208, 44, 138]`, `vis = 1.0`) có mask chuẩn từng pixel và box bám sát thực tế (box xe buýt vẫn mở rộng sang phải tới hết gọng gương chiếu hậu). Không có nhãn rác hay đối tượng nhìn thấy bị bỏ sót, giữ nguyên cả hai nhãn.
- Cần cải thiện kịch bản: Bật đèn pha, đèn hậu và đèn cảnh báo hazard cho xe buýt khi đỗ chắn đường ban đêm, đồng thời định tuyến cho vài xe tự do (`traffic manager`) chạy qua nhánh rẽ phía sau để tăng tính chân thực giao thông.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Giao lộ có cột đèn tín hiệu bật đỏ bên trái và tòa nhà gạch đỏ bên phải; mặt đường ướt phản chiếu ánh đèn đỏ và đèn gầm dưới thân xe buýt khá rõ dù tia mưa trên không trung vẫn mờ. Cảnh có giao thông phong phú hơn các frame khác: ngoài `bus #1` và `person #3` đi sang phải trước xe buýt, có chiếc sedan xanh đen `car #12` đang đi qua ở rìa trái và một xe con `car #7` bật đèn nằm khuất phía sau xe buýt (chỉ lộ phần gầm và quầng sáng giữa bánh sau buýt với chân người đi bộ).
- Nhận xét nhãn: `bus #1` (`bbox = [265, 88, 554, 228]`, `vis = 0.986`), `person #3` (`bbox = [500, 211, 38, 119]`, `vis = 1.0`) và `car #12` (`bbox = [0, 233, 207, 71]`, `vis = 0.935`, cắt nhẹ ở biên trái `x = 0`) đều có box và mask sát vật thể, chất lượng tốt. Riêng `car #7` (`bbox = [428, 283, 82, 18]`, mask `885 px`, `vis = 0.183`) chỉ hở dải cản gầm cao `18 px` dưới gầm xe buýt: dù `visibility` đạt `0.183` nhưng đặc trưng quá mảnh dễ gây nhiễu học, nên **lọc bỏ `car #7`** với ngưỡng `min_visible = 0.20` và giữ 3 nhãn còn lại.
- Cần cải thiện kịch bản: Cho `car #7` tiến lên hoặc lùi lại vài mét để lộ phần đầu/đuôi xe ở ngoài rìa thân xe buýt thay vì chỉ hở gầm xe, đồng thời bật đèn chiếu sáng cho chiếc `car #12` đang lưu thông ban đêm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Khung hình nằm hoàn toàn bên trong **hầm chui / gầm cầu kín** với trụ bê tông lớn bên trái, tường gạch men trắng bên phải và đèn trần chiếu sáng mạnh tạo vũng bóng loáng dưới sàn hầm, nhưng vì có mái che kín nên hoàn toàn sai lệch bối cảnh 'đêm mưa ngoài trời' của `S-01`. Thế đỗ của `bus #1` rất phi lý khi mũi xe dí sát tường gạch trắng bên phải còn đuôi xe chắn sát cột trụ bê tông trái bít kín hầm; phía sau đuôi xe buýt có xe con `car #2` hắt ánh đèn hậu đỏ lên mặt cột trái.
- Nhận xét nhãn: `bus #1` (`bbox = [190, 68, 606, 260]`, `vis = 0.986`) và `person #3` (`bbox = [272, 208, 49, 138]`, `vis = 1.0`, bước sang phải gần bánh sau) có box và mask chính xác. Ngược lại, `car #2` (`bbox = [240, 286, 38, 9]`, diện tích `342 px²`, mask `185 px`, `vis = 0.031`) chỉ là khe tối cao `9 px` dưới đuôi xe buýt sát chân người đi bộ — bắt buộc **lọc bỏ `car #2`** theo cả tiêu chí diện tích lẫn `visibility`, chỉ giữ `bus #1` và `person #3`.
- Cần cải thiện kịch bản: Loại bỏ danh sách các waypoint nằm trong hầm kín của `Town03` khỏi kịch bản `S-01` (vì hầm kín triệt tiêu hiệu ứng mưa/sương/bầu trời đêm và không đủ bề rộng làn để xe buýt xoay ngang tự nhiên).

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường nhiều làn chạy sát dãy chung cư màu trắng gắn nhiều cục nóng điều hòa bên phải; trời tối nhiều mây, mặt đường phản sáng nhẹ ánh đèn pha xe ego nhưng gần như không thấy mưa rơi và cả 6 đối tượng phụ (`2 car, 4 person`) đều bị ẩn (`visibility = 0.0`). Xe buýt `bus #1` chồm bánh trước qua vạch biên sát vỉa hè, đầu xe chĩa vuông góc sát vào tường chung cư bên phải rất thiếu tự nhiên, còn `person #3` bước sang phải gần bánh trước (`vis = 1.0`).
- Nhận xét nhãn: Chỉ có 2 nhãn hiển thị là `bus #1` (`bbox = [107, 52, 614, 275]`, `vis = 0.988`) và `person #3` (`bbox = [506, 209, 43, 133]`, `vis = 1.0`); cả mask và bounding box đều bám khít biên đối tượng, không sót vật thể nào trên ảnh (box xe buýt hơi mở rộng mép phải theo gọng gương sát cửa sổ tòa nhà). Cả hai nhãn đều sạch, giữ lại huấn luyện tốt.
- Cần cải thiện kịch bản: Xoay xe buýt đỗ song song hoặc chếch nhẹ `15°–25°` dọc lề phải như đang tấp vào đón trả khách thay vì đâm đầu vào tường nhà dân, đồng thời cho người đi bộ bước ra từ vùng khuất phía trước đầu xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc cua đường hai làn ven khu dân cư ngoại ô có nhà thấp tầng và thảm cỏ cây xanh hai bên, góc trái dưới là gờ dải phân cách cong; khu vực thiếu đèn đường nên rất tối, chỉ sáng vùng đèn pha xe ego và lộ rõ các đường nối lưới đa giác (polygon seams) khô cứng trên mặt nhựa, không thấy hạt mưa. Bánh trước `bus #1` leo lên lề cỏ bên phải, `person #3` bước sang phải ngay trước lốp sau (`vis = 1.0`), còn 3 đối tượng phụ (`1 car, 2 person`) khuất hoàn toàn.
- Nhận xét nhãn: Hai đối tượng hiển thị `bus #1` (`bbox = [122, 67, 604, 255]`, `vis = 0.98`) và `person #3` (`bbox = [318, 210, 45, 129]`, `vis = 1.0`) có mask chuẩn xác, đặc biệt tách đúng phần trang phục nâu tối của `person #3` đang trùng tông màu với lốp sau xe buýt. Không có nhãn nhiễu, nên giữ cả hai nhãn vì đây là mẫu tương phản thấp hữu ích cho mô hình.
- Cần cải thiện kịch bản: Tăng độ đọng nước và phản xạ mặt đường (`precipitation_deposits = 75+`, `wetness = 90+`) để làm mờ các vệt nối đa giác thô của mặt đường `Town03`, đồng thời giữ bánh trước xe buýt nằm trọn trong lòng đường nhựa.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường khu dân cư có tường gạch đỏ và cây lá vàng bên phải, hai cột đèn đường bật sáng ở bên trái và phía xa; mặt đường lại lộ rõ các ô vuông ghép texture (tiling artifacts) dưới ánh đèn pha, không thấy hạt mưa rơi hay sương mù, và toàn cảnh chỉ sinh vỏn vẹn 3 đối tượng (`car #2` bị che kín `visibility = 0.0`). Xe buýt `bus #1` đỗ chắn ngang cả hai chiều đường đè lên vạch vàng, còn `person #3` bước sang trái ở giữa thân xe (`vis = 1.0`).
- Nhận xét nhãn: `bus #1` (`bbox = [157, 78, 544, 239]`, `vis = 0.989`) và `person #3` (`bbox = [479, 212, 38, 115]`, `vis = 1.0`) có bounding box và mask sạch, bám sát vật thể, không phát sinh mảnh nhãn thừa dưới gầm xe do `car #2` đã có `visibility = 0.0`. Giữ nguyên cả hai nhãn, không có đối tượng nào bị bỏ sót.
- Cần cải thiện kịch bản: Bổ sung phương tiện lưu thông thực tế đi vào vùng nhìn camera (`3–6 xe` ở chiều ngược lại hoặc đỗ ven đường) thay vì để cảnh chỉ có tổng cộng 3 actor làm mất mật độ giao thông mục tiêu của kịch bản.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường lớn nhiều làn cạnh tòa chung cư nhiều tầng có dãy cửa cuốn gara bên phải; xe buýt đứng ở cự ly gần (`680×302 px`) đè ngang vạch đôi vàng phân làn, trời chập tối có đèn đường phía trên nóc xe nhưng hiệu ứng mưa gần như bằng không. Dù hệ thống đã sinh tới 36 đối tượng nhưng toàn bộ 21 `car` và 13 `person` phụ đều có `visibility = 0.0`, khiến khung hình vẫn vắng tanh chỉ có `bus #1` và `person #3` bước sang trái ngang bánh sau.
- Nhận xét nhãn: Hai nhãn `bus #1` (`bbox = [46, 32, 680, 302]`, `vis = 0.978`) và `person #3` (`bbox = [242, 204, 52, 146]`, `vis = 1.0`) có kích thước lớn, rõ ràng, mask bám khít thân xe và dáng người, không có nhãn rác hay sót vật thể. Giữ tốt cả hai nhãn cho tập huấn luyện.
- Cần cải thiện kịch bản: Thay cơ chế spawn rải rác toàn bản đồ (làm 34/36 đối tượng rơi ngoài khung hình) bằng spawn tập trung quanh khu vực sự kiện `15–45 m` trước mũi xe ego và thêm người đi bộ bị khuất một phần ở rìa đầu xe buýt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại hành lang đường trũng sát tường chắn đá bên phải và dãy nhà thấp bên trái (cùng đoạn đường với ảnh 02, 04); mũi xe buýt `bus #1` dí sát vào vách tường đá bên phải tạo quầng sáng đèn pha trắng chói gắt ngay trên mặt đá rất phi thực tế. Phía sau đuôi xe buýt bên trái có đầu một xe tải/van tối màu `car #17` bật đèn thấp lấp ló, dưới gầm sau xe buýt lộ khe hẹp của `car #2` kèm vệt đèn đỏ, còn `person #3` đi sang trái ở giữa thân xe.
- Nhận xét nhãn: `bus #1` (`bbox = [242, 94, 533, 216]`, `vis = 0.989`) và `person #3` (`bbox = [513, 221, 36, 113]`, `vis = 1.0`) rất chuẩn; `car #17` (`bbox = [222, 235, 23, 29]`, diện tích `667 px²`, `vis = 0.265`) bao đúng phần đầu xe lấp ló sau đuôi buýt nên **giữ lại** làm mẫu che khuất thực tế. Ngược lại, `car #2` (`bbox = [256, 284, 80, 6]`, diện tích `480 px²`, mask `144 px`, `vis = 0.028`) chỉ là khe mảnh cao `6 px` dưới gầm đuôi xe buýt, cần **lọc bỏ** bằng ngưỡng `min_visible >= 0.20`.
- Cần cải thiện kịch bản: Dịch `bus #1` sang trái hoặc chuyển sang đoạn đường rộng hơn để đầu xe không đâm sát tường đá gây lóa cục bộ bất thường, đồng thời tăng hạt mưa rơi dưới chùm đèn đường đôi phía trên.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Tiếp tục lặp lại gần như y hệt vị trí nhánh nhập làn bên phải của hành lang tường đá ở **ảnh 04 (`1ec8b76a.png`)** (trùng bối cảnh từ cột đèn trái tới bức tường 3 đèn hắt bên phải, chỉ dịch nhẹ vị trí camera). Trên nhánh phải cũng có chiếc coupe màu đỏ sẫm `car #14` đang chạy, `person #3` bước sang trái trước thân `bus #1`, mặt đường hơi bóng nhưng thiếu hạt mưa, và 30 đối tượng phụ (`20 car, 10 person`) đều có `visibility = 0.0`.
- Nhận xét nhãn: Cả 3 đối tượng hiển thị gồm `bus #1` (`bbox = [130, 66, 615, 263]`, `vis = 0.987`), `person #3` (`bbox = [354, 208, 48, 140]`, `vis = 1.0`) và `car #14` (`bbox = [779, 227, 181, 59]`, `vis = 0.968`, chạm biên phải ảnh `x + w = 960`) đều có mask và box chuẩn xác, không xuất hiện mảnh nhiễu dưới gầm. Giữ cả 3 nhãn nhưng cần chia cùng nhóm với ảnh 04 khi tách train/val để tránh rò rỉ dữ liệu do trùng nền.
- Cần cải thiện kịch bản: Áp dụng khoảng cách tối thiểu giữa các vị trí chụp và bổ sung thêm bản đồ (`Town05`, `Town10HD`) để loại bỏ tình trạng lặp lại cùng một góc đường tường đá.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lần thứ 5 lặp lại hành lang tường chắn đá (cùng đoạn đường với ảnh 02, 04, 13, 14); bánh sau của `bus #1` lại leo lên gờ bê tông dải phân cách giữa đường trong khi đầu xe chĩa sát tường đá bên phải. Đây là frame sinh nhiều đối tượng nhất lô (**43 đối tượng**), nhưng tới **41 đối tượng (`30 car, 11 person`) có `visibility = 0.0`**, khung hình thực tế vẫn trống trải chỉ có `bus #1` và `person #3` bước sang phải ở bánh trước dưới mặt đường ẩm nhẹ không thấy mưa rơi.
- Nhận xét nhãn: Hai đối tượng hiển thị `bus #1` (`bbox = [175, 86, 564, 230]`, `vis = 0.981`) và `person #3` (`bbox = [650, 211, 38, 122]`, `vis = 0.999`) có box và mask bám sát phần nhìn thấy (phần đáy lốp sau bị gờ phân cách che nhẹ đã được trừ chính xác). Về kỹ thuật cả hai nhãn đều sạch và giữ được, nhưng giá trị đóng góp thêm thấp do trùng lặp bối cảnh quá nhiều.
- Cần cải thiện kịch bản: Giới hạn vùng sinh của 41 tác nhân phụ vào ngay đoạn đường trước mặt camera thay vì thả trôi toàn bản đồ, đồng thời kiểm tra độ cao mặt đường để bánh sau xe buýt không leo lên gờ phân cách.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường hai làn qua khu nhà ở có ghế công viên, thùng rác và hàng cây bụi trên vỉa hè phải; ngoài `bus #1` chắn ngang hai làn và `person #3` bước sang phải ở bánh trước, có thêm người thứ hai là `person #7` trên vỉa hè phải. Điểm thiếu tự nhiên là `person #7` mặc áo hai dây mùa hè đứng bất động tư thế cứng đờ (idle A-pose) giữa kịch bản 'đêm mưa', không có ô/áo mưa, mặt đường khá khô và người này đứng tách biệt trên vỉa hè chứ không khuất sau xe buýt như mô tả `S-01`.
- Nhận xét nhãn: Ba nhãn `bus #1` (`bbox = [142, 61, 629, 271]`, `vis = 0.978`), `person #3` (`bbox = [604, 207, 48, 145]`, `vis = 0.999`) và `person #7` (`bbox = [759, 187, 53, 187]`, `vis = 1.0`) đều có mask chuẩn và box sát vật thể, không sót đối tượng. Lưu ý cần gương chiếu hậu phải của `bus #1` vươn tới `x = 771` làm bounding box xe buýt chồng nhẹ sang mép trái box `person #7` (`x = 759`) dù hai vật không che nhau; cả 3 nhãn đều tốt và nên giữ lại.
- Cần cải thiện kịch bản: Gán chuyển động đi bộ tự nhiên (`walker controller`) và chọn asset trang phục phù hợp trời mưa đêm cho người đi bộ phụ (`person #7`), đồng thời đặt vị trí bước từ phía sau đầu xe buýt xuống lòng đường.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đoạn đường rộng có cầu dầm thép đường sắt trên cao ở hậu cảnh trái và tường gạch thấp bên phải; trời chập tối âm u, `bus #1` đỗ cự ly gần (`656×298 px`) đè ngang vạch đôi vàng chia làn, mặt đường chỉ hơi bóng dưới đèn pha mà không thấy mưa rơi hay sương mù. Toàn cảnh chỉ có đúng 3 đối tượng (`car #2` bị xe buýt che kín `visibility = 0.0`), hoàn toàn vắng bóng phương tiện lưu thông xung quanh.
- Nhận xét nhãn: Chỉ có `bus #1` (`bbox = [139, 39, 656, 298]`, `vis = 0.984`) và `person #3` (`bbox = [278, 206, 53, 148]`, `vis = 1.0`, bước sang trái trước bánh sau xe buýt); cả box và mask đều khớp khít biên đối tượng, không có mảnh nhãn nhiễu. Giữ nguyên cả hai nhãn.
- Cần cải thiện kịch bản: Đảm bảo mỗi frame có tối thiểu `2–5` xe phụ xuất hiện trực tiếp trong FOV camera (chạy ở làn lân cận hoặc đỗ ven đường có bật đèn) thay vì chỉ sinh 3 actor cố định.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường hai làn có vạch mũi tên rẽ phải màu trắng trên mặt nhựa và hàng rào gỗ trắng sát vỉa hè phải; `bus #1` đứng rất gần camera (`726×292 px`), chắn bít kín toàn bộ bề ngang lòng đường từ vỉa hè trái sang sát hàng rào phải. Mặt đường bóng nhẹ dưới đèn đường trên nóc xe nhưng không thấy tia mưa, `person #3` bước sang trái hoàn toàn trước hông xe (`vis = 1.0`), còn toàn bộ 26 đối tượng phụ (`14 car, 12 person`) đều có `visibility = 0.0`.
- Nhận xét nhãn: Hai đối tượng `bus #1` (`bbox = [102, 46, 726, 292]`, `vis = 0.986`) và `person #3` (`bbox = [530, 205, 52, 163]`, `vis = 1.0`) có mask chính xác, box sát biên (gương phải của xe buýt vươn sang vùng hàng rào trắng tạo khoảng trống nhỏ ở rìa phải box). Không thừa hay thiếu nhãn, giữ tốt cả hai.
- Cần cải thiện kịch bản: Trên đường hẹp 2 làn không nên ép xe buýt quay ngang `90°` chắn kín hai vỉa hè vô lý, mà nên đặt xe buýt dừng dọc sát lề phải (`yaw ~ 0°–10°`) và cho người đi bộ băng ngang từ mũi xe sang trái.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư lớn trung tâm có dãy nhà phố bật đèn cửa sổ ấm áp phía trái và dàn đèn tín hiệu giao thông treo cao đang bật đỏ; nhờ nhiều nguồn sáng đô thị và bóng loáng mặt đường ẩm nên chất lượng thị giác ban đêm khá tốt, dù hạt mưa vẫn khó thấy và cả 4 chiếc `car` phụ đều khuất (`visibility = 0.0`). Xe buýt vẫn tắt đèn đỗ chắn ngang vạch đôi vàng giữa ngã tư; nhìn xuyên qua cửa kính giữa xe buýt thấy hai chấm đèn giao thông xanh phía xa.
- Nhận xét nhãn: `bus #1` (`bbox = [215, 80, 582, 237]`, `vis = 0.988`) và `person #3` (`bbox = [501, 210, 27, 126]`, `vis = 1.0`, góc nhìn nghiêng hẹp `27 px` khi bước sang trái) đều có box và mask chuẩn xác, bám khít dáng người. Không có nhãn nhiễu hay đối tượng bỏ sót, giữ lại cả hai nhãn.
- Cần cải thiện kịch bản: Bổ sung các hàng ô tô dừng chờ đèn đỏ ở các nhánh giao lộ xung quanh có bật đèn pha/đèn hậu chiếu nhòe trên mặt đường ướt để tận dụng bối cảnh ngã tư trung tâm và cân bằng số mẫu lớp `car`.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đường chạy dưới gầm cầu đường sắt trên cao bằng dầm thép, hai bên là nhà phố; xuất hiện lỗi bố trí vật lý rất rõ khi mũi xe buýt `bus #1` tiến sát rạt gần như đâm thẳng vào trụ bê tông tròn khổng lồ đỡ cầu ở lề phải, cần gương phải nằm đè ngay trước mặt trụ cầu. Ánh sáng chập tối kết hợp đèn pha chiếu vạch đôi vàng hơi bóng, không thấy mưa rơi do nằm dưới gầm cầu và cả 14 đối tượng phụ (`9 car, 5 person`) đều có `visibility = 0.0`.
- Nhận xét nhãn: Hai nhãn `bus #1` (`bbox = [150, 63, 594, 258]`, `vis = 0.986`) và `person #3` (`bbox = [583, 209, 41, 128]`, `vis = 1.0`, bước sang trái gần bánh trước) có box và mask chính xác, tách đúng cả gọng gương mảnh trên nền trụ bê tông xám. Vẫn giữ được cả hai nhãn nhưng cần lưu ý tư thế xe buýt đâm sát trụ cầu không tự nhiên.
- Cần cải thiện kịch bản: Thêm kiểm tra khoảng cách tối thiểu trước đầu xe buýt (`front_clearance >= 2.0 m` tới cột cầu/tường) hoặc dịch vị trí đỗ sang trái để tránh lỗi xe buýt đâm sát trụ cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ có cầu sắt trên cao phía xa và đèn tín hiệu đỏ phía trước đầu xe buýt; phía sau đuôi xe buýt bên trái có chiếc sedan tối màu `car #4` bật hai đèn pha sáng rõ trên mặt đường ẩm đang tiến vào giao lộ, tạo tình huống che khuất một phần rất thực tế. Tuy nhiên `bus #1` vẫn tắt đèn đỗ chắn ngang vạch đôi vàng, mưa rơi mờ nhạt và `person #3` bước sang phải hoàn toàn trước bánh sau xe buýt (`vis = 1.0`).
- Nhận xét nhãn: `bus #1` (`bbox = [161, 60, 687, 271]`, `vis = 0.985`), `person #3` (`bbox = [255, 206, 54, 154]`, `vis = 1.0`) và `car #4` (`bbox = [49, 234, 129, 77]`, `vis = 0.58`, lộ 58% phần đầu xe sau đuôi buýt) có box và mask cực chuẩn, rất giá trị để giữ lại học ca che khuất. Ngược lại, sát mép trái bánh sau buýt có `car #2` (`bbox = [307, 294, 6, 2]`, diện tích `12 px²`, mask `9 px`, `vis = 0.001`) là chấm nhiễu siêu nhỏ — bắt buộc **lọc bỏ `car #2`**.
- Cần cải thiện kịch bản: Phát huy cách bố trí xe phụ bật đèn pha lấp ló sau xe buýt như `car #4`, đồng thời dịch `person #3` sang bước ra ngay sát mép đuôi xe buýt để tạo ca che khuất nguy hiểm cho người đi bộ.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bên trong hầm chui bê tông (cùng khu hầm với ảnh 08) có tường gạch trắng và đèn tuýp trần bên phải sáng gắt, trong khi trụ bê tông lớn ở tiền cảnh trái che khuất khoảng 14% phần đuôi của `bus #1`. Do nằm hoàn toàn trong hầm nên không có mưa rơi hay bầu trời đêm của kịch bản `S-01`, mặt đường khá khô chỉ bóng nhẹ dưới đầu xe buýt, và toàn bộ 19 đối tượng phụ (`14 car, 5 person`) đều có `visibility = 0.0`.
- Nhận xét nhãn: `bus #1` (`bbox = [230, 74, 552, 249]`, `vis = 0.862`) có mask cắt chuẩn dọc theo cạnh xiên của mố trụ bê tông bên trái và bounding box chỉ bao đúng phần thân xe nhìn thấy; `person #3` (`bbox = [574, 208, 44, 137]`, `vis = 1.0`, bước sang phải gần bánh trước) cũng sát biên. Cả hai nhãn đều chuẩn xác, giữ tốt để huấn luyện ca xe buýt bị hạ tầng che một phần.
- Cần cải thiện kịch bản: Loại hầm kín khỏi kịch bản mưa đêm `S-01` (hoặc tách thành kịch bản riêng cho sự cố trong hầm) và bật đèn khẩn cấp/đèn khoang cho xe buýt khi dừng chắn trong hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường chạy dọc cầu dầm thép trên cao (cùng trục đường với ảnh 20), vỉa hè trái có ghế gỗ công viên và hàng cây bụi, bên phải là mặt tiền tầng trệt tòa nhà gạch cam; mũi xe buýt `bus #1` lại tiến sát vỉa hè phải chĩa thẳng vào cửa kính tòa nhà. Mặt đường hơi ướt phản chiếu đèn đường bên trái khá rõ nhưng vẫn thiếu tia mưa rơi, toàn cảnh chỉ sinh đúng 3 đối tượng (`car #2` khuất 100% sau xe buýt).
- Nhận xét nhãn: Hai đối tượng hiển thị `bus #1` (`bbox = [159, 51, 683, 282]`, `vis = 0.984`) và `person #3` (`bbox = [485, 206, 49, 153]`, `vis = 1.0`, bước sang phải ở giữa thân xe) có mask và box chính xác, không sót vật hay lẫn nhãn nhiễu. Giữ nguyên cả hai nhãn.
- Cần cải thiện kịch bản: Tăng thêm người đi bộ đa dạng trên vỉa hè trái/lòng đường và đặt người đi bộ bước từ khoảng khuất đầu xe buýt ra thay vì lặp lại vị trí đứng giữa thân xe.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bên trong đoạn hầm chui cong có hàng cột trụ bê tông giữa đường; một cột trụ bê tông to tối sẫm nằm ngay tiền cảnh giữa camera và xe buýt làm cắt đôi thân `bus #1` thành hai mảng rời rạc, đồng thời không gian hầm không thể hiện được yếu tố mưa đêm của `S-01`. Đặc biệt, `person #3` đứng ngay trước mặt cột trụ tối đen, bộ đồ nâu chìm hẳn vào nền tối của cột khiến mắt thường cực kỳ khó nhận ra trên ảnh RGB.
- Nhận xét nhãn: `person #3` (`bbox = [304, 207, 53, 150]`, `vis = 1.0`) không bị vật cản che phía trước nên `visibility = 1.0` dù độ tương phản sáng gần bằng 0 (mẫu thiếu sáng cực quý, nên **giữ**); còn `bus #1` (`bbox = [109, 59, 628, 274]`, `vis = 0.66`) có mask tách đúng thành 2 nửa hai bên cột, nhưng **bounding box 2D đơn** lại nối trùm qua toàn bộ cột bê tông lớn và `person #3` ở giữa (~34% diện tích box là cột chắn). Với bài toán segmentation thì giữ rất tốt, còn huấn luyện 2D detection cần đánh dấu che khuất nặng hoặc cân nhắc lọc để tránh học nhầm mảng cột.
- Cần cải thiện kịch bản: Kiểm tra tia nhìn (`raycast` từ camera tới tâm xe buýt) khi chọn điểm sinh kịch bản để không đặt xe buýt ngay sau cột trụ tiền cảnh lớn, đồng thời không chọn địa hình hầm kín cho lô mưa đêm.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Một trong số rất ít ảnh có **vạch kẻ sọc trắng cho người đi bộ (zebra crosswalk)** đúng ngữ cảnh giao lộ khu dân cư lúc trời tối, mặt đường ướt bóng nhẹ dưới đèn pha; tuy nhiên `bus #1` lại đỗ chắn ngang phía sau vạch qua đường và `person #3` cũng đi bộ sau vạch thay vì trên vạch. Phía trước mũi xe buýt bên phải có chiếc ô tô màu đỏ `car #6` bật đèn pha chiếu sang phải (bị mũi xe buýt che khuất một phần).
- Nhận xét nhãn: `bus #1` (`bbox = [145, 69, 547, 248]`, `vis = 0.987`), `person #3` (`bbox = [538, 211, 33, 117]`, `vis = 1.0`) và `car #6` (`bbox = [664, 235, 57, 36]`, `vis = 0.457`) đều có box và mask sát phần nhìn thấy, rất tốt để **giữ lại** (cần gương phải của `bus #1` làm cạnh phải box xe buýt chồng nhẹ qua box `car #6`). Ngược lại, sát mép trái bánh sau xe buýt có `car #2` (`bbox = [294, 283, 3, 3]`, diện tích `9 px²`, mask `7 px`, `vis = 0.002`) chỉ là chấm nhiễu li ti — bắt buộc **lọc bỏ `car #2`**.
- Cần cải thiện kịch bản: Phát triển thêm nhiều biến thể quanh vạch qua đường zebra như ảnh này, nhưng chỉnh `bus #1` dừng dọc làn sát lề trước vạch trắng và cho người đi bộ bước trên vạch từ mũi xe buýt ra.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Lặp lại đoạn đường dưới gầm cầu sắt trên cao (cùng trục cầu cạn với ảnh 20 và 23), mặt nhựa lộ rõ vệt nối tam giác của mesh đồ họa; đầu xe buýt `bus #1` tiến sát chạm vào cột đèn đường và tường gạch thấp bên phải rất phi thực tế, `person #3` bước sang trái giữa thân xe. Xa tít dưới gầm cầu phía bên trái (cách trên 100 m) có một chấm xe rất nhỏ là `car #4`.
- Nhận xét nhãn: `bus #1` (`bbox = [211, 52, 654, 279]`, `vis = 0.987`) và `person #3` (`bbox = [482, 209, 48, 146]`, `vis = 1.0`) có nhãn chuẩn xác, giữ tốt. Đáng chú ý nhất là `car #4` (`bbox = [113, 230, 9, 4]`, diện tích chỉ `36 px²`, mask `27 px`, nhưng **`vis = 1.0`** do không bị che): ca này chứng minh nếu chỉ lọc bằng `visibility` sẽ bỏ lọt vật ở quá xa, bắt buộc phải kết hợp ngưỡng diện tích `min_area_px2 >= 400` (`~20×20 px`) để **lọc bỏ `car #4`**.
- Cần cải thiện kịch bản: Áp dụng đồng thời ngưỡng lọc khoảng cách/diện tích pixel tối thiểu khi xuất nhãn, hạn chế lặp lại đoạn gầm cầu sắt lần thứ 3 và giữ khoảng hở để đầu xe buýt không chạm cột đèn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đoạn đường dốc hẹp kẹp giữa bức tường chắn tối đen khổng lồ bên trái (che khuất khoảng 20% phần đuôi xe buýt) và tường đá có đèn hắt sáng bên phải; đây là một trong những frame tối nhất lô, mặt đường ướt bóng phản chiếu đốm sáng nhỏ dưới chân `person #3` nhưng không thấy hạt mưa. `person #3` đứng sát ranh giới bóng tối gần bánh sau xe buýt, nửa thân trên tiệp màu vào vùng sơn tối của xe buýt và bóng tường trái; 12 đối tượng phụ (`6 car, 6 person`) đều có `visibility = 0.0`.
- Nhận xét nhãn: `bus #1` (`bbox = [342, 78, 492, 243]`, `vis = 0.797`) có box cắt chuẩn sát mép tường chắn bên trái, và `person #3` (`bbox = [383, 209, 29, 131]`, `vis = 1.0`) có mask tách chính xác khỏi nền tối mà gán nhãn thủ công rất dễ sai lệch. Cả hai nhãn đều sạch và rất nên **giữ lại** làm mẫu khó cho bài toán nhận diện đêm tối kết hợp che khuất xe buýt.
- Cần cải thiện kịch bản: Bật đèn pha xe ego rõ hơn và bật đèn nội thất/đèn kích thước cho xe buýt để cung cấp nguồn sáng vật lý tự nhiên ban đêm thay vì chỉ dựa vào vệt đèn hắt tường bên phải.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Giao lộ đô thị rộng cạnh tòa nhà thương mại bo cong hiện đại bên phải (cùng khu phố với ảnh 12); ngoài `bus #1` đỗ chắn ngang vạch đôi vàng và `person #3` bước sang phải ở bánh trước, có thêm người thứ hai là `person #29` (nam mặc áo sơ mi caro, quần jean) đứng quay mặt vào tường trên vỉa hè xa bên phải. Dù sinh tới 38 đối tượng nhưng 22 `car` và 13 `person` khác vẫn bị ẩn (`visibility = 0.0`), mặt đường bóng nhẹ dưới đèn pha nhưng hạt mưa rất mờ.
- Nhận xét nhãn: Cả 3 đối tượng hiển thị gồm `bus #1` (`bbox = [97, 61, 670, 274]`, `vis = 0.98`), `person #3` (`bbox = [665, 206, 53, 152]`, `vis = 1.0`) và `person #29` (`bbox = [904, 207, 40, 92]`, `vis = 0.999`) đều có box và mask sát khít, kích thước đủ lớn, không sót đối tượng (bốt gác nhỏ ở vỉa hè xa bên trái là kiến trúc tĩnh). Giữ toàn bộ 3 nhãn để tăng sự đa dạng ngoại hình cho lớp `person`.
- Cần cải thiện kịch bản: Đưa các nhân vật phụ đa dạng như `person #29` tham gia băng qua đường hoặc lấp ló sau xe buýt thay vì đứng úp mặt vào tường trên vỉa hè xa, đồng thời điều hướng thêm ô tô đi vào giao lộ.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn giao thông vàng ở cột trái, đèn đỏ phía trên nóc xe buýt và cột đèn đường màu trắng dựng ngay sát mũi xe buýt bên phải; mặt đường phản chiếu ánh đèn trắng bên phải và vệt đỏ dưới gầm trái xe buýt, ít thấy mưa rơi. Điểm đáng chú ý trên ảnh RGB là **nhìn xuyên qua dãy cửa kính tối của `bus #1` thấy rõ các đốm đèn hậu đỏ của ô tô phía sau**, nhưng cả 8 `car` trong dữ liệu đều bị ghi `bbox_xywh = null` (`visibility = 0.0`).
- Nhận xét nhãn: Chỉ có `bus #1` (`bbox = [227, 75, 598, 245]`, `vis = 0.982`) và `person #3` (`bbox = [404, 209, 40, 131]`, `vis = 1.0`, bước sang phải trước bánh sau) được gán box và mask chuẩn xác. Do camera phân đoạn của CARLA coi kính cửa sổ là bề mặt đặc thuộc `bus #1` nên các xe phía sau kính có `visibility = 0.0`; vì thân xe sau kính rất tối chỉ thấy chấm đèn nhỏ nên việc không sinh box `car` xuyên kính ở ảnh này là hợp lý, giữ tốt 2 nhãn hiện có.
- Cần cải thiện kịch bản: Bố trí các xe phụ phía sau lệch ra ngoài phạm vi chiều dài xe buýt để lộ thân xe trực tiếp ở hai đầu thay vì nằm khuất sau lớp kính xe buýt, đồng thời lùi mũi xe buýt khỏi cột đèn trắng bên phải.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lần thứ 6 lặp lại đúng đoạn đường trũng sát tường chắn đá bên phải và hàng cây bách bên trái (trùng hành lang đường với ảnh 02, 04, 13, 14, 15 — chiếm tới `20%` cả lô review); mũi `bus #1` tiếp tục dí sát vách tường đá tạo vùng đèn pha chói trắng gắt trên mặt đá, mặt đường ẩm nhẹ nhưng thiếu hạt mưa rơi. Trong 37 đối tượng sinh ra, 25 `car` và 9 `person` có `visibility = 0.0`, chỉ thấy `person #3` bước sang phải gần bánh trước và một khe gầm của `car #2` kèm ánh đèn đỏ dưới đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`bbox = [275, 89, 539, 226]`, `vis = 0.985`) và `person #3` (`bbox = [599, 211, 38, 117]`, `vis = 1.0`) có box và mask chính xác, giữ tốt. Riêng `car #2` (`bbox = [295, 278, 81, 11]`, diện tích `891 px²`, mask `428 px`, `vis = 0.094`) chỉ lộ dải gầm mỏng cao `11 px` dưới đuôi xe buýt, chưa đủ đặc trưng nhận dạng ô tô nên cần **lọc bỏ** bằng ngưỡng `min_visible >= 0.20`.
- Cần cải thiện kịch bản: Đặt ràng buộc khoảng cách tối thiểu giữa các điểm sinh kịch bản (`>= 80 m`) để chấm dứt việc lặp 6 ảnh trên cùng một rãnh tường đá, chỉnh lại góc đỗ xe buýt không đâm vào tường và tăng cường độ mưa.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Bố trí xe buýt và người đi bộ rập khuôn, sai lệch mục tiêu che khuất của kịch bản `S-01` và gây nhiều lỗi va chạm vật lý:** Xe buýt `bus #1` luôn bị đặt xoay ngang gần `90°` chắn đè lên vạch đôi vàng/nhiều làn ở khoảng cách cố định mà không kiểm tra địa hình, dẫn đến hàng loạt lỗi phi thực tế như xuyên thẳng qua cây xanh trên dải phân cách (`097fbf54.png`), leo bánh lên gờ phân cách (`72f550e0.png`), dí sát mũi vào tường đá/tường nhà/trụ cầu/cột đèn (`659549ba.png`, `a126bc19.png`, `d5f2d73a.png`, `f49a4e3a.png`) hoặc bị cột hầm cắt đôi thân xe (`ba18d40f.png`, `vis = 0.66`), đồng thời tắt tối toàn bộ đèn khoang khách. Trong khi đó `person #3` ở cả `30/30` ảnh đều lặp lại **duy nhất một asset nhân vật** (nữ mặc đồ bảo hộ nâu vàng) đi bộ hoàn toàn **phía trước** xe buýt (`visibility = 0.999–1.000` ở mọi ảnh), không có bất kỳ frame nào người đi bộ đang bước lấp ló từ vùng khuất sau mép xe buýt ra.
  2. **Mật độ giao thông hữu ích quá thấp, mất cân bằng lớp nghiêm trọng và phát sinh nhãn nhiễu từ vật bị che gầm / ở quá xa:** Dù cấu hình tối đa 40 xe và 20 người chạy tự do toàn bản đồ `Town03`, có tới **`457/533` đối tượng (`85,7%`) mang `bbox_xywh = null` (`visibility = 0.0`)** do chạy tản mác ngoài camera hoặc bị xe buýt che khuất (kể cả xe nằm sau cửa kính xe buýt như `e2d4c819.png`). Toàn lô chỉ có `2/30` ảnh có thêm người thứ hai đứng trên vỉa hè (`8a6f0943.png`, `e04b23dc.png`) và `10/30` ảnh có nhãn `car` (`14` box), nhưng trong đó **8 box là nhiễu cần lọc bỏ** gồm 7 dải gầm siêu mảnh lộ dưới gầm xe buýt (`car #2/#4/#7` cao `2–18 px`, `vis = 0.001–0.183` ở các ảnh `05, 07, 08, 13, 21, 25, 30`) và 1 xe ở quá xa (`d5f2d73a.png`, `9×4 = 36 px²` dù `vis = 1.0`), chỉ còn **6 mẫu `car` thực sự dùng tốt** so với `30 bus` và `32 person`. Ngoài ra cần gương chiếu hậu phải của xe buýt luôn làm rộng box thêm `25–35 px` nền trống.
  3. **Hiệu ứng thời tiết "đêm mưa" mờ nhạt và trùng lặp bối cảnh nền nặng nề:** Mức `weather.rain = 42` và `fog = 12` gần như không tạo được tia mưa rơi, nước bắn, giọt mưa trên ống kính hay vũng nước phản chiếu ánh đèn đô thị (thậm chí `3/30` ảnh chụp trong hầm kín `08, 22, 24` và `3/30` ảnh dưới gầm cầu sắt `20, 23, 26` làm mất hẳn bầu trời đêm và mưa), mặt nhựa lộ vân ghép lưới đa giác khô cứng (`506e3c94.png`, `5b7d2bfe.png`). Bối cảnh nền trên `Town03` bị lặp lại cao, riêng đoạn đường trũng sát tường chắn đá xuất hiện tới `6/30` ảnh (`20%` cả lô: `02, 04, 13, 14, 15, 30`).
- Tình huống còn thiếu:
  - **Tình huống nguy hiểm cốt lõi có che khuất một phần (`visibility = 0.25–0.70`):** Người đi bộ (đặc biệt là **trẻ em thấp bé**, người mặc quần áo tối màu, người cầm ô/mặc áo mưa, người chạy vội) đang bước lấp ló từ phía sau đầu hoặc đuôi xe buýt đang đỗ đón trả khách sát lề hoặc trước vạch sang đường.
  - **Đa dạng góc độ phương tiện và tương tác ánh sáng đêm mưa thực tế:** Xe buýt dừng dọc lề (`yaw ~ 0°–20°`) hoặc chuyển hướng tại ngã tư có bật đèn pha, đèn hậu, xi-nhan và đèn sáng khoang hành khách; xe con/xe tải ngược chiều bật đèn pha gây chói lóa (glare/bloom) trên mặt đường ngập nước.
  - **Bối cảnh giao thông hỗn hợp đặc thù (nhất là đường phố Việt Nam):** Ngõ hẹp đô thị nhiều xe đỗ ven nhà ống, đường sương mù dày hoặc ngược sáng gắt lúc chập choạng/bình minh, giờ tan tầm đông đúc nhiều người đi bộ và người điều khiển xe hai bánh vây quanh xe buýt.
- Đề xuất kịch bản cho lần chạy sau:
  - **Tham số thời tiết & ánh sáng:** Tăng `weather.rain` lên `75–90`, đặt độ đọng nước và độ ướt mặt đường cao (`precipitation_deposits = 70–85`, `wetness = 85–100`), tăng `weather.fog` lên `25–45` (thêm gói phụ sương mù dày `65–85`), cho `sun_altitude_deg` biến thiên trong khoảng `[-15°, -4°]`; bắt buộc bật `VehicleLightState` (`LowBeam | Position | Interior | Hazard/RightBlinker`) cho xe buýt và toàn bộ xe lưu thông.
  - **Quỹ đạo sự kiện, đa dạng tác nhân & kiểm tra vật lý:** Dùng `ScenarioRunner` bám theo waypoint làn đường hợp lệ, loại bỏ hoàn toàn hầm kín/đường hẹp sát tường và bật kiểm tra không va chạm (`front_clearance >= 2.0 m` với cây, tường, cột trụ); đa dạng hóa góc xe buýt (dừng sát lề phải `0°–15°` tại trạm/vạch zebra hoặc rẽ chéo `30°–60°` ở ngã tư rộng); lấy ngẫu nhiên toàn bộ thư viện `walker.pedestrian.*` (gồm cả trẻ em và người lớn nhiều trang phục, tốc độ `1.2–3.0 m/s`) đi từ vùng khuất sau mũi xe buýt ra giữa làn xe ego để thu trọn chuỗi frame chuyển tiếp `visibility` từ `0.2 → 0.5 → 1.0`.
  - **Mật độ giao thông cục bộ, đa dạng bản đồ & bộ lọc nhãn tự động:** Thay vì spawn 40 xe rải toàn map, spawn có mục tiêu `5–10` xe và `4–8` người đi bộ nằm trực tiếp trong bán kính `12–45 m` thuộc FOV camera (đặt xe con phía trước lệch làn với xe buýt để lộ `40%–80%` thân xe); luân phiên nhiều bản đồ (`Town03`, `Town05`, `Town10HD`) với khoảng cách tối thiểu giữa các điểm chụp `>= 80 m`; ở khâu xuất nhãn, áp dụng đồng thời bộ lọc `min_area_px2 >= 400` (trên độ phân giải `960×540`) và `min_visible >= 0.20` cho cả 3 lớp để loại bỏ triệt để các dải gầm xe siêu mỏng và vật thể ở quá xa.
