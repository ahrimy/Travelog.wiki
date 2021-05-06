## Firestore 저장 형식
```js
// List에 보여주기 위한 데이터
const PostOverviews = {
  postId: {
    image: "이미지url",
    date: "사용자가 설정한 날짜",
    coordinate: {
      latitude: "위도",
      longitude: "경도",
    },
    likes: "좋아요 수",
    comments: "댓글 수",
    createdAt: "생성된 시간",
    wirter: "작성자",
  },
};

// 실제 Post 상세 페이지를 위한 데이터
const PostDetails = {
  postId: {
    images: ["이미지 url"],
    date: "사용자가 설정한 날짜",
    location: {
      name: "위치",
      address: "주소",
      postalCode: "우편번호",
      country: "국가",
      coordinate: {
        latitude: "위도",
        longitude: "경도",
      },
    },
    likes: "좋아요 수",
    likeUsers: ["좋아요 한 사용자 usename"],
    comments: "댓글 수",
    createdAt: "생성된 시간",
    updatedAt: "수정된 시간",
    wirter: "작성자",
  },
};

// Post 댓글 데이터
const PostComments = {
  postId: {
    commentId: {
      writer: "작성자",
      comment: "댓글 내용",
      createdAt: "생성된 시간",
      updatedAt: "수정된 시간",
      recomments: [
        {
          writer: "작성자",
          comment: "대댓글 내용",
          createdAt: "생성된 시간",
          updatedAt: "수정된 시간",
        },
      ],
    },
  },
};

```