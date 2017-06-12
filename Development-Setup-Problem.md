## 한글화를 위한 Angular-ko 설치과정 중 문제점

이 페이지는 한글화 한 Angular-ko를 local에서 확인하기 위한 개발설정 과정주엥 발생한 문제를 설명합니다.

[공식 개발설정 설명](https://github.com/angular/angular-ko/blob/master/CONTRIBUTING.md)은 다음을 참고하세요.

---

### angular.io/ 디렉토리 문제

공식 개발성정의 angular.io 기본 폴더는 angular-ko폴더와 같습니다.

---

### gulp version mismatch 문제

    npm install -g harp gulp

global로 설치되는 gulp의 버젼과 npm install로 설치되는 gulp 버젼이 3.9.1 3.9.0 으로 달라집니다.

    npm install gulp@3.9.0 --save

다음 명령어를 통해 특정 gulp 버젼을 설치하면 해결됩니다.

---

### yarn version mismatch 문제

yarn의 특정 버전 사이에 설치해야 하나 아직 해결을 못하였습니다.