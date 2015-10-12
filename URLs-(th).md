**นี่คือตัวอย่างโครงสร้างตัวอย่าง อาจจะไม่ได้ใช้ในรูปแบบจริง**
```
mcShop.io/
mcShop.io/api:{request}
```
รายชื่อ Request
```
api/items/{limit}/{page} //รายชื่อ item (item listing)

api/top10
api/top{n} //แทน n ด้วยจำนวน

api/pro

api/auth:login
api/auth/me
api/auth/{username}
api/auth/{id}
```
Website URLs
```
/home
/pages
/store[/carts]
/topup (หรือ /donate)

/account
/admin

/user/{name}

/help
```