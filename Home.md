# Base URI: [http://13.124.61.0:3000](http://13.124.61.0:3000)
>개발자: 박상수, 김기문

## 홈

**[로그인](https://github.com/nneaning/meaning_Server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8)**

```
|__ 입력값 확인
|__ 비밀번호 불일치 확인 
|__ 토큰 생성
```

**[회원가입](https://github.com/nneaning/meaning_Server/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)**

```
|__ 입력값 확인
|__ 중복된 이메일 확인
```

**[토큰 재발급](https://github.com/nneaning/meaning_Server/wiki/%ED%86%A0%ED%81%B0-%EC%9E%AC%EB%B0%9C%EA%B8%89)**

```
|__ 헤더 토큰값 확인
|__ 토큰 만료 확인
|__ 토큰 유효성 확인
```


<br>

## 사용자

**[온보드](https://github.com/nneaning/meaning_Server/wiki/%EC%98%A8%EB%B3%B4%EB%93%9C)**

```
|__ 헤더 토큰 유무 확인
|__ 닉네임 중복 확인
```

**[마이페이지](https://github.com/nneaning/meaning_Server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80)**

```
|__ 헤더 토큰 유무 확인
```

**[타임스탬프 작성](https://github.com/nneaning/meaning_Server/wiki/%ED%83%80%EC%9E%84%EC%8A%A4%ED%83%AC%ED%94%84-%EC%9E%91%EC%84%B1)**

```
|__ 헤더 토큰 유무 확인
|__ 입력값 확인
```

**[타임스탬프 상세보기](https://github.com/nneaning/meaning_Server/wiki/%ED%83%80%EC%9E%84%EC%8A%A4%ED%83%AC%ED%94%84-%EC%83%81%EC%84%B8%EB%B3%B4%EA%B8%B0)**

```
|__ 헤더 토큰 유무 확인
|__ 필요한 파라미터가 없는 경우
```

**[오늘 하루 다짐](https://github.com/nneaning/meaning_Server/wiki/%EC%98%A4%EB%8A%98-%ED%95%98%EB%A3%A8-%EB%8B%A4%EC%A7%90-%EB%AC%B8%EA%B5%AC-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)**

```
|__ 헤더 토큰 유무 확인
```

**[자기 회고 및 일기 작성](https://github.com/nneaning/meaning_Server/wiki/%EC%9E%90%EA%B8%B0-%ED%9A%8C%EA%B3%A0-%EB%B0%8F-%EC%9D%BC%EA%B8%B0-%EC%9E%91%EC%84%B1)**

```
|__ 헤더 토큰 유무 확인
|__ 필요한 파라미터가 없는 경우
```

**[짧은 독서 작성](https://github.com/nneaning/meaning_Server/wiki/%EC%A7%A7%EC%9D%80-%EB%8F%85%EC%84%9C-%EC%9E%91%EC%84%B1)**

```
|__ 헤더 토큰 유무 확인
|__ 필요한 파라미터가 없는 경우
```

**[캘린더](https://github.com/nneaning/meaning_Server/wiki/%EC%BA%98%EB%A6%B0%EB%8D%94)**

```
|__ 헤더 토큰 유무 확인
```

<br>

## 그룹

**[가입 그룹 조회](https://github.com/nneaning/meaning_Server/wiki/%EA%B0%80%EC%9E%85-%EA%B7%B8%EB%A3%B9-%EC%A1%B0%ED%9A%8C)**
```
|__ 헤더 토큰 유무 확인
```

**[그룹 리스트](https://github.com/nneaning/meaning_Server/wiki/%EA%B7%B8%EB%A3%B9-%EB%A6%AC%EC%8A%A4%ED%8A%B8)**

```
|__ 헤더 토큰 유무 확인
```

**[그룹 상세보기](https://github.com/nneaning/meaning_Server/wiki/%EA%B7%B8%EB%A3%B9-%EC%83%81%EC%84%B8%EB%B3%B4%EA%B8%B0)**

```
|__ 헤더 토큰 유무 확인
|__ 파라미터 확인
```

**[그룹 참가 신청](https://github.com/nneaning/meaning_Server/wiki/%EA%B7%B8%EB%A3%B9-%EC%B0%B8%EA%B0%80-%EC%8B%A0%EC%B2%AD)**

```
|__ 헤더 토큰 유무 확인
|__ 파라미터 확인
|__ 그룹 가입 여부 확인
```

**[그룹 생성](https://github.com/nneaning/meaning_Server/wiki/%EA%B7%B8%EB%A3%B9-%EC%83%9D%EC%84%B1)**

```
|__ 헤더 토큰 유무 확인
|__ 파라미터 확인
|__ 이름 중복
```

**[그룹 내부 피드](https://github.com/nneaning/meaning_Server/wiki/%EA%B7%B8%EB%A3%B9-%EB%82%B4%EB%B6%80-%ED%94%BC%EB%93%9C)**

```
|__ 헤더 토큰 유무 확인
|__ 그룹이 존재하지 않는 경우
```


**[그룹 설정](https://github.com/nneaning/meaning_Server/wiki/%EA%B7%B8%EB%A3%B9-%EC%84%A4%EC%A0%95)**

```
|__ 헤더 토큰 유무 확인
|__ 그룹이 존재하지 않는 경우
```

<br>


## 개발, 운영 및 관리

**[오늘 하루 다짐 문구 업로드](https://github.com/nneaning/meaning_Server/wiki/%EC%98%A4%EB%8A%98-%ED%95%98%EB%A3%A8-%EB%8B%A4%EC%A7%90-%EC%9E%91%EC%84%B1)**

```
|__ 유효한 날짜 포멧 입력 확인 
|__ 같은 날 보여줄 문구 중복 확인
|__ 문구 중복 확인
```

**[그룹 이미지 등록](https://github.com/nneaning/meaning_Server/wiki/%EA%B7%B8%EB%A3%B9-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%93%B1%EB%A1%9D)**

```
|__ 헤더 토큰 유무 확인
|__ 파라미터 확인
|__ 이미지 이름 중복
```

**[온보드 삭제](https://github.com/nneaning/meaning_Server/wiki/%EC%98%A8%EB%B3%B4%EB%93%9C-%EC%82%AD%EC%A0%9C)**

```
|__ 파라미터 확인
|__ 유저 확인
```