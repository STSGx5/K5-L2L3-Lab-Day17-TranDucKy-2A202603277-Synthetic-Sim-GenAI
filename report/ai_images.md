# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion 1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`, fp16) qua diffusers trên Google Colab T4. 768×432, 30 bước, guidance 7.5, seed cố định theo từng ảnh (1700 + 100×nhóm + số thứ tự; lưu trong `generation_log.json`). Giấy phép CreativeML OpenRAIL-M.
- Prompt (ghi các prompt đã dùng). Tiền tố chung: `forward-facing dashcam photograph, wide angle, realistic, documentary road safety dataset, Vietnam`. Negative chung: `close-up, selfie, distorted limbs, extra limbs, deformed face, warped wheels, duplicate objects, text, watermark, illustration, cartoon, painting, blurry, low quality`.
  - G1: `..., residential street, a child stepping out from behind a parked city bus, dry overcast morning`
  - G2: `..., Hanoi street at night, heavy rain, pedestrian crossing the road, wet road reflections, headlights`
  - G3: `..., narrow alley, parked cars on both sides, several people walking, daytime`
  - G4: `..., road in dense fog (or strong backlit sun glare), bus and cars ahead, person on the roadside`
  - G5: `..., crowded city street at rush hour, buses, cars, pedestrians crossing`
- Số ảnh sinh ra: 35 (7 ảnh × 5 nhóm).   Số ảnh giữ lại: 25 (đã loại 10 ảnh; giữ G1 4, G2 4, G3 7, G4 4, G5 6).
  - Ảnh loại: g1_01 và g1_02 (không có trẻ em, chữ trên xe vô nghĩa), g1_07 (xe buýt bị ghép từ hai thân xe, biến dạng), g2_04 và g2_05 (chỉ có vệt sáng đèn xe, không thấy vật thể), g2_07 (cận cảnh vũng nước, không phải góc dashcam), g4_03, g4_05 và g4_07 (đường trống, không có xe hay người; g4_06 giữ lại làm ảnh nền không vật thể), g5_07 (đông quá dày, người mặc đồ sặc sỡ bị biến dạng, không thể gán box chính xác).
- Lỗi thường gặp ở ảnh AI:
  - Không bám prompt: G2 không ảnh nào có người băng đường (0/7), G4 không ảnh nào có xe buýt hay người bên lề (0/7), G1 chỉ 2/7 ảnh có xe buýt cùng trẻ em (g1_04, g1_05).
  - Xe buýt biến dạng hoặc ghép nhiều thân (g1_07), chữ trên xe và biển hiệu vô nghĩa (g1_01, g1_02, g3_05, biển số ở g3_06).
  - Ảnh đêm mưa thành ảnh phơi sáng dài với vệt sáng (g2_04, g2_05) hoặc cận cảnh mặt đường (g2_07).
  - Góc nhìn cao như từ cầu vượt (g5_02, g5_04, g5_06, g5_07) thay vì dashcam; cảnh quá đông làm người và xe dính vào nhau (g5_07).
  - Bối cảnh trông như Đông Nam Á hoặc Nam Á chung chung (xe buýt kiểu khác, xe ba bánh đỏ ở g5_03) hơn là Hà Nội.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Hơn: nền, ánh sáng và thời tiết đa dạng hơn hẳn (mặt đường ướt phản chiếu đèn ở G2, sương dày ở G4); có nhiều kiểu xe, nhiều người và cảnh đông đúc, gần thực tế hơn; không bị lặp một bus và một người như lô CARLA.
  - Kém: không có nhãn tự động nên phải gán box thủ công; không kiểm soát được vị trí, số lượng hay mức che khuất; vật dễ biến dạng và chữ vô nghĩa; nhiều ảnh không bám kịch bản (người băng đường ở G2, xe buýt và người ở G4).
