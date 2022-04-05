### 1. 登录
#### Request
- Method: **POST**
- URL: ``` /user/login ```
- Parameters:
```
username,password
```
#### Response
- success
```
{
    "status": 0,
    "data": {
        "id": 2,
        "username": "user1",
        "password": "",
        "email": "user1@csu.edu.cn",
        "phone": "13800138000",
        "question": "问题",
        "answer": "答案",
        "role": 1
    },
    "message": "登录成功"
}
```