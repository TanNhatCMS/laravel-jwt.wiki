# Cài đặt qua trình soạn thảo
Chạy lệnh sau để lấy phiên bản mới nhất:

`composer require tymon/jwt-auth`

Thêm nhà cung cấp dịch vụ (Laravel 5.4 trở xuống)

Thêm nhà cung cấp dịch vụ vào providers mảng trong config/app.php tệp cấu hình như sau:

`'providers' => [
    Tymon\JWTAuth\Providers\LaravelServiceProvider::class,
]`

Xuất bản cấu hình

Chạy lệnh sau để xuất bản tệp cấu hình gói:

`php artisan vendor:publish --provider="Tymon\JWTAuth\Providers\LaravelServiceProvider"`

Bây giờ bạn sẽ có một config/jwt.php tệp cho phép bạn định cấu hình những điều cơ bản của gói này.

Tạo khóa bí mật

Tôi đã bao gồm một lệnh trợ giúp để tạo khóa cho bạn:

`php artisan jwt:secret`

Điều này sẽ cập nhật .env tập tin của bạn với một cái gì đó như JWT_SECRET=foobar

Đó là chìa khóa sẽ được sử dụng để ký mã thông báo của bạn. Điều đó xảy ra chính xác như thế nào sẽ phụ thuộc vào thuật toán bạn chọn sử dụng.