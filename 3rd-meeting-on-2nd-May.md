
==========================
	주석천
==========================
1. @여기서 user_data의 value는 roads/buildings/subways들을 이용해서 뽑아내야함 
 근거가 필요하고 이게 핵심. 최대한 해줘
이거 상민이 파트 value구하는 근거좀 도와줘


==========================
	정유석
==========================
<Load클래스 완성 : 5.3까지>
1. 광역.특별시의 구별로 json/ 각 도마다 도시 또는 군단위의 json파일 찾아서 data/json에 저장
2. json 파일 read해서 folium.GeoJson 하기
* 이 때 json파일이 5개라고 5줄반복할게 아니라 몇개든 한번에 동작하게 동적으로 해줘야해 

==========================
	이상민
==========================
<dataprocessing/scoring.py 클래스 완성 : 5.2까지>
1. 석천이가 구현한거 이해하기
2. main.py에서 scoring.py를 import하고 있어 Scoring 클래스안에 있는 함수를 내가 호출해서 
 roads, buildings, subways, user_data를 main으로 받을거야 이거를 구현해줘
 
 각각은 list type이고 구성은 아래처럼
  roads = [ start[coorx,coory], end[coorx,coory], width ]
  buildings = [coorx, coory, floors, address]
  subways = [coorx, coory, name of the subway]
  user_data = [coorx, coory, value]

 여기서 user_data의 value는 roads/buildings/subways들을 이용해서 뽑아내야함 
 근거가 필요하고 이게 핵심. 최대한 해줘
 

==========================
	민성재
==========================
<Data 수집 및 parser완성 : 5.3까지>
1. 데이터 찾아서 data/ 에 default_data 폴더만들어서 업로드
2. [reference] https://docs.python.org/ko/3.7/library/argparse.html#creating-a-parser
main/main.py 에서 사용자가 python main.py [arg1] [arg2] ... 입력할 것의 시나리오 구성하고 
위 레퍼런스 참조해서 parser 만들기.