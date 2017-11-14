Đang có một vấn đề trong dự án mới là làm giao diện chat (nghe thôi đã không muốn làm rồi) nên đành phải Google xem giờ có thư viện nào dùng tốt không

.....

....

..

.

Sau một hồi thì có mấy ứng cử viên [MessageKit](https://github.com/MessageKit/MessageKit), [SlackTextViewController](https://github.com/slackhq/SlackTextViewController/releases), [NMessenger](https://github.com/eBay/NMessenger)
**MessageKit** được những người vốn dùng JSQMessagesViewController viết sau khi thư viện đó ngừng hỗ trợ mà với kinh nghiệm từ lần dùng JSQ trước đó nên mình nghĩ nó cũng thế (theo khuôn mà). Nhưng mà khi clone code về rồi chạy, đọc source thì thấy khác nhiều -> chuyển sang xem xét kỹ hơn

**SlackTextViewController** được các kỹ sư của Slack viết, thực tế nó là một ViewController chứa inputBar và quản lý hiển thị tin nhắn. InputBar và các cell đều có thể custom lại được. SlackTextViewController cũng không quá cồng kềnh, nó chỉ chứa những gì đơn giản nhất để có thể tạo ra một màn hình chat.

Cái hay ở đây là nó có sẵn một số tính năng như trên Slack như mention, hashtag, cho phép sửa lại tin nhắn đã gửi, typing indicator ...

SlackTextViewController chỉ chứa giao diên, mọi thứ thuộc về Model mình đều tự viết. Thậm chí như ở trên đã nói, cả inputBar và chat balloons đều custom đc

(oh. chắc phải tạo bảng mất)

Cuối cũng **NMessenger**, thư viện này dùng [Texture]() làm giao diện nhằm đạt khả năng render 60fps. Nhưng đây cũng là một cản trở với những người không quen dùng _Texture_ như mình nên là nó bị loại luôn. Nếu có thời gian sẽ tìm hiểu tiếp 😄 

Vậy là còn 2 ứng cử viên _MessageKit_ và _SlackTextViewController_ và một option nữa là tự viết mà không cần đến thư viện nào cả 👯‍♀️

Đầu tiên đi so sánh yêu cầu dự án với khả năng đáp ứng của thư viện

Yêu cầu thì đơn giản thôi

1. Chat đơn và chat nhóm (lại sinh ra một tá vấn đề về quản lý nhóm 😫)

2. Gửi text, system emoji, ảnh, video, link, location

3. Cho phép sửa tin nhắn đã gửi

4. Hiển thị một số thông báo hệ thống như: có người join vào nhóm chat, leave nhóm...

5. Yêu cầu về code: dể tích hợp, dễ custom, dễ mở rộng

Lập bảng vậỵ

| Tiêu chí  | MessageKit                           | SlackTextViewController                             |
|---        |---                                   |---|
| 1.Chat đơn và chat nhóm  | ✅ ✅ ✅ ✅ ✅         | ✅ ✅ ✅ ✅ ✅   |
| 2.Gửi text, system emoji, ảnh, video, link, location  | ✅ ✅ ✅ ✅ ✅   | ✅ ✅ ✅ ✅ ✅   |
| 3.Cho phép sửa tin nhắn đã gửi  | ✅ ✅ ✅          | ✅ ✅ ✅ ✅ ✅   |
| 4.Hiển thị một số thông báo hệ thống như: có người join vào nhóm chat, leave nhóm... | ✅ ✅ ✅ ✅ ✅        | ✅ ✅ ✅ ✅ |
| 5.Yêu cầu về code: dể tích hợp, dễ custom, dễ mở rộng| ✅ ✅ ✅ ✅           | ✅ ✅ ✅ ✅ ✅  |

Note: (3) không thấy trong demo của MessageKit nhưng nếu làm thì chắc không khó

(4) SlackTextViewController có khả năng custom rất tốt nên ko gì là ko làm đc cả

(5) MessageKit có quy định trước một số model như `Avatar`, `Sender` nên khi tích hợp sẽ phải convert từ model tương ứng của ứng dụng sang. Đồng thời các loại tin nhắn cũng được quy định và tích hợp sẵn (-> không mất công viết lại, nhưng lại khó custom)

---> Chọn dùng thư viện nào cũng được nhưng mà do bản tính hơi lười nên dùng cái có sẵn trước đã ✅ MessageKit

Vấn đề với **MessageKit**

1. Không cho lazy load ảnh và avatar
