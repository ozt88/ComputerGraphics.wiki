# Clipping
* 2차원 잘라내기 : 가속 기법의 기본
* 수행 단계
  * Point Clipping : min < point < max
  * Line Clipping : 
    1. 선을 구성하는 점의 위상파악 ( 화면 안에 / 밖에 ) 코헨&서더랜드 알고리즘 비트연산: UP/DOWN/LEFT/RIGHT 비트가 0000이면 안에 있는 것, 선을 구성하는 점 A, B에 대하여
      * ALL 0000 : Visible
      * A & B != 0000 : CLIP
      * A != 0000 , B == 0000 or vice versa : SEGMENT
      * A & B == 0000 : SEGMENT      
    2. 밖에 있다면 화면을 만드는 외곽선과 선의 교점으로 다시 선분을 만든다. 리앙 바트리 알고리즘
      * parametric 기법 두 점에대한 비율을 구할 수 있다. (ex : 0.3, 0.8)
      * 

# Viewport Transformation
* Viewing Transformation과 유사

# 가속 기법