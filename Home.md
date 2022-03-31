# IESS(Interview Experience Sharing Service)

> 면접 경험 공유 서비스

## 기술 스택

<img alt="Next.js" src ="https://img.shields.io/badge/Next.js-000000.svg?&style=for-the-badge&logo=Next.js&logoColor=white"/>
<img alt="React" src ="https://img.shields.io/badge/React-61DAFB.svg?&style=for-the-badge&logo=React&logoColor=white"/>
<img alt="Redux" src ="https://img.shields.io/badge/Redux-764ABC.svg?&style=for-the-badge&logo=Redux&logoColor=white"/>
<img alt="Storybook" src ="https://img.shields.io/badge/Storybook-FF4785.svg?&style=for-the-badge&logo=StoryBook&logoColor=white"/>
<img alt="TypeScript" src ="https://img.shields.io/badge/typescript-3178C6.svg?&style=for-the-badge&logo=typescript&logoColor=white"/>
<img alt="JavaScript" src ="https://img.shields.io/badge/javascript-F7DF1E.svg?&style=for-the-badge&logo=javascript&logoColor=black"/>
<img alt="Html5" src ="https://img.shields.io/badge/html5-E34F26.svg?&style=for-the-badge&logo=html5&logoColor=black"/>
<img alt="styledComponents" src ="https://img.shields.io/badge/styledComponents-DB7093.svg?&style=for-the-badge&logo=styledComponents&logoColor=white"/>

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