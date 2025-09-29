# set up môi trường

1. Clone repo về máy
2. Cài đặt các gói phụ thuộc ( npm i )
3. Thêm middleware " app.use(express.json()) " tại file app.js

# testing với postman

1.  Chạy demo app ( node app.js )
2.  Tạo request tương ứng với các route cần test

    2.1 /register

        - Tạo request POST cho /register (POST http://localhost:3000/api/auth/register )

        - Mở tab body nhập thông tin username và password ( {"username":"admin","email":"admin123@gmail.com","password":"12345"} )

        - Bấm send để gửi request

-> Kết quả: Status 200 OK, trả về {"message":"User registered successfully!"}

    2.2 /login

        - Tạo request POST cho /login (POST http://localhost:3000/api/auth/login )

        - Mở tab body nhập thông tin email và password ( {"email":"admin123@gmail.com","password":"12345"} )

        - Bấm send để gửi request

-> Kết quả: Status 200 OK, trả về token 

-> Nếu sai username | password | tài khoản chưa đăng ký, kết quả : trả về UI login

    2.3 /profile

        - Tạo request GET cho /profile (GET http://localhost:3000/api/auth/profile )

        - Mở sang tab Authorization 

        - ở Auth Type chọn Bearer Token, sau đó dán token được response khi login vào 

-> Kết quả: Status 200 OK, trả về thông tin profile {"_id":"68da74435d12c3afadf96891","username":"admin","email":"admin123@gmail.com","__v":0}

