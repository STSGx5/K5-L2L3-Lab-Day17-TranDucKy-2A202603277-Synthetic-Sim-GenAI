# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Buổi tối mưa, buýt chiếm phần lớn khung; có 1 người đi bộ nhìn thấy và không có xe con nhìn thấy, mật độ vật thể nhìn thấy thưa. Phản chiếu đường ướt và ánh sáng đêm còn chưa đồng đều.
- Nhận xét nhãn: Nhãn mô phỏng: bus [224, 73, 579, 242] (visibility 0.986); person [528, 208, 42, 128] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Tăng mưa (precipitation ~75 kèm precipitation_deposits/wetness ~70) để mưa thấy được. Đặt bus đúng 10–12 m (đo từ ego tới tâm bus) và xoay yaw lệch 10–20° cho đỡ phẳng. Thêm một xe con ở làn trước theo kịch bản.
## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cây thông che phần trên-trái thân xe buýt, tường đá xám sát đầu xe bên phải. Người đi bộ đứng ngay cạnh bánh trước, gần như dính vào thân bus nên khó thấy khoảng hở. Mặt đường có phản chiếu đèn nhưng không thấy mưa. Bus rộng 659 px (~5 m tới camera), quá gần so với 10–12 m.
- Nhận xét nhãn: Nhãn mô phỏng: bus [96, 52, 659, 271] (visibility 0.938); person [620, 207, 48, 145] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Bổ sung người khuất sau buýt để tạo ca che. Bổ sung xe con phía trước. Thêm người khuất sau buýt hoặc người thứ hai.
## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng, đèn giao thông đỏ phía sau, nhiều cột đèn; trời đen xám, hơi sương ở hai bên, mặt đường ẩm nhưng không có mưa. Người đi bộ đang bước trước đầu xe buýt, hơi mờ chuyển động. Ngã tư có đèn đỏ mà không có chiếc xe nào dừng chờ nên mật độ giao thông thấp hơn rất nhiều so với yêu cầu 40 xe.
- Nhận xét nhãn: Nhãn mô phỏng: bus [133, 75, 569, 240] (visibility 0.987); person [394, 210, 40, 120] (visibility 0.999). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Thay đổi vị trí người sang mép trái hoặc phải. Bổ sung xe con phía trước. Thêm người khuất sau buýt hoặc người thứ hai.
## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân cây lớn bên trái che đuôi xe buýt, có sedan đỏ ở xa bên phải gần tường đá. Người đi bộ đứng sát bánh trước trái và sát vỉa hè, trông như đang đứng chứ không băng ngang đường, lệch kịch bản. Mặt đường ẩm nhẹ, không có mưa.
- Nhận xét nhãn: Car #16 [774,227,129,39] vis 1.0 sát, đúng lớp. Person [264,200,44,123] ôm sát. Bus vis 0.926 do thân cây và tán lá che, đúng với ảnh. Đây là một trong số ít ảnh có xe con rõ cùng vật che thật.
- Cần cải thiện kịch bản: Cho người đi hướng ra giữa đường thay vì đứng sát lề. Giữ cây/cột che đầu xe vì là ca che khuất tốt, nhưng tách khỏi nền tường đá lặp.
## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Buổi tối mưa, buýt chiếm phần lớn khung; có 1 người đi bộ nhìn thấy và 1 xe con nhìn thấy, mật độ vật thể nhìn thấy thưa. Phản chiếu đường ướt và ánh sáng đêm còn chưa đồng đều.
- Nhận xét nhãn: Nhãn mô phỏng: bus [20, 25, 713, 316] (visibility 0.987); person [409, 205, 46, 156] (visibility 0.999); car [444, 295, 77, 5] (visibility 0.012). Có đối tượng che khuất hoặc rất nhỏ, cần kiểm tra box trực quan.
- Cần cải thiện kịch bản: Lùi bus ra 10–12 m và kiểm tra lại độ cao z và pitch của bus để bánh chạm đường. Áp bộ lọc nhãn: bỏ box có visible_pixels dưới ~200 hoặc cao dưới 20 px.
## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ngã ba rộng, nhà mái ngói đỏ phía sau, đèn đường xa; mặt đường xám thô, không thấy mưa. Người đang bước giữa đường trước bus, toàn thân. Không có xe nào khác. Đây là ảnh sạch nhất nhưng gần như chỉ có bus và người.
- Nhận xét nhãn: Nhãn mô phỏng: bus [180, 69, 628, 255] (visibility 0.985); person [560, 208, 44, 138] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Thêm xe con phía trước bus và một người khuất sau bus để ảnh có thêm ca khó. Tăng độ ẩm mặt đường cho khớp kịch bản mưa.
## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Sedan tối ở lề trái, tòa nhà gạch đỏ bên phải, có đèn đỏ ở xa. Có vệt đèn hậu đỏ phản chiếu dưới gầm bus, nghĩa là có xe phía sau bus. Người bước trước đầu xe. Đường ẩm nhẹ nhưng không thấy mưa.
- Nhận xét nhãn: Car #12 [0,233,207,71] vis 0.935 bị cắt ở mép trái, box kéo đến x=0 là hợp lệ. Car #7 [428,283,82,18] vis 0.183 là phần xe lộ ra dưới gầm bus: nên giữ nếu có cờ occluded, lọc nếu ngưỡng 0.2. Person [500,211,38,119] sát.
- Cần cải thiện kịch bản: Đây là một trong số ít ảnh có xe con rõ; nên thêm nhiều frame như vậy. Tăng độ ẩm mặt đường để thấy phản chiếu đèn hậu.
## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm/gầm cầu: tường gạch trắng, đèn huỳnh quang chói, sàn ướt phản chiếu mạnh, cột bê tông lớn bên trái. Đây không phải đường ngoài trời chập tối có mưa như S-01, nên ánh sáng và mưa không còn ý nghĩa. Người đứng cạnh bánh trước trái.
- Nhận xét nhãn: Nhãn mô phỏng: bus [190, 68, 606, 260] (visibility 0.986); car [240, 286, 38, 9] (visibility 0.031); person [272, 208, 49, 138] (visibility 1.000). Có đối tượng che khuất hoặc rất nhỏ, cần kiểm tra box trực quan.
- Cần cải thiện kịch bản: Bổ sung người khuất sau buýt để tạo ca che. Thêm người khuất sau buýt hoặc người thứ hai.
## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Buổi tối mưa, buýt chiếm phần lớn khung; có 1 người đi bộ nhìn thấy và không có xe con nhìn thấy, mật độ vật thể nhìn thấy thưa. Phản chiếu đường ướt và ánh sáng đêm còn chưa đồng đều.
- Nhận xét nhãn: Nhãn mô phỏng: bus [107, 52, 614, 275] (visibility 0.988); person [506, 209, 43, 133] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Thay đổi vị trí người sang mép trái hoặc phải. Bổ sung xe con phía trước. Thêm người khuất sau buýt hoặc người thứ hai.
## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Ngã rẽ cong trong khu dân cư, cỏ xanh, nhà gạch, cây tối; đường khô, không mưa. Người đi sát bánh trước trái. Cảnh vắng, chỉ 5 đối tượng trong file.
- Nhận xét nhãn: Person [318,210,45,129] sát; bus [122,67,604,255] đúng, mask bus theo bóng đổ hợp lý. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng xe chạy tự do ở hậu cảnh. Bổ sung xe con phía trước. Thêm người khuất sau buýt hoặc người thứ hai.
## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: BĐường rộng, cây thu vàng, tường gạch, đèn đường sáng; mặt đường có vệt đốm nhưng không có mưa. Người đi giữa đường trước bus. Chỉ 3 đối tượng trong file nên rất vắng.
- Nhận xét nhãn: Person [479,212,38,115] khá nhỏ (115 px) nhưng box sát; bus [157,78,544,239] sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe và người nền; cho người bước ra từ sau đầu xe thay vì giữa thân.
## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Buổi tối mưa, buýt chiếm phần lớn khung; có 1 người đi bộ nhìn thấy và không có xe con nhìn thấy, mật độ vật thể nhìn thấy thưa. Phản chiếu đường ướt và ánh sáng đêm còn chưa đồng đều.
- Nhận xét nhãn: Person [242,204,52,146] sát, mask nằm trên bánh xe nhưng đúng. Bus vis 0.978. 36 đối tượng trong file nhưng chỉ 2 có box.
- Cần cải thiện kịch bản: Đưa buýt lệch ra một bên để mở rộng đường băng. Bổ sung xe con phía trước. Thêm người khuất sau buýt hoặc người thứ hai.
## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Là ảnh có không khí gần chập tối có sương nhất lô: tầm xa mờ, đèn đường tỏa sáng. Có vệt sáng chói trắng trên tường đá bên phải bus (đèn bị bloom, nhìn không thật). Hai xe nhỏ ở trái sau bus; người bước vào đường. Vẫn không thấy mưa..
- Nhận xét nhãn: Car[256,284,80,6] chỉ 144 px, vis 0.028: vệt mảnh dưới gầm, nên lọc. Car[222,235,23,29] vis 0.265, sát ngưỡng 20×20: giữ làm ca khó có cờ occluded hoặc lọc. Person [513,221,36,113] có đỉnh y=221, thấp hơn các ảnh khác. Bus [242,94,533,216] sát.
- Cần cải thiện kịch bản: Giảm cường độ đèn chiếu tường để bớt chói. Đây là mức sương hợp lý, có thể dùng làm chuẩn cho fog.
## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Tường đá bên phải, sedan đỏ ở bên phải, cột đèn đen bên trái; viền sáng quanh bus do chói. Người bước ngang trước bus, hơi quay lưng. Đường ẩm rất nhẹ.
- Nhận xét nhãn: Car [779,227,181,59] vis 0.968 bị cắt ở mép phải (779+181=960), box hợp lệ. Person [354,208,48,140] và bus [130,66,615,263] sát. Không thiếu nhãn. Một trong số ít ảnh có xe con rõ.
- Cần cải thiện kịch bản: Tường đá lặp lại; đổi spawn point. Cho xe con đi qua ở nhiều khoảng cách khác nhau.
## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người bị kẹp giữa đầu xe buýt và tường đá sáng; đường ẩm nhẹ. Người nhỏ (122 px) đang ló ra cạnh đầu bus bên phải nhưng đã ra khỏi bus hoàn toàn, vẫn thấy toàn thân. Không có mưa, mặt đường hơi ướt. 
- Nhận xét nhãn: Nhãn mô phỏng: bus [175, 86, 564, 230] (visibility 0.981); person [650, 211, 38, 122] (visibility 0.999). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Thay đổi vị trí người sang mép trái hoặc phải. Bổ sung xe con phía trước. Thêm người khuất sau buýt hoặc người thứ hai.
## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Buổi tối mưa, buýt chiếm phần lớn khung; có 2 người đi bộ nhìn thấy và không có xe con nhìn thấy, mật độ vật thể nhìn thấy thưa. Phản chiếu đường ướt và ánh sáng đêm còn chưa đồng đều.
- Nhận xét nhãn: Nhãn mô phỏng: bus [142, 61, 629, 271] (visibility 0.978); person [604, 207, 48, 145] (visibility 0.999); person [759, 187, 53, 187] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Cho người thứ hai cũng băng ngang và khuất một phần sau bus. Thêm mẫu người đa dạng hơn (trẻ em, người mặc áo mưa)
## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Buổi tối mưa, buýt chiếm phần lớn khung; có 1 người đi bộ nhìn thấy và không có xe con nhìn thấy, mật độ vật thể nhìn thấy thưa. Phản chiếu đường ướt và ánh sáng đêm còn chưa đồng đều.
- Nhận xét nhãn: Nhãn mô phỏng: bus [139, 39, 656, 298] (visibility 0.984); person [278, 206, 53, 148] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Giảm xe con quá nhỏ và che; giữ đối tượng đủ kích thước. Bổ sung xe con phía trước. Thêm người khuất sau buýt hoặc người thứ hai.
## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường nhựa có mũi tên rẽ, hàng rào gỗ và cây xanh bên phải. Mặt đường ướt phản chiếu rõ nhất ngoài trời nhưng vẫn không có hạt mưa. Bus rộng 726 px (~4.6 m), gần như che hết tầm nhìn; người đi giữa đường, toàn thân.
- Nhận xét nhãn: Nhãn mô phỏng: bus [102, 46, 726, 292] (visibility 0.986); person [530, 205, 52, 163] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Đưa buýt lệch ra một bên để mở rộng đường băng. Bổ sung xe con phía trước. Thêm người khuất sau buýt hoặc người thứ hai.
## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ, nhà gạch với cửa sổ sáng đèn, có vạch dừng ngang đường; mặt đường ẩm có vệt nước. Người đứng ngang dáng nghiêng, hình như không bước. Bus vắt qua vạch dừng.
- Nhận xét nhãn: Nhãn mô phỏng: bus [215, 80, 582, 237] (visibility 0.988); person [501, 210, 27, 126] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch Có đèn đỏ nhưng không xe nào chờ: thêm xe dừng ở vạch. Cho người có dáng đi thay vì đứng.
## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu vượt, đèn vàng ấm, cột bê tông cạnh đầu bus bên phải, nhà tiệm hai bên. Mặt đường ướt nhẹ. Bánh bus bên trái trông thấp hơn bên phải, bus như lơ lửng. Cảnh gầm cầu nên không có mưa trực tiếp.
- Nhận xét nhãn: Nhãn mô phỏng: bus [150, 63, 594, 258] (visibility 0.986); person [583, 209, 41, 128] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Gầm cầu chỉ nên giữ một vài ảnh; đưa phần lớn spawn ra ngoài trời để mưa thể hiện được.
## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Sedan tối ở trái bị bus che một phần; người đi trước bus. Mặt đường ẩm, vệt sáng loang, vạch vàng. Không thấy mưa. Cảnh còn rất ít đối tượng (5).
- Nhận xét nhãn: Nhãn mô phỏng: bus [161, 60, 687, 271] (visibility 0.985); car [307, 294, 6, 2] (visibility 0.001); person [255, 206, 54, 154] (visibility 1.000); car [49, 234, 129, 77] (visibility 0.580). Có đối tượng che khuất hoặc rất nhỏ, cần kiểm tra box trực quan.
- Cần cải thiện kịch bản: Thay đổi vị trí người sang mép trái hoặc phải. Thêm người khuất sau buýt hoặc người thứ hai. Giữ ca xe bị bus che một phần (vis 0.5–0.6). Bộ lọc nhãn phải loại box dưới ~20×20 px.
## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Hầm/gầm cầu tường gạch, đèn tuýp; cột bê tông lớn bên trái che đầu trái bus, tối. Mặt sàn sần và khô, không phải cảnh mưa đêm ngoài trời. Người khá nhỏ.
- Nhận xét nhãn: Nhãn mô phỏng: bus [230, 74, 552, 249] (visibility 0.862); person [574, 208, 44, 137] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Bỏ các spawn point trong hầm khỏi kịch bản S-01. Nếu giữ, chỉ dùng như ca che khuất bởi cột.
## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường dưới khung mái gỗ vàng, ghế băng và bụi cây vàng, vạch đôi vàng; bus có vẻ chìm một bánh vào rãnh. Người đi giữa đường, chói sáng. Có vật tối lạ ở mép phải. Không mưa.
- Nhận xét nhãn: Nhãn mô phỏng: bus [159, 51, 683, 282] (visibility 0.984); person [485, 206, 49, 153] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Cảnh có mái che nên nền hoàn toàn khác; cần quyết định có giữ không. Kiểm tra vật tối ở mép phải để tránh nhãn thiếu.
## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Hầm đỗ xe: cột bê tông cắt bus thành hai đoạn, người đứng sát chân cột và gần như đen trong bóng tối. Đây là ca khó nhất lô (bus vis 0.66, người khó thấy) nhưng chỉ là ánh sáng hầm, không phải mưa đêm.
- Nhận xét nhãn: Nhãn mô phỏng: bus [109, 59, 628, 274] (visibility 0.660); person [304, 207, 53, 150] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Giữ làm ca khó và gắn thẻ low-light. Tạo thêm ca tương tự ngoài trời (cột đèn, trụ cầu che bus) thay vì hầm.
## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh tối nhất lô, duy nhất có vạch đi bộ; hơi sương/ẩm rõ, có ánh đèn hậu đỏ sau bus và nhà mái đỏ phía xa. Gần nhất với đêm mưa nhưng vẫn không thấy hạt mưa. Người mặc đồ tối nên khó thấy.
- Nhận xét nhãn: Nhãn mô phỏng: bus [145, 69, 547, 248] (visibility 0.987); car [294, 283, 3, 3] (visibility 0.002); person [538, 211, 33, 117] (visibility 1.000); car [664, 235, 57, 36] (visibility 0.457). Có đối tượng che khuất hoặc rất nhỏ, cần kiểm tra box trực quan.
- Cần cải thiện kịch bản: Dùng ảnh này làm mẫu tối đa cho ánh sáng. Thêm mưa thấy được trong vùng đèn pha, và loại box dưới 20×20 px.
## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu vượt khung gỗ vàng giống ảnh 20 và 23; ánh sáng vàng ấm, sàn ướt phản chiếu. Người đi giữa đường trước bus. Không thấy mưa.
- Nhận xét nhãn: Nhãn mô phỏng: bus [211, 52, 654, 279] (visibility 0.987); person [482, 209, 48, 146] (visibility 1.000); car [113, 230, 9, 4] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Ba ảnh gầm cầu (20, 23, 26) trùng nền; giảm số lượng và thay bằng cảnh ngoài trời.
## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Một khối tường tối lớn che trái, bus vis 0.797; người ở sát mép trái bus, mờ trong bóng. Ánh đèn rọi tường bên phải. Gần nhất với ca người ló ra từ chỗ khuất; đường bóng, không thấy mưa.
- Nhận xét nhãn: Nhãn mô phỏng: bus [342, 78, 492, 243] (visibility 0.797); person [383, 209, 29, 131] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Đây là ca tốt nhất, giữ. Tạo thêm frame như vậy với ánh sáng ngoài trời.
## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có hai người: #3 (áo kaki, đầu bus bên phải, cầm vật nhỏ) và #29 (áo kẻ ca-rô, xa bên phải, cao 92 px). Tòa nhà nhiều tầng có cửa cuốn; mặt đường khô sáng. Không thấy mưa. Không có xe.
- Nhận xét nhãn: Nhãn mô phỏng: bus [97, 61, 670, 274] (visibility 0.980); person [665, 206, 53, 152] (visibility 1.000); person [904, 207, 40, 92] (visibility 0.999). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Thêm xe vào cảnh; cho người #29 cũng băng ngang. Tăng độ ẩm mặt đường.
## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Cột tín hiệu trắng trước đầu bus bên phải; ngã tư có đèn đỏ; người đi trước bus, hơi mờ chuyển động. Đường xám thô, không có mưa. 12 đối tượng nhưng chỉ 2 có box.
- Nhận xét nhãn: Nhãn mô phỏng: bus [227, 75, 598, 245] (visibility 0.982); person [404, 209, 40, 131] (visibility 1.000). Box và mask tương đối khớp với vật thể nhìn thấy.
- Cần cải thiện kịch bản: Thêm xe dừng chờ đèn đỏ. Xoay bus lệch góc để cột không luôn nằm cạnh đầu xe.
## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá bên phải với chùm sáng chói trắng (artefact giống ảnh 13), cột đèn đen bên trái. Người bước ở đầu bus sát tường. Đường ẩm nhẹ, không thấy mưa.
- Nhận xét nhãn: Nhãn mô phỏng: bus [275, 89, 539, 226] (visibility 0.985); car [295, 278, 81, 11] (visibility 0.094); person [599, 211, 38, 117] (visibility 1.000). Có đối tượng che khuất hoặc rất nhỏ, cần kiểm tra box trực quan.
- Cần cải thiện kịch bản: Giảm đèn chiếu tường, đổi nền. Cho xe phía sau bus lộ nhiều hơn để có nhãn car giá trị.
## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
+ (1) Mưa gần như không hiện ra. Kịch bản yêu cầu mưa 42 nhưng 30/30 ảnh không có vệt mưa hay giọt nước; mặt đường chỉ ẩm nhẹ hoặc khô (09, 10, 28). Một số ảnh nằm trong hầm hoặc gầm cầu (08, 22, 24, 20, 23, 26), nơi mưa và ánh sáng chập tối không còn ý nghĩa.
+ (2) Bố cục lặp và quá sạch. Cả 30 ảnh đều có bus nằm ngang song song mặt phẳng ảnh, rộng 480–726 px, ước lượng cách camera chỉ ~5–6 m (không phải 10–12 m). Người chính luôn là cùng một mẫu áo kaki, đi ngang toàn thân với visibility ≈1.0, cao 113–163 px, đỉnh box y≈205–211. Chỉ 2/30 ảnh có người thứ hai (08, 28) và không ảnh nào có người bị bus che hẳn hoặc một nửa. Nền lặp: tường đá lục giác ở 6 ảnh (02, 04, 13, 14, 15, 30), hầm/tường tối ở 4 ảnh (08, 22, 24, 27), gầm cầu gỗ ở 3 ảnh (20, 23, 26).
+ (3) Mật độ thấp và nhãn xe nhiễu. Yêu cầu 40 xe và 20 người nhưng mỗi ảnh chỉ có 2–4 đối tượng có box (objects.json liệt kê 3–43 đối tượng, hầu hết visibility 0). 20/30 ảnh không có xe nào; chỉ 5 ảnh có xe visibility ≥0.4 (04, 07, 14, 21, 25). Nhiều box car là nhãn nhiễu: 05 (55 px), 08 (185 px), 13 (144 px), 21 (9 px), 25 (7 px), 26 (9×4 px); ba box biên (07 #7, 13 #17, 30 #2) nên giữ với cờ occluded hoặc lọc.
- Tình huống còn thiếu: người bị bus che hoàn toàn rồi ló ra (visibility 0.1–0.6) cho ca khuất thật; trẻ em; nhiều người cùng băng đường; người chạy/đi nhanh và đi theo cả hai hướng; xe con ở làn trước (kịch bản yêu cầu) bị bus che một phần; xe ngược chiều có đèn pha chói; xe máy (bối cảnh Việt Nam); mưa thấy được với giọt trên kính; bus đặt xiên hoặc đỗ sát lề; xe dừng chờ ở ngã tư.
- Đề xuất kịch bản cho lần chạy sau: 
+ Thời tiết: precipitation 42→~75, precipitation_deposits ~70, wetness ~80, wind_intensity ~30; giữ fog khoảng 12–20; sun_altitude_angle ngẫu nhiên trong [−12°, −4°].
+ Bus: khoảng cách ngẫu nhiên 8–14 m (đo thật), yaw lệch ±20°, lệch ngang ±2 m; kiểm tra z/pitch để bánh chạm đường (05, 09, 11, 20, 29 trông nghiêng hoặc lơ lửng).
+ Người: dùng nhiều blueprint walker khác nhau (kể cả trẻ em nếu có); spawn sau bus để visibility 0.2–0.7 ở frame chụp; thêm 2–5 người nền; đa dạng tốc độ và hướng đi.
+ Xe: dồn 10–15 xe trong bán kính 40 m phía trước camera, đặt 1 xe con ở 15–20 m trước ego, thêm xe dừng chờ ở ngã tư có đèn đỏ.
+ Spawn point: ít nhất 10 điểm khác nhau, bỏ hầm và đèn chiếu tường (08, 22, 24; 13, 30), chỉ giữ 1–2 ảnh gầm cầu làm ca ánh sáng khó.
+ Lọc nhãn tự động: giữ box khi visible_pixels ≥ ~300, rộng và cao ≥ 20 px và visibility ≥ 0.1; riêng 0.1–0.5 gắn cờ occluded.
