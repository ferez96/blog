---
title: "Tôi Đã Xây Bộ Não Thứ Hai Sai Hai Lần"
date: 2026-08-01
draft: false
series: "Nhật ký học lại nghề"
description: "Lần đầu tôi biến nó thành database. Lần hai tôi đổi công cụ rồi lặp lại đúng cái sai đó. Tới lần ba thì nó mới bắt đầu trả lại thứ gì đó."
---

Hồi còn mới vô công rỗi nghề, tôi thả thính rất nhiều công ty. Tôi không có chọn lọc gì nhiều, thấy ai đăng số lương cao cao là nhắn tin lân la hỏi ngay. Hệ quả là mấy chốc tôi chả nhớ nổi mình đã nộp vào những cty nào nữa. Đến khi có HR/TA liên lạc thì cứ ngớ người ra, lục tung máy lên mới kiếm lại được JD để biết sắp thảo luận về công việc gì. Job hunting trở thành một mớ bòng bong hỗn độn. Không đến mức ác mộng, nhưng tôi chính thức lạc trong đó không biết đường ra.

Cùng lúc đó là một câu hỏi khác, lởn vởn lâu hơn nhiều. AI chạy nhanh quá và tôi chẳng có cách nào bắt nó dừng lại, nên câu hỏi của tôi chưa bao giờ là làm sao để không bị thay thế, mà là làm sao để thích nghi, [đúng chỗ tôi dừng lại ở bài trước](/vi/posts/21st-centurys-steam-turbine/).

Thế là tôi làm đúng cái việc mà dân kỹ thuật hay làm khi thấy đời mình lộn xộn: tôi đi làm một cái bánh xe.

***

Tháng 4, tôi mở repo [career-path-2026](https://github.com/ferez96/career-path-2026). Commit đầu tiên 18 file, 567 dòng, đặt tên rất chỉn chu là "chore: initial project structure & main flows". Markdown-as-code, lúc đó chưa có vault chưa có gì. Kèm theo một file `CURSOR.md` 208 dòng hướng dẫn vận hành. Hai trăm lẻ tám dòng hướng dẫn, để quản lý việc đi xin việc của đúng một người, là tôi.

Nó chạy được thật. Mỗi application có stage riêng, có đếm số ngày im lặng, tự nhặt ra những cái quá hạn mà tôi đã quên sạch. Từ chỗ ngớ người mỗi lần HR gọi, tôi thành người biết chính xác cái nào đang kẹt ở đâu và kẹt bao lâu. Phần theo dõi thì nó làm tốt, và tôi giữ tới giờ.

Rồi cái bánh xe phình ra. Tới bản 0.2.0 tôi đã nhét vào đó một web server, một lớp gọi LLM, và cả một hệ theo dõi chi phí token. Ở khúc nào đó tôi đã nghĩ cái này làm SaaS cho người đi xin việc được đấy. Nói cho gọn: tôi bắt đầu từ chỗ không nhớ nổi mình nộp CV vào đâu, và kết thúc ở chỗ ngồi viết hệ thống giám sát chi phí token.

Ngày 12 tháng 5 tôi xoá. Mô hình pipeline thì tạm gọi là thành hình nên tôi giữ lại. Còn ý tưởng khởi nghiệp thì tiến hoá thành cát bụi.

Nhưng mấy tuần đổ vào cái SaaS chết yểu đó chưa phải cái giá đắt nhất. Cái đắt hơn nằm chỗ khác, và lúc đó tôi không nhìn ra. Muốn ghi một thứ gì xuống, tôi phải nhớ nó thuộc schema nào, nằm ở file nào, cột nào. Còn mấy ý nghĩ vụn vặt kiểu "công ty này phỏng vấn hỏi lạ lắm" thì không có chỗ nào chứa, đơn giản vì tôi có thiết kế chỗ cho nó đâu. Nên tôi không ghi. Và cái gì không ghi thì mất.

Đó là lần sai thứ nhất: tôi xây một cái database rồi gọi nó là hệ thống ghi chép.

***

Obsidian tôi bắt đầu gần như cùng tuần với cái repo đó, tới nay được ba tháng rưỡi. Ban đầu cũng chỉ là một cấu trúc PARA copy về, không hơn. Nó có giá trị lên từng ngày không phải vì tôi tối ưu nó, mà vì tôi dọn hẳn việc hằng ngày vào trong đó: một phần forecast cho việc sắp tới, một phần review để nhìn lại cái gì thật sự quan trọng, và daily note, chỗ tôi làm việc chính, link ra mọi thứ tôi cần. Cần gì thì click vào link, nhảy vào không gian đó, đọc. Tình cờ vớ được thứ gì hay thì quay về trang chủ ghi lại một dòng, để sau này còn biết đường quay lại.

Nó chạy giống cách đầu tôi vẫn làm việc, nên nó thừa hưởng luôn cả chỗ hỏng. Ý tưởng ghi xuống rồi mục đi vì tôi quên review, không phải vì lười, mà vì việc review đơn giản là không thú vị. Còn nếu nhồi hết mọi thứ vào cùng một không gian tập trung, tôi ngập trong đống chẳng liên quan gì tới con đường mình đang đi.

Rồi tôi lại sai đúng một kiểu cũ, chỉ khác cái công cụ. Tôi bắt đầu ngồi tối ưu index, tối ưu query, cấu trúc chặt tới từng mảnh thông tin, y hệt hồi ngồi với cái CSV kia. Nhưng Obsidian không phải database, và ép nó chạy như database thì cái giá phải trả là thời gian với động lực, đúng hai thứ mà vault nào chết cũng vì thiếu. Đó là lần sai thứ hai, và nó buồn cười hơn lần đầu: tôi đổi công cụ để chữa một thói quen, rồi bê nguyên thói quen đó sang công cụ mới.

Lần này tôi nhận ra sớm hơn. Nguyên tắc tôi chốt lại: chỉ giữ cấu trúc ổn định ở ba cấp đầu, cho những thứ thật sự quan trọng, còn lại để trôi.

***

Sang việc mới thì bài toán đổi hẳn. Tôi cần hiểu quy trình nghiệp vụ và onboard nhanh nhất có thể, [ba ngày đầu tôi đã kể ở bài trước](/vi/posts/nguoi-moi-nhat-phong/). Ngoài kia có cả đống knowledge explorer mã nguồn mở, cắm vào là chạy. Tôi không dùng cái nào, và năm ngày sau khi vào công ty thì chốt luôn: tự xây.

Không phải vì chúng chậm. Kể cả onboard nhanh được với một open-source solution, tôi vẫn phải học hai thứ cùng lúc: học công cụ, và học chính hệ thống tri thức của công ty. Rồi tới lúc câu trả lời sai, mà chắc chắn sẽ có lúc sai, tôi không có cơ sở nào để biết lỗi nằm ở công cụ hay nằm ở tài liệu. Với tôi thứ đáng sợ nhất không phải AI trả lời sai. Là AI trả lời sai với sự tự tin tuyệt đối, còn tôi thì không có đường nào bắt lỗi.

Cụ thể thế này. Có lần tôi cần biết công thức tính lương cho nhân viên. Cách truyền thống: hỏi đồng nghiệp. Anh ấy biết thật, nhưng con người không nhớ hết được, nên vừa nói vừa phải nhảy từ tài liệu này sang tài liệu khác để tìm chỗ trích cho chắc. Ba mươi phút của hai người, vẫn chưa xong.

Tôi quay về máy, hỏi agent đang cắm vào knowledge base. Năm tới mười phút sau tôi có thứ mình cần, và nhiều hơn thứ tôi hỏi: không chỉ công thức, mà cả tiến độ phát triển của nó, cái nào đã release, cái nào còn nằm trong kế hoạch, kèm link tới từng chỗ. Cái link mới là phần đáng giá nhất. Nó cho tôi đường tự đi kiểm chứng, đúng thứ tôi bỏ open-source để giữ lại.

***

Nhưng đừng đọc đoạn trên như một cái kết đẹp, và nhất là đừng đọc nó như một hệ thống đã chạy ổn định. Phần knowledge base này mới được bốn tuần tuổi. Nó chỉ tốt đúng bằng đống tài liệu đổ vào nó: tài liệu cũ thì agent lặp lại cái cũ, vẫn bằng giọng tự tin y hệt lúc nó đúng. Obsidian cũng không tự nhiên mà sống. Ba tháng rưỡi qua tôi vẫn quên review đều đặn, mấy dòng ghi vội vẫn mục đi như thường.

Phần công tay đó là chỗ tôi đang gỡ. Mấy tuần nay tôi dọn dần cấu hình với thói quen làm việc vào một repo dotfiles, để cái gì lặp lại được thì máy lặp, tôi khỏi phải nhớ. Chưa xong, và tôi cũng chưa biết nó dừng ở đâu.

Tính ra tôi cũng làm đủ ba cái bánh xe rồi: cái pipeline xin việc, cái vault, cái knowledge base. Ghép lại thì được một cái xích lô. Không phải cỗ xe người ta hay vẽ ra mỗi lần nói về AI, nhưng nó chạy, và nó chở được tôi.

Thứ tôi giữ lại được sau ba lần đẽo không phải một hệ thống, mà là một tiêu chí: **cái gì tôi không mở ra nhìn vào trong được thì tôi không tin nó.**
