
# Backend Docs

## Stacks(open source)

<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=JavaScript&logoColor=white">
<img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=Express&logoColor=white">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=MongoDB&logoColor=white">

<img src="https://img.shields.io/badge/Heroku-430098?style=for-the-badge&logo=Heroku&logoColor=white">

- mongoose
- jsonwebtoken
- bcryptjs
- cors
- classificator
- colors
- dotenv
- express-async-handler
- mongoose-encryption
- nodemon
- nodepapago
- socket.io
- wink-pos-tagger

## Database Diagram

## Directory 구조
```
📁Backend
├── 📁ai
│   └── classifier.js
├── 📁config
│   ├── db.js
│   └── generateToken.js
├── 📁controllers
│   ├── chartController.js
│   ├── chatControllers.js
│   ├── commentControllers.js
│   ├── messageControllers.js
│   ├── reportControllers.js
│   ├── reportsysControllers.js
│   ├── unitControllers.js
│   └── userControllers.js
├── 📁middleware
│   ├── authMiddleware.js
│   └── errorMiddleware.js
├── 📁models
│   ├── chartModel.js
│   ├── chatModel.js
│   ├── commentModel.js
│   ├── messageModel.js
│   ├── reportModel.js
│   ├── reportsysModel.js
│   ├── unitModel.js
│   └── userModel.js
├── 📁routes
│   ├── chartRoutes.js
│   ├── chatRoutes.js
│   ├── commentRoutes.js
│   ├── messageRoutes.js
│   ├── reportRoutes.js
│   ├── reportsysRoutes.js
│   ├── unitRoutes.js
│   └── userRoutes.js
├── package.json
└── server.js
```

## API

### **사용자 API**
 - ****POST** /api/user/add**

| 기능 | 사용자 추가 |
|--|--|
| Access| Protected(Admin)  |
| Required | Rank, Name, DoDID, Type
| Return |_id, Name, Rank, DoDID, Type, Invcode, Unit |
 
 - ****POST** /api/user/register**
 
| 기능 | 회원가입(추가된 사용자)  |
|--|--|
| Access| Public  |
| Required | password, DoDID, Invcode |
| Return |  _id, DoDID, Type, pic, token |

 - ****POST** /api/user/login**

| 기능 | 사용자 로그인 |
|--|--|
| Access|Public    |
| Required | DoDID, password |
| Return | _id, Name, Rank, DoDID, email, Role, number, milNumber, Type, pic, Unit, token |

 - ****PUT** /api/user**

| 기능 | 사용자 정보 수정 |
|--|--|
| Access|Protected  |
| Required | Rank, Name, email, milNumber, number|
| Return |_id, Name, Rank, DoDID, email, Role, number, milNumber, pic  |

 - ****PUT** /api/user/updateweb**

| 기능 |사용자 정보 수정(WEB)  |
|--|--|
| Access|  Protected|
| Required |DID, Rank, Role  |
| Return |_id, Name, Rank, DoDID, email, Role, number, milNumber, pic  |


 - ****PUT** /api/user/pic**

| 기능 | 유저 사진 수정  |
|--|--|
| Access| Protected |
| Required | pic |
| Return |  _id, Name, Rank, DoDID, email, Type, number, milNumber, pic |

 - ****GET** /api/user/unit?unit=**

| 기능 | 부대 정보 검색  |
|--|--|
| Access| Protected |
| Required | URL Query String(unit) |
| Return | Matched unit DB(json)  |

 - ****GET** /api/user?search=?index=**

| 기능 | 사용자 정보 검색  |
|--|--|
| Access|  Protected|
| Required | URL Query String(search or index) |
| Return | Matched users DB(json) |





### **부대 API**
 - **GET** /api/unit/get

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |

 - **POST** /api/unit

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |

 - **PUT** /api/unit/

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |

 - **put** /api/unit/logo

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |




### **보고카드 API**
 - **GET** /api/report?sender=?receiver=

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |

 - **POST** /api/report

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |

 - **PUT** /api/report

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |




### **보고체계 API**
 - **POST** /api/reportsys

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |

 - **POST** /api/reportsys

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |

 - **DELETE** /api/reportsys

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |

 - **GET** /api/reportsys?search=

| 기능 |  |
|--|--|
| Access |  |
| Required |  |
| Return |  |




### **조직도 API**

 - **GET** /api/chart

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |

 - **POST** /api/chart/add

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |

 - **POST** /api/chart/edit

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |

 - **POST** /api/chart/delete

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |




### **댓글 API**
 - **POST** /api/comment

| 기능 |  |
|--|--|
| Access|  |
| Required |  |
| Return |  |

