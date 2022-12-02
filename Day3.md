# FBX Model
- 3D 게임에서 사용되는 캐릭터, 지형 등의 모델과 애니메이션은 3DMax, 마야 등의 외부 프로그램으로 제작
- 유니티에서는 제작된 파일을 출력하고 재생하는 역할
- 이번 실습은 외부 에셋을 사용  
![image](https://user-images.githubusercontent.com/99636945/205222042-7539efb2-87ef-4ea4-9760-094b832d46b2.png)

## 모델 메뉴
- 모델 메뉴의 구성은 다음과 같다  
![image](https://user-images.githubusercontent.com/99636945/205222989-4d8e2bda-a67e-44e7-b746-3e66ab702c46.png)
![image](https://user-images.githubusercontent.com/99636945/205223025-217125bb-5ea9-4ad4-85c7-c39970c1a482.png)
![image](https://user-images.githubusercontent.com/99636945/205223063-a1000c4c-27ba-46a9-a6ea-b572340724f7.png)

## Rig 메뉴
- Rig 메뉴는 다음과 같이 구성되어있다.  
![image](https://user-images.githubusercontent.com/99636945/205223112-2d14f6b8-4c00-43c8-9eb4-ad25445481c8.png)
- Generic, Humanoid(몬스터, 플레이어 등에 사용) 선택 시 다음과 같은 추가 설정을 할 수 있다.  
![image](https://user-images.githubusercontent.com/99636945/205223265-1417d861-c7ee-4ea2-af61-1d1339dd6cd8.png)
- Optimize Game Object 체크박스 체크 시 다음과 같은 추가 설정이 등장한다.
![image](https://user-images.githubusercontent.com/99636945/205223460-1b6fb4ae-8a21-49a3-ba2d-fd00b2c27803.png)
- 최적화 설정 후 결과는 다음 예시와 같다.
![image](https://user-images.githubusercontent.com/99636945/205223557-176e640f-2d12-4246-9fce-4959f10bf8b0.png)

### Rig Animation Type : Generic
![image](https://user-images.githubusercontent.com/99636945/205223733-7c69bedc-2f0b-4ca7-91eb-7cd65f673673.png)

### Rig Animation Type : Humanoid
![image](https://user-images.githubusercontent.com/99636945/205223871-855f56cd-cccf-4569-afca-4fc80dc3553a.png)

### 아바타 설정(Mapping, Muscles & Settings)
![image](https://user-images.githubusercontent.com/99636945/205224192-4aba683c-6282-47ee-b702-b9b9ff987d40.png)
![image](https://user-images.githubusercontent.com/99636945/205224327-9fd8c2eb-9abc-463a-8973-f14d16f57120.png)

## Animation 메뉴
- 애니메이션이 없을 경우는 다음과 같다  
![image](https://user-images.githubusercontent.com/99636945/205224537-3fedbed4-977b-477a-99ea-c41e34073771.png)
- 애니메이션이 존재할 경우 추가 설정이 존재한다.  
![image](https://user-images.githubusercontent.com/99636945/205224625-439c536e-7f6e-40f9-ae16-bef937d30377.png)
![image](https://user-images.githubusercontent.com/99636945/205224680-ea2ada29-8d51-46e8-9c84-3ae596066016.png)  
![image](https://user-images.githubusercontent.com/99636945/205224721-4bda2b5f-146b-4d8e-9437-4f7662a1eb3d.png)  
- 하나의 클립 정보의 세부를 뜯어보면 다음과 같은 세부 설정을 할 수 있다.  
![image](https://user-images.githubusercontent.com/99636945/205224799-f1cac62e-6961-4a83-88fa-6b7932c1704b.png)

## Metarial 메뉴
![image](https://user-images.githubusercontent.com/99636945/205224900-410f6a20-7515-4148-a51a-4c3e23bd9abc.png)

# Mecanim Animation System
![image](https://user-images.githubusercontent.com/99636945/205225611-f9244a99-4e96-4463-8fa1-55c21a43ee37.png)

### Animator Component
![image](https://user-images.githubusercontent.com/99636945/205225816-a1c213a2-4023-438c-911a-f47675f5a89a.png)

### Animator Controller Asset
![image](https://user-images.githubusercontent.com/99636945/205225905-14556cf3-ef7e-45dd-b546-349427522978.png)

### 애니메이션 상태
![image](https://user-images.githubusercontent.com/99636945/205226004-ffa9c7d6-ebde-4679-951f-f988c1bb7fb5.png)

# Play()함수를 이용한 Animation 전환
![image](https://user-images.githubusercontent.com/99636945/205227719-e07f849d-324e-4ba0-9da7-db126e1992c0.png)

# 조건을 이용한 상태전이 애니메이션 제어
![image](https://user-images.githubusercontent.com/99636945/205228028-04e1a53f-a196-43dd-896e-b71e6f069be9.png)
### 상태 전이 목록
![image](https://user-images.githubusercontent.com/99636945/205228298-a3142753-1fae-4210-bdbe-7db49ac6228e.png)
- Conditions List에 조건을 등록하게 될 경우 Has Exit Time의 경우 보통 체크를 해제하고 사용하게 됨
### 상태 전이 시 값 설정
![image](https://user-images.githubusercontent.com/99636945/205228995-410e094b-9701-4934-a6b5-5d14def387d0.png)
### 상태 전이 사용 시 장점
![image](https://user-images.githubusercontent.com/99636945/205229203-5528325e-5637-4f0d-9657-343ae5bbe0ad.png)



