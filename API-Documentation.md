# Overview
OOTT 서비스 개발에 사용되는 API 설명서
<br>
1. 모든 데이터 교환은 **JSON** 사용
2. API URL : **http://{SERVER_ID}:{SERVER_PORT}/api**
<br><br><br>

# API Listup
<table>
<thead>
<tr>
<th>API 종류</th>
<th>API 명</th>
<th>Method</th>
<th>설명</th>
</tr>
</thead>
<tbody>

<tr>
<td rowspan="3">Users</td>
<td rowspan="3"><a href="#usersinfo">users.info</a></td>
<td>GET</td>
<td>특정 유저의 상세 정보 획득</td>
</tr>

<tr>
<td>POST</td>
<td>유저 생성</td>
</tr>

<tr>
<td>PUT</td>
<td>유저 정보 수정</td>
</tr>


<tr>
<td rowspan="6">Friends</td>
<td><a href="#friendsfind_by_userid">friends.find_by_userid</a></td>
<td>GET</td>
<td>유저 아이디로 친구 목록 획득</td>
</tr>

<tr>
<td><a href="#friendsrequest">friends.request</a></td>
<td>GET</td>
<td>친구 요청 목록 획득</td>
</tr>

<tr>
<td><a href="#friendsaccept">friends.accept</a></td>
<td>GET</td>
<td>친구 수락 대기 목록 획득</td>
</tr>

<tr>
<td rowspan="3"><a href="#friendsinfo">friends.info</a></td>
<td>GET</td>
<td>친구 검색</td>
</tr>

<tr>
<td>POST</td>
<td>친구 추가</td>
</tr>

<tr>
<td>DELETE</td>
<td>친구 삭제</td>
</tr>


<tr>
<td rowspan="3">Closet</td>
<td rowspan="3"><a href="#closetinfo">closet.info</a></td>
<td>GET</td>
<td>옷장 정보 획득</td>
</tr>

<tr>
<td>POST</td>
<td>옷장에 옷 추가</td>
</tr>

<tr>
<td>DELETE</td>
<td>옷장에 옷 삭제</td>
</tr>

</tbody>
</table>

<br><br><br>

# API Document
<br>

## Users
#### users.info

<details>
<summary>특정 유저의 상세 정보 획득</summary>


```
GET /users/user.info
```

|Request|Response|Description|
|-----|----|----|
|{<br>  &nbsp;&nbsp;&nbsp;&nbsp; userID : `string`<br>}| {<br> &nbsp;&nbsp;&nbsp;&nbsp;gender : `string`,<br> &nbsp;&nbsp;&nbsp;&nbsp;age : `int`<br>&nbsp;&nbsp;&nbsp;&nbsp;profileIMG : `string`<br>} | userID는 Kakao API에서 받은 프로필 정보 사용 |
</details>

<details>
<summary>유저 생성</summary>

```
POST /users/info
```

|Request|Response|Description|
|-----|----|----|
|{<br>   &nbsp;&nbsp;&nbsp;&nbsp;userID : `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;gender : `string`,<br> &nbsp;&nbsp;&nbsp;&nbsp;age : `int`,<br>&nbsp;&nbsp;&nbsp;&nbsp;profileIMG : `string`<br>}|  {<br>&nbsp;&nbsp;&nbsp;&nbsp;success : `boolean`<br>}|로그인 후 Mypage에서 키워드 선택 시 설정|
</details>

<details>

<summary>유저 정보 수정</summary>

```
UPDATE /users/info
```

|Request|Response|Description|
|-----|----|----|
|{<br>   &nbsp;&nbsp;&nbsp;&nbsp;userID : `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;gender : `string`,<br> &nbsp;&nbsp;&nbsp;&nbsp;age : `int`,<br>&nbsp;&nbsp;&nbsp;&nbsp;profileIMG : `string`<br>}|  {<br>&nbsp;&nbsp;&nbsp;&nbsp;success : `boolean`<br>}| userID는 수정 불가 |
</details>

<br>

## Friends
#### friends.find_by_userid

<details>

<summary>유저 아이디로 친구 목록 획득</summary>

```
GET /friends/find_by_userid
```

|Request|Response|Description|
|-----|----|----|
|{<br>&nbsp;&nbsp;&nbsp;&nbsp; userID : `string`<br>}| {<br> &nbsp;&nbsp;&nbsp;&nbsp;Friends : `json` <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FriendID : `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;profileIMG : `string`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>} | 나의 친구 목록 가져오기  |
</details>

<br>

#### friends.request
<details>

<summary>친구 요청 목록 획득</summary>

```
GET /friends/request
```

|Request|Response|Description|
|-----|----|----|
|{<br>&nbsp;&nbsp;&nbsp;&nbsp; userID : `string`<br>}| {<br> &nbsp;&nbsp;&nbsp;&nbsp;Friends : `json` <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FriendID : `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;profileIMG : `string`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>} | 친구 추가 요청한 사용자 목록 |
</details>

<br>

#### friends.accept
<details>

<summary>친구 수락 대기 목록 획득</summary>

```
GET /friends/accept
```

|Request|Response|Description|
|-----|----|----|
|{<br>&nbsp;&nbsp;&nbsp;&nbsp; userID : `string`<br>}| {<br> &nbsp;&nbsp;&nbsp;&nbsp;Friends : `json` <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FriendID : `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;profileIMG : `string`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>} | 친구 추가 요청 받은 사용자 목록  |
</details>

<br>

#### friends.info
<details>

<summary>친구 검색</summary>

```
GET /friends/info
```

|Request|Response|Description|
|-----|----|----|
|{<br>&nbsp;&nbsp;&nbsp;&nbsp; searchID : `string`<br>}| {<br> &nbsp;&nbsp;&nbsp;&nbsp;searchResult : `json` <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;userID : `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;userProfileIMG : `string`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>} | 검색 창에 ID 입력하여 사용자 검색  |
</details>

<details>

<summary>친구 추가</summary>

```
POST /friends/info
```

|Request|Response|Description|
|-----|----|----|
|{<br>&nbsp;&nbsp;&nbsp;&nbsp; requestUserID : `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp; responseUserID : `string`,<br>}| {<br>&nbsp;&nbsp;&nbsp;&nbsp;success : `boolean`<br>} |backend에서 친구 요청 or 친구 수락 대기 구분하여 로직 실행 |
</details>

<details>

<summary>친구 삭제</summary>

```
POST /friends/info
```

|Request|Response|Description|
|-----|----|----|
|{<br>&nbsp;&nbsp;&nbsp;&nbsp; requestUserID : `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp; responseUserID : `string`,<br>}| {<br>&nbsp;&nbsp;&nbsp;&nbsp;success : `boolean`<br>} | 친구 삭제 |
</details>

<br>

## Closet
#### closet.info

<details>

<summary>옷장 정보 획득</summary>

```
GET /closet/info
```

|Request|Response|Description|
|-----|----|----|
|{<br>&nbsp;&nbsp;&nbsp;&nbsp; userID : `string`<br>}| {<br> &nbsp;&nbsp;&nbsp;&nbsp;clothesName : `json` <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;clothesImgURL : `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;clothesTag : `string`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>} | 내 옷장 정보 획득  |
</details>

<details>

<summary>옷장에 옷 추가</summary>

```
POST /closet/info
```

|Request|Response|Description|
|-----|----|----|
|{<br>&nbsp;&nbsp;&nbsp;&nbsp;clothesImg : `img`<br>}|{<br>&nbsp;&nbsp;&nbsp;&nbsp;success : `boolean`<br>}  | 내 옷장에 옷 추가. 입력 받은 이미지 딥러닝 모델에 전송  |
</details>

<details>

<summary>옷장에 옷 삭제</summary>

```
DELETE /closet/info
```

|Request|Response|Description|
|-----|----|----|
|{<br> &nbsp;&nbsp;&nbsp;&nbsp;clothesName : `string`<br>}|{<br>&nbsp;&nbsp;&nbsp;&nbsp;success : `boolean`<br>}  | 옷장에 있는 옷 정보 삭제  |
</details>


