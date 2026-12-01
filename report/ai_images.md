# Ảnh sinh bằng AI

- Model / công cụ: stabilityai/sdxl-turbo, chạy trên Google Colab với GPU Tesla T4; dùng PyTorch, Diffusers, Transformers và Accelerate. Tham số: `num_inference_steps=4`, `guidance_scale=0.0`.
- Prompt (ghi các prompt đã dùng):
  - G1: `Dashcam view in Vietnam, daytime urban street, a child emerging from behind a parked bus, realistic road scene, realistic lighting, high detail, 16:9`
  - G2: `Dashcam view in Vietnam at night, heavy rain, wet reflective road, a pedestrian crossing near a bus, realistic urban traffic scene, high detail, 16:9`
  - G3: `Dashcam view in a narrow residential alley in Vietnam, daytime, pedestrians walking, parked cars on both sides, realistic street scene, high detail, 16:9`
  - G4: `Dashcam view on a Vietnamese road in dense fog, limited visibility, a bus and cars ahead, realistic weather, realistic traffic scene, high detail, 16:9`
  - G5: `Dashcam view in Vietnam during rush hour, dense traffic, buses, cars, pedestrians, busy urban road, realistic lighting, high detail, 16:9`
- Số ảnh sinh ra: 25 ảnh chính thức, 5 ảnh mỗi nhóm; số ảnh sinh thử không có trong prompt log nên chưa xác định. Số ảnh giữ lại: 25 ảnh hiện có trong `ai_images/`; không có thông tin riêng về ảnh bị loại. Bounding box được gán thủ công bằng `label_ai.html` và lưu trong `ai_images/boxes.xml`.
- Lỗi thường gặp ở ảnh AI: Ảnh lưu thực tế là 512×512 nên không giữ đúng tỷ lệ 16:9 trong prompt. Một số cảnh G1 không thể hiện rõ trẻ em đi ra sau xe buýt; có ảnh nhóm G5 nhìn từ góc cao thay vì dashcam, chữ trên biển hiệu méo/khó đọc và phương tiện có chi tiết hình dáng thiếu tự nhiên. Khi đối chiếu XML, có ảnh không có box `person` dù người đi bộ nhìn thấy được, và một số ảnh nhóm G2/G4/G5 thiếu box bus hoặc person nổi bật; cần rà soát lại độ đầy đủ lớp. XML có 25 ảnh với 130 box: 17 `bus`, 100 `car`, 13 `person`; các tọa độ box đều nằm trong khung ảnh.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì: Ảnh AI đa dạng bối cảnh Việt Nam hơn, có ngõ hẹp, phố đông, mưa đêm và sương mù; tuy nhiên độ bám prompt và góc dashcam chưa đồng đều, một số vật thể và chữ bị biến dạng, nhãn box cũng chưa bao quát ổn định người đi bộ/xe buýt. CARLA nhất quán hơn về góc nhìn và nhãn mô phỏng, đồng thời có mask và visibility; trong lô CARLA đã review, mưa thường chưa rõ và xe buýt/người đi bộ lặp lại bố cục hơn.
