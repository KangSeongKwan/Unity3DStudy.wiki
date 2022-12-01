# Navigation Mesh
- 게임 월드를 저장하고 경로 탐색을 제공
![image](https://user-images.githubusercontent.com/99636945/204985125-afa529b5-d117-482c-93a5-c9d0ed637a20.png)

# Navigation View
### Agents
![image](https://user-images.githubusercontent.com/99636945/204985674-63d73cd0-867b-4b7a-9885-e0ae2c66944c.png)
### Areas
![image](https://user-images.githubusercontent.com/99636945/204985798-58073e6c-4242-42de-9a96-2572f080f9f7.png)
### Bake
![image](https://user-images.githubusercontent.com/99636945/204985857-e40d56c7-d6ec-4a2b-b8d2-43b8885f160c.png)
### Object
![image](https://user-images.githubusercontent.com/99636945/204985989-0474c5ee-e51b-4e52-84b4-202dd35c3170.png)

# 게임 오브젝트의 Navigation Static 설정 방법
![image](https://user-images.githubusercontent.com/99636945/204986142-b0bf184f-e1d2-4692-b03a-45fefc7faed6.png)

# Bake 사용
![image](https://user-images.githubusercontent.com/99636945/204986619-b10d5066-f821-4a21-b269-c40c5bd8f4e1.png)
### Bake 후 확인사항
![image](https://user-images.githubusercontent.com/99636945/204986776-d4155aa9-c6de-4db0-b1a6-74afe21b131f.png)
![image](https://user-images.githubusercontent.com/99636945/204986748-5abe1510-ce16-438c-99f0-85798c3d9f88.png)

# NavMeshAgent
- Navigation Mesh 데이터 기반으로 캐릭터의 이동을 구현할때 필요
- Player 오브젝트에 할당하면 된다.
![image](https://user-images.githubusercontent.com/99636945/204987503-8faa7228-3b4f-4b3f-9a47-1040e87a4634.png)
- 스크립트에서는 UnityEngine.AI를 using으로 포함해야 한다.
### SetDestination
![image](https://user-images.githubusercontent.com/99636945/204989189-fc473622-a2f8-4a3f-9dd1-6899cf03cea3.png)
![image](https://user-images.githubusercontent.com/99636945/204989782-296e3574-4100-419a-98bd-4b33ea378ba4.png)
### ResetPath
![image](https://user-images.githubusercontent.com/99636945/204989617-5bdb2400-0918-4609-acd6-a1cc9b3f36ca.png)
### 참고(Distance 메소드(Vector3))
![image](https://user-images.githubusercontent.com/99636945/204989709-289a3f76-ae18-418e-b287-8ca625e774b7.png)

# RayCast
![image](https://user-images.githubusercontent.com/99636945/204990023-0cc13d96-b7e3-4667-84ba-71f5997dfce1.png)

# Off Mesh Link
![image](https://user-images.githubusercontent.com/99636945/204992158-4a88897e-82c5-41e6-991d-44893d3d0221.png)
### 설정 방법
![image](https://user-images.githubusercontent.com/99636945/204992353-d601deb6-93b3-4724-992a-d8ba45c9b6c3.png)
![image](https://user-images.githubusercontent.com/99636945/204992783-ee1b01d3-7466-40eb-b1e1-686c8e27f851.png)
![image](https://user-images.githubusercontent.com/99636945/204993221-a6def76e-d3eb-4118-ad9c-ba8e27afcb89.png)

### 장단점
![image](https://user-images.githubusercontent.com/99636945/204992608-084fe636-24bc-44b2-8527-47fbd8edbd2e.png)

### Navigation Area에 등록된 구역설정
![image](https://user-images.githubusercontent.com/99636945/204994281-5b80beaa-5917-4c45-93cf-2a7cf37e142b.png)
![image](https://user-images.githubusercontent.com/99636945/204994333-514facf8-a4f4-412b-9a8a-ee6160c0168a.png)
![image](https://user-images.githubusercontent.com/99636945/204994641-346b435f-2667-4fc7-a483-7a5a8a42637a.png)
![image](https://user-images.githubusercontent.com/99636945/204998858-114fbd75-34b7-44a7-bd4b-f8f4b88d4e3e.png)

# 포물선 운동의 원리
![image](https://user-images.githubusercontent.com/99636945/205004381-c8280c87-c119-4cd1-ad90-b79de3c2bec2.png)

# NavMeshObstacle
![image](https://user-images.githubusercontent.com/99636945/205012389-e044be53-2630-4c7e-95ef-dc2652db501e.png)
![image](https://user-images.githubusercontent.com/99636945/205014062-8b316aec-d2f4-4bce-9da4-2a8d494252e3.png)
![image](https://user-images.githubusercontent.com/99636945/205014517-eeda47bb-f3c1-4b94-a30e-205f86c1393d.png)

# CameraController LateUpdate 구조
![image](https://user-images.githubusercontent.com/99636945/205017724-e95fb165-ce7f-4ff7-9840-eab1d31c7cf5.png)
