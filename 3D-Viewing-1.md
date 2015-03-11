#3D VIEWING 
Model Transformation + Lighting + Viewing Transformation  + Projection Transformation  

# Model Transformation
모델링된 3d객체는 물체마다 고유의 좌표(Local Coordinate)를 가지고 있다.  
만들고자 하는 월드(World Coordinate)에 그 물체를 TRS하여 배치하는 것.  

### 3D Transformation
기본 변환 : translation, rotation, scaling (이하 TRS)   
3d좌표를 4행이 1 인 4*1행렬로  
변환행렬로 4행이 <0,0,0,1>인 4*4 행렬을 사용한다.  

### 4*4를 사용하는 이유
하나의 행렬로 TRS하기 위해서   
모든 변환을 TRS로 표현하여 일관적인 변환  


