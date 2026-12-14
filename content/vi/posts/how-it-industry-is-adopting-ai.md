---
title: "Ngành phần mềm đang tiếp nhận AI như thế nào?"
date: 2026-12-14T14:51:42+07:00
draft: false
---
Cuối tuần rồi mình rủ mấy anh em trong nghề lên Zoom nói chuyện chơi về AI. Mỗi người một chỗ làm khác nhau, mình chỉ hỏi mọi người một câu là AI bây giờ đang nằm ở đâu trong công việc của từng người, rồi để câu chuyện tự chạy. Mình rất bất ngờ rằng câu chuyện trở nên hấp dẫn và mình được nghe rất nhiều góc nhìn khác nhau từ những vị trí đứng khác nhau trong ngành. Giờ mình viết lại thành 1 bản tóm tắt lại những gì còn nhớ được từ buổi hôm đó.

## AI đã và đang trở nên đáng tin cậy hơn

Hồi mấy công cụ kiểu tab completion mới ra, không ít người giỏi code nhìn nó rồi cười khẩy. Agent viết code thì đã có từ hồi 2025, có điều phải tới khoảng cuối tháng 12/2025 model mới bắt đầu làm đúng ý, chứ trước đó nó để lại lỗi nhiều tới mức ai làm nghiêm túc một chút là bực.

Một cậu em làm ở corp Việt Nam, vốn là dân lập trình thi đấu và trước giờ không tin AI lắm, kể là hồi dùng tab completion thì nhanh hơn chừng 10-20%. Từ khi chuyển sang để agent làm thì có feature ngày xưa tính ba tháng, nay một hai sprint là xong. Cậu ấy nói thẳng là về khoản code thì giờ mình không có cửa so với model.

Cũng đã có nghiên cứu chỉ ra tốc độ trưởng thành của AI, tại [báo cáo tháng 11/2026 của METR](https://metr.org/blog/2026-11-20-q4-2026-capability-update). Họ đo độ dài công việc mà model tự làm xong được và thấy nó gấp đôi sau khoảng 3,6 tháng. Trên bộ đo của họ, model mạnh nhất hiện làm được những task dài tới 27 giờ, dù chính họ cũng thừa nhận là càng ngày càng khó đo.

Dù vậy không phải ai trong buổi cũng thấy AI giúp nhiều như thế. Bạn mình làm chống gian lận ở sàn thương mại điện tử kể là với mấy hệ thống xử lý dữ liệu cực lớn thì AI vẫn còn sai nhiều, team chưa dám giao hết cho AI.

## Adoption không đồng đều

Cũng theo bạn ấy thì cái khó ở công ty lớn lại nằm ở chuyện AI không được đọc code. Hệ thống của bạn ấy gọi sang khoảng hai chục hệ thống khác, nhiều chỗ gọi vì những lý do có từ năm mười năm trước, mà code của team nào thì team đó giữ kín. Mỗi team có AI riêng và nó không nhìn được sang team khác, thành ra vẫn phải có người đi hỏi rồi nối thông tin lại.

Lúc đầu công ty bạn muốn cho AI trực tiếp xử lý vận hành, làm một thời gian thì thấy tốn tiền mà cũng không hiệu quả. Giờ thì họ quay sang hướng dùng AI để viết rule, cả nghìn cái, vì rule thì người nào đọc cũng hiểu, lúc có vấn đề mới chỉ cần thêm một rule vào.

Team nhỏ thì thoải mái hơn nhiều. Ông anh mình dẫn team làm gamification kể hai tháng nay team đẻ ra cả đống tool lặt vặt, từ đặt cơm trưa cho tới book phòng họp, trước đó toàn quản bằng Google Sheet. Mấy câu hỏi số liệu của khách ngày xưa phải nhờ backend viết SQL, giờ anh ấy dựng một cái MCP kèm bộ từ điển giải thích từng bảng dữ liệu, ai không rành kỹ thuật cũng tự chat ra được dashboard.

Ở công ty cũ của mình còn đi xa hơn, người bên vận hành và back office cũng được phát công cụ để tự build. Có một bạn bên nhân sự lấy bộ công cụ mình làm rồi đưa được hẳn một sản phẩm lên production. Chất lượng tới đâu thì mình chưa biết, chỉ biết là bây giờ bên tech không còn nắm được bên kia đang xây cái gì, đang cần những dữ liệu nào nữa.

## Review code

Trong nhóm, một thầy làm giảng viên đại học hỏi cả nhóm rằng bây giờ một ngày đẩy cả chục nghìn dòng code đâu có khó, vậy ai ngồi review cho nổi.

Mình cũng từng đọc một [nghiên cứu của nhóm Carnegie Mellon và Stanford](https://arxiv.org/abs/2607.01904) theo dõi một công ty đặt mục tiêu gấp đôi số PR mỗi kỹ sư. Sau gần một năm, tỷ lệ PR có người review giảm từ 89% xuống 68%, PR nhận được nhận xét có nội dung giảm từ 39% xuống 21%, trong khi mỗi người review phải ôm số PR gấp đôi trước. Nhóm tác giả có nói rõ công ty này thuộc loại thuận lợi cho AI nên cũng không thể coi đó là mức chung của ngành. Nhưng xu hướng overload của reviewers thì có thể nhìn thấy rõ được.

Mỗi người trong buổi lại tiếp cận cho vấn đề này một cách khác nhau. Team của bạn làm AI/data đã thử cho Copilot review nhưng không đủ đảm bảo, cuối cùng thì vẫn phải cần người, nên giờ chuyển sang review cái sinh ra code, tức là mấy cái skill, agent với workflow, kiểm cho kỹ rồi mới tin code nó viết. Bên sàn thương mại điện tử thì gần như không review code nữa mà dồn sức vào end-to-end test, chạy lại hành vi thật của user với cỡ một triệu test case, và bạn mình bảo xây được hệ thống test đó giờ còn khó hơn xây feature. Công ty của bạn làm infra thì đang làm một hệ thống đầu vào là ticket, đầu ra là pull request, anh em chuyển sang viết code cho chính cái hệ thống đó.

Nghe tới đây thì bạn mình làm incident management nhắc nhở quan trọng là test chạy qua hay demo bấm thấy được thì chưa chắc phần mềm đã đúng, vẫn có thể có một input nào đó làm nó sập. Có những hệ thống quan trọng đến mức 1 lỗi nhỏ có thể gây hậu quả lớn, không chỉ là về tiền, mà còn là sinh mạng con người. Ví dụ như trong các dịch vụ public safety, sai sót trong hệ thống phản hồi có thể dẫn đến những hậu quả không lường trước.

## Estimate và responsibility

Thầy còn kể thêm về một công ty lâu năm vào trường dạy Scrum mà nay đã bỏ luôn bước estimate. Thầy ví nó như đi thi ACM, làm đúng 99% mà còn rớt một test thì vẫn là fail, không ai biết bao giờ mới sửa xong. Cái này mình cũng trải nghiệm trên người luôn rồi. Mười giờ đêm mình cho agent tự chạy để sáng có cái đọc, đinh ninh hôm sau là release được, tới sáng mở ra thì chưa đủ chất lượng, phải làm lại cả ngày hôm đó.

Bạn làm AI/data vẫn cho rằng cần phải estimate, vì không có con số thì không biết nói sao với khách. Có điều phần cần ước lượng giờ là test, viết tài liệu, review, còn phần code chỉ cộng thêm một chút. Bạn làm incident management nhìn theo hướng khác, estimate với bạn ấy còn là thời gian để một kỹ sư nắm được sản phẩm đủ sâu. AI không chịu trách nhiệm thay ai được, nên theo bạn ấy người kỹ sư có giá trị là người tự xử lý được sự cố trên production lúc không có AI bên cạnh. Không phải lúc nào cũng có thể ssh vào server rồi chạy Claude Code lên quẩy được.

Cuối buổi một khái niệm thú vị đã được nhắc tới, "nợ nhận thức", ý là người kỹ sư giao ra một thứ mà chính mình không hiểu hết. Trước đó bạn làm AI/data cũng đề cập một ý gần vậy về nợ kỹ thuật, rằng AI tạo ra nợ mà người làm không biết tới khái niệm đó thì không biết mình đang nợ gì, để lâu thành bom nổ chậm. Cá nhân mình thấy đây là một ý quan trọng, cần đặt vấn đề nghiêm túc đối với công việc và thái độ chuyên nghiệp với công việc của một kỹ sư.

## Dạy gì cho sinh viên?

Phần này thầy tự hỏi, và thầy bảo hỏi ra nghe cũng hơi đau. Có còn cần dạy kỹ thuật lập trình, cấu trúc dữ liệu, mạng máy tính nữa không? Thầy nhắc một kiểu lập luận đang phổ biến, rằng ông bà mình code bằng thẻ đục lỗ, rồi tới assembly, rồi ngôn ngữ bậc cao, giờ tới ngôn ngữ tự nhiên thì mấy tầng dưới khỏi học. Thầy không hoàn toàn tán thành với cách ví đó. Từ C xuống mã máy thì compiler đảm bảo dịch đúng, còn từ ngôn ngữ tự nhiên ra code thì chưa ông nào dám nói chắc là đúng. Nhưng thầy cũng nhận là có những thứ bây giờ không còn cần thật, và thầy chưa biết nên giữ lại cái gì.

Bạn làm AI/data cho rằng nên hỏi dạy tới đâu thì hay hơn, và bạn ấy nghiêng về giữ mấy môn nguyên lý, bỏ bớt mấy môn kiểu lập trình mobile hay web. Bạn làm incident management cũng đề cập đến việc trao đổi với những người thiếu base PPL, DSA đã từng gặp nhiều khó khăn trong giao tiếp và giải thích các thuật ngữ.

Cách mà các doanh nghiệp tuyển dụng cũng đã có thay đổi nhất định. Bạn bên sàn thương mại điện tử năm rồi phỏng vấn cả trăm ứng viên, kể là giờ không chấm code đẹp hay xấu nữa. Bạn ấy cho một đề thiết kế hệ thống, ai thuần dán đề vào AI rồi đọc lại kết quả là rớt, còn nếu AI bảo dùng MySQL thì bạn ấy hỏi tiếp tại sao ở đây là MySQL mà không phải MongoDB. Bạn làm AI/data thì cho ứng viên năm phút dùng AI tìm hiểu một câu khó rồi bắt giải thích lại. Nhìn chung thì việc sử dụng AI trong phỏng vấn đã không còn bị cấm, nhưng cách sử dụng như thế nào cho chất lượng lại là thứ sẽ được đánh giá cẩn thận và nghiêm túc hơn.

Riêng mình thì chưa thể nhìn ra một kỹ sư vài năm nữa cần đạt chuẩn gì. Lúc này mình chỉ thấy rằng nhiều thứ ngày xưa phải biết trước mới làm được thì giờ có thể để AI đi tìm hiểu rồi mình đọc sau, miễn là đọc xong mình hiểu và cãi lại được nó.