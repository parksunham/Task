# 오픈소스 프로젝트 실행 실습 과제

## 실습 경로 이동 및 condastudy2 폴더 생성 및 condastudy2 폴더 이동
<img width="462" height="153" alt="image" src="https://github.com/user-attachments/assets/5afaafb5-6cd2-4992-81fe-4eddd2dc265c" />

실습 경로 이동을 위해 'cd C: 해당 주소'를 하고 폴더 생성 및 폴더 이동을 위해 'mkdir 폴더'와 'cd 폴더'를 한다.

## 1. 새로운 이름의 가상환경을 생성
<img width="464" height="314" alt="image" src="https://github.com/user-attachments/assets/b89d23ec-6d71-4dfa-bf9d-995e968b36a8" />
<img width="483" height="366" alt="image" src="https://github.com/user-attachments/assets/f12b1d1c-e553-4840-bf11-a6c3e4f8c097" />
<img width="727" height="253" alt="image" src="https://github.com/user-attachments/assets/12b99b32-06ca-4095-b97a-7f800205fe82" />

가상환경 생성을 위해 'conda create -n timm3 python=3.12'를 한다.

<img width="1155" height="104" alt="image" src="https://github.com/user-attachments/assets/2b1e059e-7c3a-46fb-8693-c6ab4e5378a0" />

가상환경 활성화를 위해서 'conda activate timm3'를 한다.

## 2. 오픈소스 주소에서 clone 부터 수행
<img width="647" height="329" alt="image" src="https://github.com/user-attachments/assets/34a93126-2acf-4848-b6c5-de749978ceda" />
<img width="1062" height="175" alt="image" src="https://github.com/user-attachments/assets/819167f5-e9cd-42be-8049-3ff2eb8b1795" />

오픈소스 프로젝트를 로컬 환경으로 복제하기 위해 pytorch-image-models에 대한 주소를 anaconda prompt에 'git clone 오픈소스 주소'를 한다.

## 3. 프로젝트 실행에 필요한 패키지들을 설치
<img width="715" height="334" alt="image" src="https://github.com/user-attachments/assets/4eb492fc-0c61-4b9c-b566-e8a3acc2ae92" />
<img width="671" height="337" alt="image" src="https://github.com/user-attachments/assets/44f35719-89ad-4676-93aa-6d3b780a6df5" />
<img width="648" height="290" alt="image" src="https://github.com/user-attachments/assets/44a3f68f-5cc1-4aed-ae62-d4eff089b136" />
<img width="1064" height="69" alt="image" src="https://github.com/user-attachments/assets/16256904-c782-49ad-a0a7-c4bfa87757db" />

프로젝트 경로로 먼저 이동하기 위해서 'cd pytorch-image-models'를 입력한뒤, 프로젝트 실행에 필요한 패키지 설치를 위해 'pip install -r requirements.txt'를 한다.

<img width="1021" height="170" alt="image" src="https://github.com/user-attachments/assets/e51e54f6-8e1c-4c01-81d0-5ff28c265c33" />

pandas 패키지가 설치가 안되어 오류가 뜨므로 부족한 패키지를 추가 설치하기 위해 'pip install pandas'를 한다.

## 4. 새로운 이미지 5개 분류
<img width="616" height="170" alt="image" src="https://github.com/user-attachments/assets/a0a7d8b2-9a39-4471-9e3e-95998d188a97" />

새로운 이미지 5개 분류를 위해서 교수님이 제공해주신 해당 Github 주소로 가서 리스트 안에 있는 사진을 Google에 검색해서 파일을 다운로드 받는다.

<img width="505" height="234" alt="image" src="https://github.com/user-attachments/assets/383586a1-284e-42b7-8657-a46019ac7839" />

프로젝트 최상단 경로에 images 폴더를 생성한 후에 다운로드 한 이미지를 이동시킨다.

## 5. 이미지 분류 모델 설정
<img width="902" height="227" alt="image" src="https://github.com/user-attachments/assets/15faae10-e2ff-4a22-b583-476ccb369ef1" />

프로젝트 실행을 위해 이미지 분류모델을 'mobilenetv3_large_100'을 사용하고 결과를 보기 위해 'python inference.py --data-dir ./images --model mobilenetv3_large_100 --pretrained --device cpu --topk 5 --workers 0 --batch-size 1'를 한다.

## 6. 새로운 이미지 분류 결과
<img width="626" height="350" alt="image" src="https://github.com/user-attachments/assets/4a66c655-668e-4bfe-a835-6b3f481b492c" />

첫번째 이미지 결과에서는 mobilenetv3_large_100가 92% 확률로 바다뱀으로 확신한다고 보고 있으며 나머지들은 희박한 확률로 비슷한것을 나열한것을 볼 수 있다. 내가 원했던 65번 리스트의 바다뱀이 최종적으로 높은 확률로 나온것을 확인할 수 있다. 

<img width="612" height="404" alt="image" src="https://github.com/user-attachments/assets/499b80e0-12c4-464b-9f36-ceb592028c2f" />

두번째 이미지 결과에서는 mobilenetv3_large_100가 87% 확률로 지네인것이 확신한다고 보고 있으며 나머지들은 희박한 확률로 비슷한것을 나열한것을 볼 수 있다. 내가 원했던 79번 리스트의 지네가 최종적으로 높은 확률로 나온것을 확인할 수 있다. 

<img width="603" height="364" alt="image" src="https://github.com/user-attachments/assets/cd1ecb02-ee2a-461b-a5d7-6b4110b67f01" />

세번째 이미지 결과에서는 mobilenetv3_large_100가 91% 확률로 공작새인것이 확신한다고 보고 있으며 나머지들은 희박한 확률로 비슷한것을 나열한것을 볼 수 있다. 내가 원했던 84번 리스트의 공작새가 최종적으로 높은 확률로 나온것을 확인할 수 있다. 

<img width="1011" height="312" alt="image" src="https://github.com/user-attachments/assets/2bbd09d0-1a86-4b5b-9717-a805b77610b0" />

네번째 이미지 결과에서는 mobilenetv3_large_100가 71% 확률로 해파리인것이 확신한다고 보고 있으며 나머지들은 희박한 확률로 비슷한것을 나열한것을 볼 수 있다. 내가 원했던 107번 리스트의 해파리가 최종적으로 높은 확률로 나온것을 확인할 수 있다. 

<img width="631" height="475" alt="image" src="https://github.com/user-attachments/assets/a1a2cf72-d509-4f18-ad6b-03eaf80f8ad8" />

다섯번째 이미지 결과에서는 mobilenetv3_large_100가 80% 확률로 블루틱인것이 확신한다고 보고 있으며 나머지들은 희박한 확률로 비슷한것을 나열한것을 볼 수 있다. 내가 원했던 164번 리스트의 블루틱이 최종적으로 높은 확률로 나온것을 확인할 수 있다. 

## 결과 고찰
이번 과제를 수행하면서 anaconda prompt에 대한 명령어와 내가 리스트에서 고른 이미지들을 이미지 분류 모델이 높은 확률로 유추하는것이 신기하였고 재미있었다. 하지만, 과제를 수행하면서 어렸웠던 점이 있는데 그 중에서 프로젝트 실행을 위해 필요한 패키지를 설치 한뒤 맨 처음 inference 명령어를 수행했을때 오류가 떠서 당황을 했었다. 오류가 뜬 메세지를 확인해보니 'no module named : pandas'가 있었고 'pip install pandas'라는 패키지를 추가적으로 설치 하여 inference 명령어를 다시 수행했을때 원했던 결과가 나와서 내가 막힌 문제점을 해결하였다. 이를 통해 내가 놓친 부분을 오류메세지가 전달해줘서 편리하였고 더 많은 것을 anaconda prompt를 이용하여 실험해보고 싶다. 
