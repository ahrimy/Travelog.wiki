## Firestore 저장 형식
```js
// User 정보 데이터
const Users = {
  username: {
    password: "비밀번호",
    createdAt: "회원가입 한 시간",
    updatedAt: "수정된 시간",
    image: "프로필 사진 url",
    description: "프로필 설명",
    starredUsers: ["북마크한 사용자 username"],
  },
};
```
