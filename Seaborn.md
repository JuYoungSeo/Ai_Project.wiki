* Seaborn : statistical Data Visualization ( 통계를 기반으로 한 시각화 )

* 사전지식
> PDF(확률 밀도 함수) : 값들이 어떻게 분포되어 있는지 알려주는 것. 확률을 알고 싶으면 그에 해당하는 면적을 계산함.

> KDE(kernel Density Estimation) : 데이터를 아무리 모아도 무한개가 될 수 없기 때문에 선이 굴곡져 있을 수 밖에 없다. 그렇기 때문에 어느정도 추측해서 분포에 가까워 지도록 그릴 수 있게 해준다.

~~~
Seaborn.kdeplot(dataframe, bw=?) # bw를 얼만큼 주냐에 따라 부드러워지는 정도를 의미, dataframe은 그리려하는 데이터 프레임
~~~