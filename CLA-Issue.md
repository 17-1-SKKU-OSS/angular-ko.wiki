## CLA(Contributor License Agreements) Issue

---

### Contributor License Agreements(기여자 라이센스 계약)

Google 직원이 아닌 다른 사람이 Google opensource project에 patch를 제출하려면 CLA에 서명해야 합니다.
이는 Google이 기여 받은 외부 contributor의 코드를 사용하는데 필요한 법적 권리를 부여받음과 동시에 외부 contributor는 제출된 코드에 대한 소유권을 유지할 수 있도록 하기 위함입니다.

---

### 서명 방법

서명은 다음 [CLA developer site](https://cla.developers.google.com)를 통해 진행 할 수 있습니다.
위 사항을 진행하지 않고 Google opensource project에 pull request를 진행하는 경우 CLA 서명을 하지 않았다는 google bot의 에러 메시지를 확인할 수 있습니다. CLA 서명 없이 contributor가 누구인지 확인 되면 commit을 수락하는 경우도 있지만 되도록 서명을 먼저 진행하는 편이 좋습니다.

---

### 주의 사항

서명을 하더라도 진행이 안되는 경우가 있습니다. 자신이 기여한 코드의 commit Email 정보와 CLA 서명 Email이 불일치하는 경우 인증이 제대로 진행되지 않습니다. git을 통해 해당 커밋으로 가서 변경하거나 [다음](https://help.github.com/articles/changing-author-info/)과 같이 스크립트를 통해 author 정보를 바꿔야 합니다.