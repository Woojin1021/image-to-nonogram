# 네모로직 퍼즐 생성기

[네모로직(노노그램)](https://ko.wikipedia.org/wiki/%EB%85%B8%EB%85%B8%EA%B7%B8%EB%9E%A8)은 쓰인 숫자를 통해 칸을 색칠해 가며 그림을 완성하는 퍼즐입니다. 예를 들어, 4가 적혀 있으면 그 행이나 열에서 연속한 4칸이 색칠된다는 것을 의미합니다. 
3 7 이 적혀 있으면 3칸이 연속으로 색칠되고, 최소 한 칸의 공백이 있고 나서 7칸이 연속으로 색칠된다는 것을 의미합니다.
<br><br><br><br>


## 기능
YOLOv8-seg를 통해 이미지에서 객체에 해당하는 영역만을 분리해 낸 후 격자로 변환합니다. 각 행/열별로 색칠되어야 할 칸 수를 표기하여 퍼즐과 그 답안을 생성합니다. 
<br><br><br><br>



## 예시 스크린샷

<img width="548" height="427" alt="original" src="https://github.com/user-attachments/assets/78278957-1acf-46ec-92f4-406e9d8cf7a6" />


<img width="369" height="427" alt="selected" src="https://github.com/user-attachments/assets/f62a090b-5de7-4644-be30-d059360ccd2d" />



<img width="297" height="350" alt="preview" src="https://github.com/user-attachments/assets/6ee668fb-8553-48ef-89a6-607f9f28ea89" />
<img width="826" height="894" alt="puzzle" src="https://github.com/user-attachments/assets/f230202d-b988-4b54-93fa-7b8909dc9818" />

<img width="826" height="894" alt="solution" src="https://github.com/user-attachments/assets/ec2f21c0-4413-447d-8ef7-b634be23b539" />




## 라이센스
 
- 모델: [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) (AGPL-3.0).
