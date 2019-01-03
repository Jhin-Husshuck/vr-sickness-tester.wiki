_보트를 타고 계곡을 따라 이동하는 Scene_

--------------------------
## Sickness Concept
* Low Motion Complexity: 직선 경로를 따라 움직이는 보트의 움직임 적용
* High Motion Complexity: 곡선 경로를 따라 움직이는 보트의 움직임 적용

## Texture Concept
* 강이 넓게 펼쳐진 계곡 지형
* 플레이어가 타고 있는 보트 오브젝트
----------------
## Alpha (Previous)
![Boat](https://github.com/Jhin-Husshuck/vr-sickness-tester/blob/master/assets/Boat_Alpha.png)

### _Deprecated!_
* 계곡 지형 텍스처/셰이더가 성능을 많이 요구함 (매우 낮은 프레임레이트)
* 물 텍스처/셰이더 설정을 잘못 적용하여 품질이 떨어져 보임
---------------------------
## Beta (Now)
![Boat](https://github.com/Jhin-Husshuck/vr-sickness-tester/blob/master/assets/Boat_Beta.png)
### _Difference?_
* 계곡 지형의 셰이더와 텍스처를 비용이 적은 것으로 교체
* 물 텍스처/셰이더 설정을 조정하여 품질을 향상시킴
