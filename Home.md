<h2><a href="https://github.com/dknife/dknife.github.io/wiki">강영민 홈페이지로 돌아가기</a></h2>

### 2019-1학기 동명대학교 게임공학과

### 물리기반 모델링 수업

수업의 목표: 물리 모델을 이용한 사실적 동작 생성 기법에 대해 이해한다.

[[성적확인|201901PBM성적확인]]

### 숙제

숙제 1. 실습 1-5를 개선하여 100 개의 객체가 폭발하듯이 흩어지는 애니메이션을 만들어 보라.

숙제 2. 실습 5의 2차원 강체 시뮬레이션에 선운동 항력과 회전운동 항력을 추가하여 자연스럽게 개선하라.

숙제 3. 실습 7-4을 개선하여 구슬이 사라지지 않도록 막는 벽을 사방에 설치하라.

숙제 4. 실습 8-5을 개선하여 포켓볼 당구대 위에 삼각형으로 놓여있는 당구공 10개를 하나의 공이 가서 때리도록 만들라.

### 강의 노트


[강의 0 - 물리기반 모델링의 소개](https://github.com/dknife/PBM2019/raw/master/LecGP01_basics.pdf)

[강의 1 - 애니메이션과 시간](https://github.com/dknife/PBM2019/raw/master/%EA%B0%95%EC%9D%981%20%EC%8B%9C%EA%B0%84%EA%B3%BC%20Kinematics%EC%9D%98%20%EC%9D%B4%ED%95%B4/%EA%B0%95%EC%9D%98%201.pptx)

[강의 2 - 운동학적 동작 생성](https://github.com/dknife/PBM2019/raw/master/%EA%B0%95%EC%9D%982%20Dynamics%20%EA%B8%B0%EB%B3%B8/%EA%B0%95%EC%9D%98%202.pptx)

[강의 3 - 역학을 이용한 동작 생성](https://github.com/dknife/PBM2019/raw/master/%EA%B0%95%EC%9D%983%20Dynamics%202/Lec3_GP_Dynamics.pdf)

[강의 4 - 강체의 운동](https://github.com/dknife/PBM2019/raw/master/%EA%B0%95%EC%9D%984%20%EA%B0%95%EC%B2%B4%EC%9A%B4%EB%8F%99/Lec4_GP_RigidBody.pdf)

[강의 5 - 충돌의 처리](https://github.com/dknife/PBM2019/raw/master/%EA%B0%95%EC%9D%985%20%EC%B6%A9%EB%8F%8C%EC%B2%98%EB%A6%AC/Lec5_GP_Collision.pdf)

[강의 6 - 스프링 댐퍼](https://github.com/dknife/PBM2019/raw/master/%EA%B0%95%EC%9D%986%20%EC%8A%A4%ED%94%84%EB%A7%81%EB%8C%90%ED%8D%BC/Lec6_GP_Springs.pdf)

[강의 7 - PyBullet](https://github.com/dknife/PBM2019/blob/master/pyBulletAndML.pptx)
#### 실습 환경

[Python](https://www.python.org/downloads/) download and install

[PyCharm IDE](https://www.jetbrains.com/pycharm/download/#section=windows) download and install

[pyOpenGL] py -m pip install pyOpenGL

* PyCharm에서 패키지 인스톨이 안되는 경우
1. 내가 현재 바른 interpreter를 사용하는지 확인
2. PIP 버전이 낮아서 설치가 안되는 경우 존재
  > C:\ py -m pip install pyOpeGL 과 같이 명령어로 설치하면 설치 됨
  > C:\ py -m pip install --upgrade pip 로 pip를 최신 버전으로 업그레이드 가능

### GLUT : MS Windows용 freeglut 라이브러리: 

[32비트 버전 다운로드](https://github.com/dknife/201502_Graphics/raw/master/Resources/freeglut3.0_32.zip)

[64비트 버전 다운로드](https://github.com/dknife/201502_Graphics/raw/master/Resources/freeglut3.0_64.zip)

32 bit dll (freeglut.dll) >> C:\Windows\SysWoW64

64 bit dll (freeglut.dll) >> C:\Windows\System32

### 2019 실습 

### 실습 13

[[실습 13-1 - PyBullet 충돌 형태와 시각 형태를 이용한 물체 생성|2019pbm1301]]

[[실습 13-2 - 정적 객체|2019pbm1302]]

[[실습 13-3 - 힘 가하기|2019pbm1303]]


### 실습 12

[[실습 12-1 - PyBullet 시작|2019pbm1201]]

[[실습 12-2 - PyBullet 연습 2|2019pbm1202]]

### 실습 11

[[실습 11-1 - 법선을 계산하여 천 그리기|2019pbm1101]]

[[수시고사 답안 - 바람에 휘날리는 천|2019pbm1102]]

### 실습 10

[[실습 10-1 - 다수의 질량을 자동 생성|2019pbm1001]]

[[실습 10-2 - 대각선 스프링의 추가|2019pbm1002]]

[[실습 10-3 - 간단한 바람 모델의 추가|2019pbm1003]]

### 실습 9

[[실습 9-1 - 연결될 두 질량|2019pbm0901]]

[[실습 9-2 - 연결될 두 질량의 운동|2019pbm0902]]

[[실습 9-3 - 연결될 두 질량의 운동 - 스프링 힘과 댐핑 구현|2019pbm0903]]

[[실습 9-4 - 여러 개의 질점 운동 - 스프링 연결 전|2019pbm0904]]

[[실습 9-4 - 여러 개의 질점 운동 - 스프링 연결 완성|2019pbm0905]]

### 실습 8

[[실습 8-1 - 정면 충돌|2019pbm0801]]

[[실습 8-2 - 빗겨 맞는 충돌 (이상한 동작)|2019pbm0802]]

[[실습 8-3 - 빗겨 맞는 충돌 완성|2019pbm0803]]

[[실습 8-4 - 여러 개 입자의 충돌|2019pbm0804]]

[[실습 8-5 - 비탄성 충돌을 위한 충격량 계산|2019pbm0805]]


### 실습 7

[[실습 7-1 - 충돌 준비|2019pbm0701]]

[[실습 7-2 - 탄성계수로 조절되는 바닥충돌|2019pbm0702]]

[[실습 7-3 - 움직이지 않는 구와 충돌하는 입자들|2019pbm0703]]

[[실습 7-4 - 움직이는 두 입자의 충돌 감지|2019pbm0704]]

[[실습 7-5 - 움직이는 두 입자의 이상한 충돌 반응|2019pbm0705]]



### 실습 6

[[실습 6-1 - 호버 크래프트|2019pbm0601]]

[[실습 6-2 - 호버 크래프트 - 선운동/회전운동에 대한 항력 적용|2019pbm0602]]

[[실습 6-3 - 호버 크래프트 - 배 위에서 관찰하여 장애물 피하기|2019pbm0603]]

### 실습 5

[[엔진에서 수정된 코드 TUGameEngine/TUGame.py|updatedEngineForRigid2d2019]]

[[실습 5-1 - 2차원 강체 시작 코드|2019pbm0501]]

[[실습 5-2 - 2차원 강체에 회전과 각속도 상태 추가|2019pbm0502]]

[[실습 5-3 - 2차원 강체에 회전과 각속도 상태 추가|2019pbm0503]]

[[실습 5-4 - 지역-전역 좌표계 변환으로 제대로 된 힘 적용|2019pbm0504]]



### 실습 4

[[실습 4-1 - 두 개의 객체가 이동함|2019pbm0401]]

[[실습 4-2 - 두 개의 객체가 인력으로 끌림|2019pbm0402]]

[[실습 4-3 - N 개의 객체가 운동하는 상태|2019pbm0403]]

[[실습 4-4 - N 개의 객체가 서로 만유인력으로 끌리는 운동|2019pbm0404]]


### 실습 3

[개선된 엔진](https://github.com/dknife/PBM2019/tree/master/ExCode/Ex03_Dinamics/TUGameEngine)
* 프로젝트 폴더에 TUGameEngine 하위 폴더를 만들어 위의 코드를 모두 복사해 넣는다.
* Pillow 패키지를 설치한다.

[[실습 3-1 - 간단한 엔진 사용|2019pbm0301]]

[[실습 3-2 - 카메라 제어 추가|2019pbm0302]]

[[실습 3-3 - 포탄에 항력 적용|2019pbm0303]]

---

[[실습 3-4 - 다양한 그리기 연습|2019pbm0304]]

[[실습 3-5 - 부력 실험 환경 구현|2019pbm0305]]

[[실습 3-6 - 물속에서 항력과 부력 작용|2019pbm0306]]

[[실습 3-7 - 물에 회전력을 추가|2019pbm0307]]

### 실습 2

[[실습 2-1 - 간단한 시뮬레이션 환경]](https://github.com/dknife/PBM2019/tree/master/ExCode/Ex02_Engine/01_SimpleEngine)

[[실습 2-2 - 움직이는 공 1|2019pbm0202]]

[[실습 2-3 - 운동학적 애니메이션 (등가속도 운동: 상수 가속을 2번 적분하여 위치 함수 유도) | 2019pbm0203]]

[[실습 2-4 - 동역학적 방식으로 움직인 공의 움직임|2019pbm0204]]

[[실습 2-5 - 동역학적 방식으로 움직인 공의 움직임 + 간단한 충돌처리|2019pbm0205]]

### 실습 1

[[실습 1-1 - 기본 그리기|2019pbm0101]]

[[실습 1-2 - 그리기 개선|2019pbm0102]]

[[실습 1-3 - timer|2019pbm0103]]

[[실습 1-4 - 시간을 이용한 공의 속도 제어|2019pbm0104]]

[[실습 1-5 - 운동학적 방식으로 움직인 공의 움직임|2019pbm0105]]



--------------------