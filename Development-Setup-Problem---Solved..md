## 한글화를 위한 Angular-ko 설치과정 중 문제점

이 페이지는 한글화 한 Angular-ko를 local에서 확인하기 위한 개발설정 과정중에 발생한 문제를 설명합니다.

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

### ubuntu 16.04 에서의 설치법 정리

개발 설정(Development Setup) ( 우분투 16.04 LTS에서 동작 확인 )

1. apt-get 을 통해서 npm 을 설치하세요.

    sudo apt-get install npm

2. Angular 리포지토리를 클론하세요.

    git clone https://github.com/angular/angular.git

3. 2번에서 클론했던 동일한 폴더에 번역을 진행하는 프로젝트를 클론하세요.

    ex) git clone https://github.com/17-1-SKKU-OSS/angular-ko.git

4. angular-ko 디렉토리로 이동하세요.

    cd angular-ko

5. 필요한 라이브러리들을 설치하세요.

    npm install

6. harp 및 gulp@3.9.0을 설치하세요, 버전이 맞지 않으면 동작하지 않습니다.

    npm install -g harp gulp@3.9.0

7. node-sass를 리빌드 하세요.

    npm rebuild node-sass

8. gulp로 웹 서버를 실행시키세요.

    gulp serve-and-sync

8. 웹 브라우저로 페이지에 접근해보세요.

기본 주소 : http://localhost:3000/