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
    isPublic: "공개여부"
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
    likeUsers: ["좋아요 한 사용자 username"],
    comments: "댓글 수",
    createdAt: "생성된 시간",
    updatedAt: "수정된 시간",
    writer: "작성자",
    isPublic: "공개여부"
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

## 고려사항
- PostComments 를 따로 저장할지 or PostDetail 에 포함 시킬지
- `MyPostList` : date 기준으로 최신순
- `MyPostMap` : Location 기준으로 선택 => 해당 Location 내의 Post 중에서 date 기준으로 최신순
- `StarredList` : createdAt 기준으로 최신순
- `StarredMap` : Location 기준으로 선택 => 해당 Location 내의 Post 중에서 createdAt 기준으로 최신순
- 우선은 전체 데이터 다 불러오도록 => 이후에 filter 조건 걸어서 데이터 나눠서 가져올 수 있도록한다

## Model 형식
```swift
class PostOverview {
  var id:String
  var image: UIImage
  var date: Date 
  var createdAt: Date 
  var coordinate: CLLocation
  var likes: Int
  var comments: Int
  var writer: String
  var isPublic: Bool
}

class PostDetail {
  var id:String
  var images: [UIImage]
  var date: Date 
  var createdAt: Date 
  var updatedAt: Date
  var location: Location
  var likes: Int
  var likeUsers: [String]
  var comments: Int
  var writer: String
  var isPublic: Bool
}

class Location{
  var name: String
  var address: String
  var postalCode: String
  var country: String
  var coordinate: CLLocation
}

class Comment{
  var id: String
  var text: String
  var writer: String
  var createdAt: Date
  var updatedAt: Date
  var parent: String // 대댓글을 체크하기 위함 (이렇게 하는게 맞을까....)
}
```