# Fireside Chat With Dr. Werner Vogels

Ghi chép buổi trò chuyện với **Dr. Werner Vogels**, CTO của Amazon, tại văn phòng **AWS Việt Nam** (TP.HCM) ngày 2/10/2026, trong chương trình AWS First Cloud Journey.

![Fireside chat with Dr. Werner Vogels — October 2, 2026](images/title-slide.jpg)

| | |
|---|---|
| Khách mời | **Dr. Werner Vogels**, CTO Amazon |
| Dẫn chuyện | **Nguyễn Gia Hùng**, Solutions Architect Manager, AWS Vietnam · **My Nguyen**, Sr Prototyping Architect, AWS Vietnam |
| Chủ đề | "Renaissance Developer": kỹ sư cần gì trong thời AI |

> Ghi chép cá nhân dựa trên bản ghi âm của người tham dự. Bản ghi bắt đầu giữa chừng, đúng lúc đang bàn về phẩm chất "polymath", nên các phần trước đó không có ở đây. Lời Werner Vogels được tóm lược và dịch ý sang tiếng Việt; câu trích để nguyên tiếng Anh. Vài chỗ trong bản ghi nghe không rõ, những chỗ đó được ghi chú lại.

## Mục lục

1. [Builder thật sự và giá trị của người chỉ muốn code](#1-builder-thật-sự-và-giá-trị-của-người-chỉ-muốn-code)
2. [Polymath: vừa sâu vừa rộng](#2-polymath-vừa-sâu-vừa-rộng)
3. [Team nhỏ, ai cũng biết cả hệ thống](#3-team-nhỏ-ai-cũng-biết-cả-hệ-thống)
4. [Automated reasoning và formal verification](#4-automated-reasoning-và-formal-verification)
5. [AI làm prototype nhanh hơn: có nên đổi cách quyết định làm gì?](#5-ai-làm-prototype-nhanh-hơn-có-nên-đổi-cách-quyết-định-làm-gì)
6. [AI giống trình biên dịch, nhưng đầu vào thì mơ hồ](#6-ai-giống-trình-biên-dịch-nhưng-đầu-vào-thì-mơ-hồ)
7. [Review theo mức độ rủi ro](#7-review-theo-mức-độ-rủi-ro)
8. [Tự hào về công việc vô hình](#8-tự-hào-về-công-việc-vô-hình)
9. [Công nghệ là để phục vụ con người](#9-công-nghệ-là-để-phục-vụ-con-người)
10. [Điều mình mang về](#10-điều-mình-mang-về)

---

## 1. Builder thật sự và giá trị của người chỉ muốn code

Bản ghi bắt đầu khi Vogels đang nói: có những người sẽ vui vẻ lập trình cả đời mà không muốn làm kiến trúc sư, và điều đó hoàn toàn ổn. Công ty cần ghi nhận họ ngang với kiến trúc sư.

> "We need to reward them just as much as we do our architects. Because they're the real builders."

## 2. Polymath: vừa sâu vừa rộng

Người dẫn chuyện hỏi: làm sao có được kiến thức rộng kiểu thời Phục Hưng mà không bị dàn mỏng?

Vogels trả lời theo hai phía:

- **Phía công ty:** lâu nay chỉ thưởng cho kỹ sư giỏi sâu một mảng. Nhưng không ai làm việc một mình. Công ty phải bắt đầu ghi nhận cả độ rộng.
- **Phía kỹ sư:** vẫn phải sâu. Vẫn cần thành chuyên gia database chẳng hạn. Khác biệt là giữa:
  - **lập trình viên chữ "I"**: chỉ sâu một mảng;
  - **lập trình viên chữ "T"**: vẫn sâu, nhưng dùng hiểu biết đó để giúp đồng nghiệp làm UI, tầng giữa hay business logic.

Ví dụ của ông: một kỹ sư database hiểu dữ liệu được dùng thế nào thì có thể thiết kế schema khác đi. Chỉ cần giải thích cho người viết business logic vì sao câu query của họ sẽ quét cả bảng thay vì lấy từ cache là đã giúp họ rất nhiều.

Ông khuyên kỹ sư **tò mò**: hệ thống của mình được dùng ra sao, xung quanh đang xảy ra gì. Hãy đọc nhiều. Sách khoa học viễn tưởng tập cho mình nghĩ về tương lai và tác động của công nghệ. Sách kinh doanh giúp hiểu doanh nghiệp thật sự muốn đạt điều gì. Ở startup, kỹ sư database vốn đã phải giúp mọi người viết phần mềm. Ở doanh nghiệp lớn, phần "I" lại thường được thưởng nhiều hơn, và đó là thái độ các công ty cần thay đổi.

> "If we want better systems being built, we need to make sure that every engineer understands the overall system, and that they help each other."

## 3. Team nhỏ, ai cũng biết cả hệ thống

Vogels ủng hộ team nhỏ khoảng 10–12 người, tức ý tưởng "two-pizza team". Ông đùa *"enough with the pizzas"*, nhưng tinh thần vẫn vậy: team cỡ đó thì ai cũng biết người khác đang làm gì mà không cần họp. Họp đứng Scrum 15 phút mỗi sáng với 40 người là không khả thi.

> "If you want to be nimble and move fast, keep your teams small."

## 4. Automated reasoning và formal verification

Một phần tương lai, nhất là ở mảng bảo mật, là **automated reasoning** và **formal verification**: *chứng minh* được phần mềm làm đúng điều ta bảo nó làm, và chứng minh được ta thật sự bảo vệ khách hàng.

Với AI agent, muốn đặt guardrail thì bên dưới cần những kỹ thuật này để chứng minh **agent không thoát ra khỏi sandbox**. Với khách hàng, việc đó chỉ nên là *"một cái nút để bấm"*. Lời khuyên của ông: kể cả khi bạn là kỹ sư database, học về automated reasoning sẽ cho bạn kỹ thuật mới có thể dùng được về sau.

## 5. AI làm prototype nhanh hơn: có nên đổi cách quyết định làm gì?

Người dẫn chuyện vốn làm prototype, và kể việc trước mất vài tuần thì giờ gần như làm xong trong một lần với AI. Vogels đáp đùa: *"Says the engineer who works on prototypes."*

Vogels kể chuyện nội bộ Amazon. Quy trình **Working Backwards** (làm ngược từ khách hàng) có 4 tài liệu, viết **trước khi có một dòng code**:

1. **Press release**: mô tả bằng ngôn ngữ rõ ràng, đơn giản sản phẩm là gì đối với khách hàng.
2. **FAQ**: khoảng 10–15 câu hỏi phải trả lời rõ ràng.
3. và 4. **Một phần hướng dẫn sử dụng**: khách sẽ dùng sản phẩm thế nào.

Quy trình này nặng nề nhưng phục vụ Amazon và AWS rất tốt. Nó cũng chặn thói quen của kỹ sư là nghĩ tới version 2 khi đang làm version 1:

> "Build only that, build exactly that what the customer wants."

Với công cụ AI, ông gợi ý **làm prototype trước**: dựng nhanh một bản thử, tự dùng một thời gian, rồi mới viết PR/FAQ với hiểu biết tốt hơn. Tài liệu vẫn cần, chỉ là có prototype đi trước. Ông kể một sản phẩm (trong bản ghi nghe được là Amazon Q) ra đời từ một nhóm nhà nghiên cứu tự chắp một công cụ để phục vụ việc nghiên cứu của họ. Người khác nghe tiếng rồi dùng theo, và công cụ dần thành sản phẩm.

Với đổi mới thật sự, ta không biết trước cái gì sẽ chạy. Khi làm **Amazon Fresh** (giao đồ tươi), Amazon không biết khách muốn gì. Họ chỉ phát hiện khung giờ giao được ưa chuộng nhất là **6 giờ sáng** sau khi đã làm ra sản phẩm. Amazon Fresh ban đầu viết bằng Ruby on Rails vì làm prototype nhanh, và đội biết sẵn là sau này sẽ phải chuyển sang nền tảng mở rộng được.

Ông nhắc keynote gần đây của DHH, người tạo ra Rails, ở hội nghị Rails: giờ có thể viết ngôn ngữ tự nhiên để sinh ra Rust. Theo số liệu DHH đưa ra, một ứng dụng Rails điển hình xử lý khoảng 250 giao dịch/giây, còn Rust khoảng 25.000. Kết luận của Vogels: làm prototype nhanh rất có ích, và ngôn ngữ của kết quả đầu ra không còn quan trọng như trước.

## 6. AI giống trình biên dịch, nhưng đầu vào thì mơ hồ

AI có lúc giống một **trình biên dịch**: compiler sinh mã máy, và không ai đọc mã máy nữa vì đầu vào là ngôn ngữ lập trình có luật, có kiểu, có ràng buộc. Điểm khác của thế giới mới là **đầu ra** vẫn là ngôn ngữ lập trình, còn **đầu vào** là ngôn ngữ tự nhiên, rất thiếu chính xác. *Đảo hai chữ trong đầu vào là ra một chương trình khác hẳn.*

> "These machines don't know how to say 'I don't know.' They'll make something up."

Vì vậy vẫn phải đọc những gì AI sinh ra. Vogels nói thẳng rằng code do Claude Code sinh ra *"là một mớ hỗn độn"*:

> "If you look at the code, you're like, 'Really? Well, a junior developer would get fired for this.'"

## 7. Review theo mức độ rủi ro

Nhưng không thể review mọi thứ, vì làm vậy thì mọi lợi ích về hiệu suất mất sạch. Phải **đánh giá rủi ro** của từng phần mềm được sinh ra:

- **Tóm tắt cuộc họp:** liếc qua là đủ.
- **Nội dung marketing gửi khách:** cần một người đọc và duyệt.
- **Phần đụng tới dữ liệu cá nhân:** đầu tư review nhiều hơn hẳn.
- **Tài chính, y tế, ngành chịu quản lý:** dành nhiều thời gian xem kỹ.

> "You can't say 'AI did that.' No, no, no — you used the tool."

Giống như không thể đổ lỗi cho compiler khi chính mình viết code sai.

## 8. Tự hào về công việc vô hình

Vogels gọi nghề kỹ sư là *"công việc tuyệt nhất thế giới"*: code chạy, tồn tại và tạo ra giá trị. Nhưng việc tốt nhất của bạn thường **vô hình**. Về nhà khoe với mẹ hàm hôm nay mình viết tuyệt lắm, mẹ chỉ "ừ". Người dùng bấm nút "Mua" trên Amazon, rồi gói hàng tới. Không ai nghĩ tới dự báo nhu cầu, chống gian lận, việc xóa hàng trăm triệu đánh giá giả mỗi năm, hay điều phối hàng chục nghìn robot trong một kho.

> "You need to have professional pride in what you do — in your execution, in the code that you write, in your operational excellence."

## 9. Công nghệ là để phục vụ con người

> "We build technology for people. We don't build it for technology's sake."

Ông không đoán được thế giới 5 năm tới ra sao, vì 5 năm trước cũng không ai đoán được hôm nay. Nhưng ông muốn AI tập trung **khuếch đại những gì con người giỏi**: phán đoán, sự thấu hiểu, sáng tạo, sự đồng cảm. Đó là những thứ công nghệ sẽ không bao giờ có. Cũng vì thế mà các phẩm chất của *Renaissance Developer* không có phẩm chất nào là về công nghệ.

> "In the end we build things for people, and we're the ones that are important."

Người dẫn chuyện kết lại: hãy tự hào về công việc của mình, và dùng AI để khuếch đại những phẩm chất tốt nhất của con người. Ban tổ chức tặng Vogels một món quà là cà phê, vì Việt Nam là *"một đất nước của những builder, và của cà phê"*.

---

## 10. Điều mình mang về

- **Sâu một mảng, nhưng hiểu cả hệ thống.** Làm lập trình viên chữ "T": giỏi phần của mình và đủ hiểu xung quanh để giúp người khác.
- **Đọc nhiều và tò mò** về cách hệ thống được dùng, về nghiệp vụ, kể cả sách khoa học viễn tưởng.
- **Có thể làm prototype trước, nhưng vẫn viết tài liệu.** AI rút ngắn đường từ ý tưởng tới bản chạy thử. Hiểu đúng vấn đề của khách hàng (PR/FAQ) vẫn là việc của người.
- **Luôn đọc những gì AI sinh ra, và đọc kỹ tới đâu tùy rủi ro.** Mình dùng công cụ thì mình chịu trách nhiệm, không thể nói "AI làm".
- **Tự hào về công việc kể cả khi không ai thấy,** và nhớ rằng công nghệ làm ra là để phục vụ con người.
