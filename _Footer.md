# CharacterController
- 3차원 게임에서 사람 형태의 캐릭터 움직임과 관련된 제어를 위해 사용
- 캡슐 형태의 충돌 범위가 포함되어 있음  
![image](https://user-images.githubusercontent.com/99636945/204213355-bc35b208-1731-4bfc-8622-4285170f0768.png)
- Slope Limit : 올라갈 수 있는 경사 한계 각
- Step Offset : 설정값보다 낮은 높이의 계단(그 외 오브젝트)를 오를 수 있다.
- Center : Capsule 충돌 범위의 중심점
- Radius : Capsule 충돌 범위의 반지름(x, z)
- Height : Capsule 충돌 범위의 높이(y)  
- 중요한 것은 캐릭터 컨트롤러는 충돌 처리만 해주지, 중력에 관한 처리는 해주지 않음

# 3D Player
- Mesh Renderer를 통해 색상과 이미지를 설정해야함
![image](https://user-images.githubusercontent.com/99636945/204229922-083d0d45-0547-47b5-8ee7-485265a1c533.png)

# Script
### Movement3D script
![image](https://user-images.githubusercontent.com/99636945/204231743-3f240b5e-8d9b-4c5b-99b3-8ef45c0c48ad.png)  
- 여기서는 moveDirection의 y값에 gravitiy값을 음수로 정의하여 캐릭터가 아래로 떨어지게 구현하였고
- JumpTo 함수를 통해 jumpForce값이 양수이기 때문에 Space 입력으로 함수를 호출하여 점프를 할 수 있다.
![image](https://user-images.githubusercontent.com/99636945/204422235-6a7cc1a7-9844-4298-b0a0-df2abbb07659.png)


### PlayerController script
- GetAxisRaw에 Horizontal, Vertical 값을 넣어 키보드를 활용한 수평 수직 이동을 통제할 수 있음  
![image](https://user-images.githubusercontent.com/99636945/204232640-3e99e5c4-0ef2-41c6-9887-a30476761b43.png)  
- GetAxis에 Mouse X, Mouse Y값을 넣어 마우스를 활용한 수평 수직 이동을 통제할 수 있음  
![image](https://user-images.githubusercontent.com/99636945/204237248-99f70e6b-a05a-48d4-9044-06472d17ce27.png)  
![image](https://user-images.githubusercontent.com/99636945/204237294-41655d0b-1b83-4ae0-8463-f5469575cb5f.png)  
- 또한 점프키를 통해 y축 방향으로 캐릭터가 점프할 수 있도록 구현되었다.  
![image](https://user-images.githubusercontent.com/99636945/204422592-7713c7ac-558d-48f5-934b-3abe75942e71.png)

### CameraController script
- 3D 게임 오브젝트의 회전을 하기 위해서 Vector3를 사용하면 에러가 난다.
- 그래서 유니티에선 쿼터니온 회전을 제공한다.
- Vector3를 쿼터니온 형식으로 변환하기 위해서 Quarternion.Euler 함수를 사용하여 회전을 제어할 수 있다.
![image](https://user-images.githubusercontent.com/99636945/204420272-002cee88-8b8b-466c-99b0-5510a8cb6e3b.png)
- 쿼터니온은 x,y,z,w 4개의 축을 사용하여 Vector3 사용 시 생기는 짐벌락 현상을 방지한다.

# 짐벌락 현상
- 짐벌락 현상이란, 오브젝트가 회전하면 회전하는 오브젝트 기준으로 공간 좌표도 함께 회전하는 현상이다.
- 캐릭터가 움직일 때 마다 가로 세로 기준이 바뀌는 것을 생각하면 된다.
- 여기서 짐벌은 단일축을 중심으로 물체가 회전할 수 있도록 만들어진 구조물이다.  
![gimbal](https://user-images.githubusercontent.com/99636945/204421621-0aa9d231-c79b-4866-add3-38930210ca36.gif)
- 한 고리가 안쪽 고리의 회전에 영향을 주고 안쪽 고리는 여러 방향으로 회전하는데, 그 이유는 고리가 종속 관계를 형성하기 때문이다.
- 이때문에 의도치 않게 두 개 이상의 고리가 겹치면 한 축의 회전각이 소실되는데, 이것을 짐벌락이라고 한다.  
![gimbal_lock](https://user-images.githubusercontent.com/99636945/204421935-067b33cf-859a-44c7-9e12-0ab6ce1d3df3.gif)
- 이를 유니티에서 적용시키면 다음과 같은 짐벌락 현상이 일어난다.  
![image](https://user-images.githubusercontent.com/99636945/204422874-15fdb5ed-db0f-46ec-822f-299b6c629e67.png)

# Jump의 원리
![image](https://user-images.githubusercontent.com/99636945/204234040-eb771253-dd07-4502-8d35-1427604bd8ac.png)


