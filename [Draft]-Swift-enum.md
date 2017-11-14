Nội dung của trang này là về Swift enum và 1 vài cách áp dụng nó trong dự án gần nhất

Sơ qua về dự án gần nhất
Mục tiêu của dự án là xây dựng một ứng dụng cho phép người sử dụng nhập điểm tennis của mình, tất nhiên nó bao gồm tất cả các tính năng như hầu hết các ứng dụng khác có như đăng nhập, đăng ký, tạo nhóm, kết bạn ...
Mình đánh giá thì nó không khó, chẳng có gì mới ngoài việc đang code MVC thì sang dự án này dùng MVVM với RxSwift 🥇 

Về `enum` thì dự án này cũng dùng nhiều

1. Define kiểu dữ liệu kiểu như `TennisCourtType`: `clay`, `hard`, `grass`, `carpet`

2. Define user information type
```swift
enum UserInfoType {
    case profileImage(image: UIImage?, imageURLString: String?)
    case name(name: String?)
    case email(value: String?)
    case birthday(value: String?)
    case sex(value: Gender?)
}```

1 thì có vẻ đơn giản nhưng mà kiểu 2 thì có vẻ phức tạp hơn (và không có trong Objective-C). Vậy thì các dùng với kiểu số 2 như thế nào? khi nào nên dùng? và có lợi gì không?

Đi từ đơn giản trước đi
### Khai báo enum như thế nào
Thực ra thì cũng không khó lắm, có mấy kiểu như trên thôi

```swift
enum CourtType: String {
}```
ko biết viết gì tiếp, hôm nào có hứng viết sau