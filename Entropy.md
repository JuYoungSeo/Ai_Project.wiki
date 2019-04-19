내가 가진 정보량을 최적으로 인코딩함. 

Entropy : 정보를 최적으로 인코딩하기 위해 필요한 bit의 수
-> 오늘이 무슨 요일인지 bit로 전송한다. ---> 3bit 필요 --> 2의3승이 8이니까 7개를 채울 수 있다.

만약 각각의 발생 확률이 다르다면?
-> 40개의 문자를 bit로 전송하는데, A,B,C,D가 전체의 22.5%씩 전체 90% 확률로 발생.
-> 첫번째 비트를 A,B,C,D 인지 아닌지 구분하고 -> 맞으면 추가로 4개를 구분할 2bit 만들고, 아니면 추가로 6bit 필요
-> 필요한 bit = 0.9*3+0.1*7 = 3.4 = (ABCD인가: 1bit, ABCD에 사용되는 정보량: 2bit) + (ABCD인가: 1bit, ABCD에 사용되는 정보량: 6bit)

각 Entropy는 각 label들의 확률 분포의 함수.
H(P)=H(x)=−∑P(x)logP(x)


정보 이득 : 어떤 속성을 선택함으로 인해서 데이터를 더 잘 구분하게 되는 것.
-> 만약 수능 등급을 구분하는데 체육보다 수학점수가 변별력이 더 높다고 하면, 수학 점수 속성이 정보이득이 더 높다.





출처 : Terry TaeWoong Um youtube channel, https://datascienceschool.net/view-notebook/d3ecf5cc7027441c8509c0cae7fea088/, https://www.youtube.com/watch?v=2Rd4AqmLjfU

