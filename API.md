# API
## users
#### `(get)` /users/{userId}
  * 사용자 정보를 가져옵니다.

#### `(post)` /users/{userId}
  * 사용자 정보를 추가합니다(회원가입).

#### `(put)` /users/{userId}
  * 사용자 정보를 수정합니다.

#### `(delete)` /users/{userId}
  * 사용자 정보를 삭제합니다(회원탈퇴).

### timetables
#### `(get)` /timetables/{timetableId}
  * 시간표를 가져옵니다.

#### `(post)` /timetables/{timetableId}
  * 시간표를 추가합니다.

#### `(put)` /timetables/{timetableId}
  * 시간표를 수정합니다.

#### `(delete)` /timetables/{timetableId}
  * 시간표를 삭제합니다.

### subjects
#### `(get)` /subjects/{subjectId}
  * 과목을 가져옵니다.

#### `(post)` /subjects/{subjectId}
  * 과목을 추가합니다.

#### `(put)` /subjects/{subjectId}
  * 과목을 수정합니다.

#### `(delete)` /subjects/{subjectId}
  * 과목을 삭제합니다.

### categories
#### `(get)` /categories/{categoryId}
  * 카테고리를 가져옵니다.

#### `(post)` /categories/{categoryId}
  * 카테고리를 추가합니다.

#### `(put)` /categories/{categoryId}
  * 카테고리를 수정합니다.

#### `(delete)` /categories/{categoryId}
  * 카테고리를 삭제합니다.

### paging
  * offset과 limit로 구성
  * ex) /users?offset=10&limit=10
  * default값은 offset은 0, limit는 5입니다.