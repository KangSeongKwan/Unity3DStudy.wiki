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
### PlayerController script
- GetAxisRaw에 Horizontal, Vertical 값을 넣어 키보드를 활용한 수평 수직 이동을 통제할 수 있음
![image](https://user-images.githubusercontent.com/99636945/204232640-3e99e5c4-0ef2-41c6-9887-a30476761b43.png)
- GetAxis에 Mouse X, Mouse Y값을 넣어 마우스를 활용한 수평 수직 이동을 통제할 수 있음
![image](https://user-images.githubusercontent.com/99636945/204237248-99f70e6b-a05a-48d4-9044-06472d17ce27.png)
![image](https://user-images.githubusercontent.com/99636945/204237294-41655d0b-1b83-4ae0-8463-f5469575cb5f.png)



# Jump의 원리
![image](https://user-images.githubusercontent.com/99636945/204234040-eb771253-dd07-4502-8d35-1427604bd8ac.png)


