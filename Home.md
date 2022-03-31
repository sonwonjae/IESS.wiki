# IESS(Interview Experience Sharing Service)

> 면접 경험 공유 서비스

## 시안

https://www.figma.com/file/Z8VBGAFJZEAHsmgBqGtW3R/IESS?node-id=0%3A1

## 데이터 구조

### Questions

> 공유되고 있는 모든 면접 질문들

```ts
interface Question {
  id: string;
  title: string;
  like: number;
  write_by: string;
}

type Questions = Question[];
```

### Interviews

> User 개개인이 갖는 면접 리스트(면접 테스트와 면접 노트 포함)

```ts
interface InterviewTestQuestion {
  id: string;
  title: string;
  answer: string;
  IsPrivate: boolean;
}
interface InterviewNoteQuestion extends InterviewTestQuestion {
  group: string;
}

type InterviewTest = InterviewTestQuestion[];
type InterviewNote = InterviewNoteQuestion[];

interface Interview {
  id: string;
  title: string;
  test: InterviewTest;
  note: InterviewNote;
}
type Interviews = Interview[];
```

### Users

> 유저 데이터

```ts
interface User {
  id: string;
  name: string;
  image: string;
  interviews: Interviews;
  like_questions: {
    [parse_question: string]: boolean;
  };
}

type Users = User[];
```