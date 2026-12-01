# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ánh sáng chạng vạng khá rõ, xe buýt chiếm phần lớn khung hình và người đi bộ đứng ngay trước thân xe. Không thấy mưa rõ; bối cảnh ít xe khác nên chưa thể hiện nhiều tình huống giao thông.
- Nhận xét nhãn: Box xe buýt và người đi bộ ôm tương đối sát phần nhìn thấy, mask bám theo hình dáng chính. Các xe bị che hoàn toàn không có box nhìn thấy; class và visibility của hai đối tượng hiện rõ phù hợp.
- Cần cải thiện kịch bản: Bổ sung mưa nhìn thấy được và phản chiếu nhẹ trên mặt đường. Tạo thêm góc camera tiến về phía đầu xe buýt, kèm vài xe nền để gần kịch bản dashcam hơn.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt đặt ngang đường và người đi bộ xuất hiện gần phía trước xe, nhưng khung cảnh khá sáng và mặt đường không thể hiện rõ mưa. Xe buýt che khuất phần lớn tầm nhìn phía sau.
- Nhận xét nhãn: Box và mask của xe buýt, người đi bộ nhìn chung theo đúng đường viền; class dễ nhận biết. Các xe khuất sau xe buýt không có box nhìn thấy, phù hợp với ảnh.
- Cần cải thiện kịch bản: Giảm độ sáng nền xuống mức chạng vạng tối, thêm dấu hiệu mưa và vệt phản chiếu. Cho người đi bộ ở vài frame mới ló ra sau xe buýt để đa dạng mức che khuất.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Xe buýt nằm ngang gần lề, người đi bộ đứng sát phần đầu xe; cây và lề đường ở gần thân xe khiến bố cục hơi chật. Có dấu hiệu vật thể đường phố giao với thân xe, chưa thật tự nhiên.
- Nhận xét nhãn: Box và mask xe buýt, người đi bộ bám khá sát hình nhìn thấy, class phù hợp. Không thấy thiếu nhãn rõ ràng ở các đối tượng nổi bật.
- Cần cải thiện kịch bản: Dịch xe buýt ra khỏi cây và lề để tránh cảm giác xuyên hoặc chồng lấn vật thể. Thêm một xe con ở xa và điều chỉnh người đi bộ sang tư thế đang băng qua.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cảnh dưới công trình khá tối, mặt đường có ánh phản quang nhẹ nhưng mưa không hiện rõ. Xe buýt chắn ngang phía trước, người đi bộ nằm lệch về một bên và xe con chỉ lộ một phần ở rìa ảnh.
- Nhận xét nhãn: Box và mask của xe buýt, người đi bộ và xe con khớp tương đối với phần nhìn thấy; class đúng. Xe con ở rìa vẫn có box riêng, không thấy nhãn trùng.
- Cần cải thiện kịch bản: Tăng nhẹ độ tương phản vùng người đi bộ, đồng thời làm rõ mưa và mặt đường ướt. Thử dịch camera tiến gần làn xe buýt để đối tượng không bị dồn sát mép khung hình.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt ở rất gần camera và gần như chắn kín đường; người đi bộ đứng sát thân xe nên tình huống nguy hiểm thể hiện rõ. Phần đường còn lại ít thông tin và không thấy mưa rõ ràng.
- Nhận xét nhãn: Box và mask của xe buýt, người đi bộ khá sát; class chính xác. Xe con chỉ lộ một dải rất mảnh dưới xe buýt, box nhỏ và visibility thấp, phù hợp với mức bị che nhưng khó dùng làm mẫu độc lập.
- Cần cải thiện kịch bản: Giữ một số frame che khuất mạnh như ca khó, nhưng bổ sung frame xe buýt lùi xa hơn để thấy rõ xe con. Tăng dấu hiệu mưa mà không làm mất khả năng nhận diện người.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt nằm ngang giữa đường, người đi bộ đứng ở vùng phía trước; nền cảnh đô thị sáng hơn chủ thể. Mặt đường chưa cho cảm giác ướt và không có dấu hiệu mưa rõ.
- Nhận xét nhãn: Box và mask của xe buýt, người đi bộ theo sát hình dáng, class không có điểm bất thường. Không thấy nhãn thiếu hay thừa ở các vật thể nổi bật.
- Cần cải thiện kịch bản: Điều chỉnh ánh sáng nền dịu hơn theo thời điểm chạng vạng và thêm phản chiếu mưa trên mặt đường. Thử đặt người đi bộ ở nhiều vị trí khác nhau thay vì luôn đứng cạnh thân xe.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt ở giữa đường, người đi bộ ở gần xe; thêm một xe con sát rìa trái và một xe khác chỉ lộ một phần thấp dưới thân buýt. Bố cục có thêm phương tiện nhưng mưa và phản chiếu vẫn chưa nổi bật.
- Nhận xét nhãn: Box và mask của bus, person và xe con lớn bên trái nhìn chung khớp. Box của xe con bị che chỉ bao phần rất mỏng (visibility thấp), hợp với phần lộ ra; class không thấy sai rõ.
- Cần cải thiện kịch bản: Tăng khoảng cách giữa xe buýt và xe con để tạo mẫu có vùng nhìn thấy hữu ích hơn, đồng thời vẫn giữ một số ca che khuất. Bổ sung mưa và vệt nước trên mặt đường.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Xe buýt chắn ngang, người đi bộ đứng gần thân xe và cảnh phố phía sau khá tối. Một xe con chỉ hiện thành mảng nhỏ sát phần dưới xe buýt, khó nhận ra nếu không quan sát kỹ.
- Nhận xét nhãn: Box xe buýt và người đi bộ ôm khá sát, class phù hợp. Xe con có box nhỏ theo phần nhìn thấy và visibility thấp; không thấy box thừa bao cả vùng bị che.
- Cần cải thiện kịch bản: Cho xe con lộ ra thêm ở một số frame để nhãn có giá trị học tốt hơn. Giữ cảnh tối nhưng tăng tương phản người đi bộ và thể hiện mưa rõ hơn.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt nằm ngang gần một bên đường, người đi bộ đứng phía trước và một xe con xuất hiện ở mép phải. Cảnh nhìn khá rõ, nhưng mặt đường khô hoặc phản chiếu rất nhẹ, chưa tạo cảm giác đêm mưa.
- Nhận xét nhãn: Box và mask ba đối tượng nhìn thấy bám tương đối sát; class đúng. Xe con ở mép ảnh vẫn có box riêng và không bị gộp với xe buýt.
- Cần cải thiện kịch bản: Bổ sung ánh đèn phản chiếu và mưa nhẹ để phù hợp S-01. Điều chỉnh xe buýt về vị trí trong làn thay vì nằm ngang chiếm gần hết bề ngang cảnh.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Xe buýt chiếm gần hết chiều ngang, người đi bộ đứng gần phía trước xe và nền đường khá trống. Ánh sáng ít tương phản, không quan sát rõ hạt mưa hay vũng nước.
- Nhận xét nhãn: Box và mask của xe buýt, người đi bộ bám khá sát đối tượng; class phù hợp. Không thấy đối tượng nổi bật nào bị bỏ nhãn.
- Cần cải thiện kịch bản: Thêm các xe chạy nền và phản chiếu mặt đường để tăng độ đa dạng. Thay đổi góc camera để có frame nhìn chéo từ phía trước xe buýt thay vì chủ yếu thấy ngang thân.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt nằm ngang, người đi bộ đứng ở phía trước gần thân xe; khung cảnh đơn giản, ít xe khác và không thấy mưa rõ. Ánh sáng tương đối đều nên chưa có nhiều thử thách về quan sát.
- Nhận xét nhãn: Box, mask và class của hai đối tượng chính trông chính xác, không thấy lỗi lệch rõ. Các đối tượng bị che hoàn toàn không có box nhìn thấy.
- Cần cải thiện kịch bản: Tăng biến thiên ánh sáng và phản chiếu, thêm một vài frame sương hoặc mưa lớn. Bố trí người đi bộ băng qua trước đầu xe thay vì chỉ đứng cạnh thân.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt chắn ngang đường, người đi bộ ở sát một đầu xe; góc nhìn thấy rõ mặt đường và các vạch nhưng chưa có nhiều phương tiện khác. Thời tiết mưa không thể hiện rõ trên ảnh.
- Nhận xét nhãn: Box và mask bus/person theo sát phần nhìn thấy, class phù hợp. Có xe con bị che gần như hoàn toàn và một xe khác lộ một phần; các box nhỏ tương ứng với vùng nhìn thấy, visibility thấp hợp lý.
- Cần cải thiện kịch bản: Giữ một xe bị che làm ca khó nhưng tăng phần lộ của xe còn lại để có mẫu nhận diện tốt hơn. Thêm mưa và thay đổi vị trí người đi bộ theo hướng băng qua đầu xe.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt án ngang đường, người đi bộ ở gần một bên xe và xe con xuất hiện rõ ở phía đối diện. Bối cảnh đô thị sáng, có khoảng trống quan sát nhưng chưa có cảm giác đường ướt.
- Nhận xét nhãn: Box và mask của bus, person và car nhìn chung khớp hình; class chính xác. Một xe con khác chỉ lộ một dải rất nhỏ dưới buýt, box tương ứng có visibility thấp nên không nhầm với xe rõ ở bên phải.
- Cần cải thiện kịch bản: Tăng mức mưa và độ phản chiếu để khớp kịch bản, đồng thời thay đổi khoảng cách xe con để tránh các nhãn chỉ còn vài pixel. Có thể giữ một frame như hiện tại làm ví dụ che khuất mạnh.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt nằm ngang trên đường, người đi bộ xuất hiện ở gần phía trước; một xe con lộ rõ ở mép phải. Ánh sáng và mặt đường khá khô, cảnh có độ quan sát tốt nhưng thiếu không khí đêm mưa.
- Nhận xét nhãn: Box và mask của xe buýt, người đi bộ và xe con bên phải ôm tương đối sát; class phù hợp. Không nhận thấy nhãn trùng hoặc thiếu ở các đối tượng nổi bật.
- Cần cải thiện kịch bản: Thêm phản chiếu từ đèn đường và mưa nhẹ đến vừa. Cho xe buýt nằm trong làn với hướng chếch hơn để góc camera giống quan sát trên xe.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt nằm ngang giữa đường, người đi bộ ở gần phía trước xe; có thêm một người ở bên phải khung hình nên cảnh đa dạng hơn. Mặt đường còn ít phản chiếu và mưa không rõ.
- Nhận xét nhãn: Box và mask của cả hai người cùng xe buýt khớp khá tốt với hình nhìn thấy; class person/bus đúng. Visibility của người ở xa vẫn cao vì người không bị xe che đáng kể.
- Cần cải thiện kịch bản: Tạo thêm frame người đi bộ bị che một phần sau xe buýt để bổ sung mức visibility thấp. Giữ thêm phương tiện nền và thể hiện mưa rõ hơn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Xe buýt chắn ngang đường, người đi bộ đứng sát phần trước xe và nền cảnh khá thoáng. Ánh sáng dịu nhưng không thấy giọt mưa hay phản chiếu nước nổi bật.
- Nhận xét nhãn: Box và mask của hai đối tượng chính bao sát phần nhìn thấy, class phù hợp. Không thấy lỗi nhãn rõ ràng hay vật thể nổi bật bị bỏ sót.
- Cần cải thiện kịch bản: Thêm mưa vừa và phản chiếu vừa phải, đồng thời thay vị trí người đi bộ qua nhiều frame. Bổ sung xe con ở khoảng cách khác nhau để tăng đa dạng kích thước đối tượng.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt rất lớn trong khung hình và người đi bộ ở phía trước, cảnh đường có vạch sơn nhưng xe buýt che gần hết phần đường phía sau. Mưa không hiện rõ, mặt đường chỉ phản sáng nhẹ.
- Nhận xét nhãn: Box và mask của bus/person tương đối sát; class đúng. Không có xe con nhìn thấy rõ cần gán thêm trong khung này.
- Cần cải thiện kịch bản: Lùi vị trí xe buýt hoặc đổi camera sang góc nhìn từ trước để giữ thêm thông tin làn đường. Thêm một số frame người đi bộ vừa ló ra khỏi vùng khuất.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt chắn ngang trên vạch qua đường, người đi bộ đứng gần đầu xe; nền cảnh tối hơn và có ánh đèn đường. Mặt đường có phản sáng nhưng mưa vẫn chưa thể hiện rõ.
- Nhận xét nhãn: Box và mask của xe buýt, người đi bộ theo đúng hình dáng, class phù hợp. Các xe khuất không tạo box nhìn thấy nên không phát hiện nhãn thừa.
- Cần cải thiện kịch bản: Tăng dấu hiệu mưa và làm rõ phản chiếu trên vạch sang đường. Thử đặt người đi bộ đang bước qua vạch để bổ sung tư thế chuyển động thay vì chỉ đứng yên.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Xe buýt nằm ngang trên đường, người đi bộ ở phía trước gần khu vực lề; bối cảnh khá tối và phía sau xe không quan sát được nhiều. Có cảm giác đường ẩm nhẹ nhưng không rõ mưa.
- Nhận xét nhãn: Box và mask hai đối tượng chính bám khá sát, class đúng. Không thấy box nào bị lệch đáng kể hoặc nhãn thiếu rõ ràng.
- Cần cải thiện kịch bản: Tạo thêm ánh phản chiếu và hiệu ứng mưa nhìn thấy được. Bố trí người đi bộ ở nhiều độ sâu và cho một số frame bị xe buýt che một phần.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt chắn ngang đường, người đi bộ nằm ở sát một bên xe và xe con chỉ xuất hiện một phần ở phía đối diện. Góc nhìn khá thoáng nhưng các xe vẫn chủ yếu lộ ngang thân, chưa giống hướng nhìn thẳng của dashcam.
- Nhận xét nhãn: Box và mask bus/person/car phù hợp với phần nhìn thấy; class chính xác. Xe con bị che có visibility thấp hơn các đối tượng chính, hợp với mức độ lộ trong ảnh.
- Cần cải thiện kịch bản: Dùng thêm góc camera tiến về phía trước xe buýt, đồng thời xoay xe vào đúng làn. Giữ xe con lộ một phần nhưng tăng kích thước vùng nhìn thấy ở một số frame.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe buýt chiếm phần lớn khung hình, người đi bộ đứng phía trước; có xe con ở bên trái giúp cảnh bớt trống. Bối cảnh dưới công trình khá tối, nhưng mưa và mặt đường ướt chưa nổi bật.
- Nhận xét nhãn: Box và mask của bus, person và car nhìn chung sát vật; class đúng. Một xe con chỉ còn vài pixel ở dưới buýt có box rất nhỏ và visibility gần bằng không, nên cần cân nhắc giá trị huấn luyện của nhãn này.
- Cần cải thiện kịch bản: Rà soát các đối tượng chỉ còn vài pixel để tránh đưa vào tập huấn luyện mẫu không hữu ích. Thêm mưa và điều chỉnh ánh sáng vùng tối để người đi bộ dễ quan sát hơn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Xe buýt nằm ngang đường và người đi bộ ở ngay phía trước; xe con còn lại xuất hiện sát mép ảnh. Ánh sáng chạng vạng và mặt đường hơi phản sáng, nhưng hiệu ứng mưa không rõ.
- Nhận xét nhãn: Box và mask ba đối tượng nhìn thấy tương đối sát, class phù hợp. Xe con bị cắt ở rìa vẫn có box riêng theo vùng thấy được; không thấy nhãn trùng.
- Cần cải thiện kịch bản: Tăng nhẹ hiệu ứng mưa và làm rõ xe con ở rìa trong một phần frame. Thêm các vị trí xe con khác để dữ liệu không chỉ tập trung ở sát biên ảnh.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt chắn ngang đường, người đi bộ đứng ở vùng trước xe; cảnh có cột lớn che một phần tầm nhìn và ánh sáng dưới công trình khá yếu. Người đi bộ khó tách khỏi nền tối khi chỉ nhìn ảnh gốc.
- Nhận xét nhãn: Box và mask theo sát phần nhìn thấy của bus/person, class phù hợp; box bus không bao trọn phần bị cột che như vùng nhìn thấy. Visibility người là 1.0 theo dữ liệu, nhưng độ tương phản thấp khiến người quan sát khó nhận ra.
- Cần cải thiện kịch bản: Tăng ánh sáng hắt vào người đi bộ hoặc đổi vị trí để vẫn giữ mức che khuất nhưng không hòa vào cột tối. Có thể thêm một frame cùng góc với người ló ra rõ hơn để đối chiếu.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh dưới cầu tối, xe buýt chắn ngang và người đi bộ đứng gần giữa khung hình; một xe con chỉ lộ một dải rất nhỏ ở mép dưới xe buýt. Không thấy mưa rõ dù nền có ánh sáng phản nhẹ.
- Nhận xét nhãn: Box và mask bus/person khá sát; class đúng. Box car rất nhỏ theo vùng lộ ra, visibility thấp phù hợp với tình trạng bị che và không bị nhầm thành xe thứ hai rõ ràng.
- Cần cải thiện kịch bản: Cho xe con lộ ra thêm để nhãn có kích thước sử dụng được, vẫn giữ một vài frame che khuất nặng. Tăng hiệu ứng mưa và thử góc nhìn chéo phía trước xe buýt.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Xe buýt nằm ngang gần vạch qua đường, người đi bộ đứng gần đầu xe; xe con xuất hiện một phần ở phía bên kia. Ánh sáng mờ và đường có phản chiếu nhẹ, phù hợp cảnh ẩm nhưng mưa chưa rõ.
- Nhận xét nhãn: Box và mask của bus, person và car bám theo phần nhìn thấy; class đúng. Xe con bị che có visibility trung bình, tương xứng với phần thân còn quan sát được.
- Cần cải thiện kịch bản: Tăng độ rõ của mưa và phản chiếu trên vạch đường. Thay đổi hướng người đi bộ để có cả tư thế đang bước qua đường và đứng chờ.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Xe buýt chắn ngang đường, người đi bộ ở phía trước và một xe con nằm gần mép phải; phía dưới thân buýt còn một vật thể xe chỉ lộ rất ít. Bối cảnh sáng vừa phải, chưa có cảm giác đêm mưa rõ.
- Nhận xét nhãn: Box và mask của bus/person/car nhìn thấy khá sát, class phù hợp. Nhãn xe con cực nhỏ phía dưới buýt cần được rà lại tính hữu ích vì vùng box chỉ chiếm vài pixel.
- Cần cải thiện kịch bản: Tạo frame cho xe con lộ rõ hơn thay vì chỉ còn một mảng khó nhận diện. Tăng mưa và đổi vị trí xe buýt khỏi sát lề để tránh bố cục chật.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Xe buýt nằm ngang và người đi bộ ở gần một bên xe; một cột lớn che khuất một phần cảnh, khiến người và xe khó quan sát rõ. Ánh sáng dưới công trình khá tối, mặt đường không có phản chiếu nổi bật.
- Nhận xét nhãn: Box và mask của xe buýt theo sát vùng nhìn thấy, visibility thấp hơn một số frame khác phù hợp phần bị che. Nhãn person có class đúng theo dữ liệu, nhưng người khó phân biệt trong ảnh gốc do nền tối.
- Cần cải thiện kịch bản: Giữ cột làm vật che nhưng đặt người lệch khỏi vùng tối nhất, có thể thêm ánh sáng phản chiếu để kiểm tra khả năng nhận diện. Tăng độ đa dạng mức che khuất ở các frame kế tiếp.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Xe buýt nằm ngang, có một người đi bộ gần xe và một người khác ở xa sát mép phải; cảnh này có hai mức kích thước người khá khác nhau. Mưa và phản chiếu mặt đường không rõ.
- Nhận xét nhãn: Hai box person và box bus bao tương đối sát các đối tượng; mask không thấy lem rõ, class đúng. Người ở xa vẫn có box riêng, không bị nhập vào nền.
- Cần cải thiện kịch bản: Giữ người ở xa làm mẫu kích thước nhỏ nhưng thêm vài frame gần camera hơn để cân bằng dữ liệu. Tăng hiệu ứng mưa và cho người chính băng ngang trước đầu xe.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Cảnh dưới công trình có ánh sáng yếu, xe buýt chắn ngang và người đi bộ ở phía trước; nền đường và kết cấu xung quanh tạo nhiều vùng tối. Mặt đường có chút phản sáng nhưng không thấy mưa rõ.
- Nhận xét nhãn: Box và mask bus/person bám khá sát hình; class phù hợp. Không phát hiện nhãn thiếu rõ ràng ở các vật thể nổi bật.
- Cần cải thiện kịch bản: Tăng độ sáng cục bộ cho người đi bộ và thêm phản chiếu nước tự nhiên hơn. Thử giảm mức chắn ngang của xe buýt để còn thấy một phần làn đường và xe khác phía sau.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt án ngang đường, người đi bộ đứng gần phía trước; xe con bên trái chỉ lộ một phần. Ánh sáng thấp và mặt đường hơi bóng, tạo được không khí ẩm nhưng không thấy mưa rõ.
- Nhận xét nhãn: Box và mask bus/person/car tương đối sát với phần nhìn thấy, class phù hợp. Visibility xe con thấp vừa phải và box không bao rộng vùng khuất.
- Cần cải thiện kịch bản: Tăng lượng mưa nhìn thấy và tạo vệt phản chiếu đèn rõ hơn. Thêm frame xe con nằm ở vị trí khác để tránh lặp lại việc chỉ lộ một phần bên trái.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: Xe buýt thường nằm ngang, chiếm phần lớn khung hình nên góc nhìn chưa giống camera trước xe; mưa ít khi nhìn thấy rõ dù một số mặt đường có phản sáng; người đi bộ thường đứng rõ cạnh xe, ít tư thế đang bước và ít mức che khuất trung gian. Một vài frame có xe con chỉ lộ vài pixel, còn một số góc dưới công trình khá tối.
- Tình huống còn thiếu: Chưa có nhiều frame thể hiện người vừa ló ra sau xe buýt, người đang băng qua ở nhiều tư thế, hoặc giao thông đông với xe con ở các khoảng cách khác nhau. Cảnh mưa lớn, sương rõ và phản chiếu mạnh cũng còn ít.
- Đề xuất kịch bản cho lần chạy sau: Giữ điều kiện chạng vạng và mưa nhưng tăng hạt mưa, độ ướt mặt đường có kiểm soát; đặt xe buýt trong làn và lấy thêm góc dashcam nhìn chéo phía trước. Tạo chuỗi mức che khuất từ rõ đến khuất một phần, thêm xe nền, đồng thời kiểm tra bánh xe tiếp xúc mặt đường và tránh xe giao với cột, cây hoặc lề.
