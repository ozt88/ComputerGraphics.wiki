#3D VIEWING 
Model Transformation + Lighting + Viewing Transformation  + Projection Transformation  

# Model Transformation
모델링된 3d객체는 물체마다 고유의 좌표(Local Coordinate)를 가지고 있다.  
만들고자 하는 월드(World Coordinate)에 그 물체를 3차원 변환하여 배치하는 것.  

### 3차원 변환
기본 변환 : translation, rotation, scaling (이하 TRS)   
3d좌표를 4행이 1 인 4*1행렬로  
변환행렬로 4행이 <0,0,0,1>인 4*4 행렬을 사용한다.  

### 4*4를 사용하는 이유
하나의 행렬로 TRS하기 위해서   
모든 변환을 TRS로 표현하여 일관적인 변환  

#Viewing Transformation
정의된 시점에 맞게 좌표계를 변환한다.  
일반적으로 시점 정의는 Model Transformation하는 즈음에 처리하는 듯 하다.  

### 시점 정의(중요)
1. Eye Position(눈의 위치, 초점) 설정
2. Look at Point(바라보는 점) 설정
3. Look at Point - Eye Position = View Vector
4. Up Direction(Vector) 설정 : 카메라의 수직 위를 가리키는 벡터  
5. Up Direction, View Vector 외적하여 나오는 벡터와 Up Vector로 View Plain 설정
6. Eye Position의 위치를 중심으로 View Plain 이동

### 시점에 맞게 World Coordinate 변환
시점이 정의되고 나면, World Coordinate의 원점(기저벡터)를 시점으로 변환하는 단계.   

1. 시점의 위치(cop)를 World Coordinate의 원점으로 이동시킨다.   
2. 일반적으로 시야의 축(시선)을 -z축(왼손계의 경우)으로 변환한다.   

위 단계를 거쳐 변환된 좌표계가 Viewing Coordinate이다.  
이것은 Projection Transformation의 계산을 간단히 하기위해 필요한 좌표계이다.  
따라서 Viewing Transformation도 Projection에 포함시키는 책도 많이 있다.  

# Lighting
빛과 물체의 반응을 계산
 
### cf. Shading
쉐이딩 : 씬을 구성하는 여러 요소들로부터 실제 화면에 출력되는 각 픽셀의 색을 결정한다.   
쉐이딩은 Scan Conversion에서 처리한다.

### Illumination Model
어떻게 빛이 물체와 상호작용하는지를 출력하는 것
* Global Illumination Model  
빛, 물체, 연관된 물체들의 모든 상관관계 포함하여 계산하는 모델  
ex : 주변색 처리

* Local Illumination Model  
빛, 물체, 시점간의 연관만 고려하여 계산하는 모델  
연산속도가 빨라서, 실시간 렌더링 가능 but 그림자도 없다.  

* Light Intensity Function   
Local Illumination Model에서 한 정점의 색을 구하는 함수   
  0. 용어   
벡터들 : N(노멀 벡터), L(빛의 입사 벡터), R(빛의 반사 벡터), V (View Vector)  
기타 : K(상수), I(빛의 세기, 색상)  
  1. Ambient   
주변 색을 해당 정점에 넣는 것(Global Model의 처리를 야매로)  
K * C(주변 색을 대충 처리해서 때려박은 값)  
  2. Diffuse  
해당 정점이 받는 빛의 양에 따라 처리  
(N*L) * K * I  
입사 벡터가 정점의 노멀벡터와 같으면 해당 정점은 빛을 온전히 받는다.  
만약 두 벡터가 이루는 각이 90도 이면 해당 정점은 빛을 받을 수 없다.  
  3. Specular   
반사광을 표현    
(V*R)^n * K * I    
반사 벡터가 뷰 벡터와 일치할 수록 하이라이트가 강함.    
cos은 지수승 할 수록 그래프가 날카로워 지니까,     
n을 조절하여 반사광의 범위를 조절할 수 있음    
  4. 계산 방법  
상수 K는 물체의 재질에 따라 결정된다.   
RGB값에 대해서 하나씩 ambient, diffuse, specular를 계산한다.    
상수 K는 RGB/계산단계 에 따라 다를 수 있다.    
결과적으로 모든 계산 결과를 합산한 것이 최종적인 정점의 색이 된다.  


