1. free air correction & free air anomaly(프리에어 보정)
g = GM/R^2
dg/dR = -2(GM/R^3) = -2g/R
g = 980626mGal
R = 6367000m
dg/dR = -0.308mGal/m
프리에어 보정 = 0.308h (mGal)
프리에어 이상 (g(FA))= 중력실측값 - 표준 중력값 + 프리에어 보정

2. bouguer correction & bouguer anomaly(부게 보정)
bouguer correction은 관측점 아래의 밀도가 균일한 판을 가정하여 판에 의한 인력을 제거하는 것이다.
delta g(B) = 2*pi*G/R^2
delta g(B) = 0.0419*rho*h

3. terrain correction (지형 보정)
지형 보정값(delta g(t)) = 실제 밀도 * 초기 지형 보정값 / 2.0

4. theoretical gravitational value (표준 중력값)
g = 978.03267714*(1+0.00193185138639(sin theta)^2)/sqrt(1-0.00669437999013(sin theta)^2)

5. 완전 부게 이상
g(B) = g(FA) - delta g(B) + delta g(T) 