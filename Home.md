# GreenPlate 🍀
### Team : 404x


## 1. 프로젝트 개요 📖

### 1.1 소개

 최근 2030 시대에 '헬시 플레저(Healthy Pleasure)' 문화를 지향하는 식품이나 음료를 선택할 때 건강에 미치는 영향을 중요하게 생각하는 사람들이 늘어났다. 괴롭게 건강 관리를 하기보다, 즐겁게 건강 관리를 하자는 '헬시 플레저(Healthy Pleasure)' 문화이다.

 이런 소비자들을 타겟으로 하여 레시피를 추천해주고, 레시피 속 재료에 대한 상품 구매까지 연결된 서비스를 제공한다. 상품만 판매하는 타 쇼핑몰과 달리 맞춤 키워드 별로 레시피를 제공할 뿐 아니라 관련 재료를 한 번에 장바구니에 담을 수 있다.

 헬시 플레저 : 흔히 말하는 자기관리는 오래전부터 유행했지만 소비자들이 다이어트부터 영양소나 칼로리에 이르기까지 다방면으로 관심을 쏟게 된 건 최근 들어 나타난 현상





### 1.2 배경

![헬시플레저](https://github.com/beyond-sw-camp/be06-1st-404x-GreenPlate/assets/162585218/608a3849-66ef-4cba-b7aa-ccbbfe1ab776)
지난해 유통가를 강타한 ‘헬시레저(Healthy Pleasure)’ 소비문화가 올해도 화두로 떠오르고 있다. 제로 칼로리 음료를 비롯해 닭가슴살 가정간편식(HMR), 건면 등 건강 관리에 도움을 주는 식품들이 다양해지면서 헬시 플레저 열풍도 지속되는 양상이다.


![image_readtop_2022_636722_16582193915112577](https://github.com/beyond-sw-camp/be06-1st-404x-GreenPlate/assets/162585218/eb36b264-0b26-44ac-aecc-5ace80741c9b)
건강에 관심이 많아지고, 집에서 요리를 해먹는 홈쿡 수요가 증가하여 레시피를 찾아보거나 레시피에 맞춰 요리를 따라하는 인구가 많아졌다. 하지만 레시피를 제공하고 동시에 식재료까지 바로 구매로 연결시키는 서비스를 제공하는 사이트는 거의 없었다. 건강한 삶을 위한 나만의 식재료 추천 서비스를 제공하려 한다.


✏참고기사
"내 건강이 제일 중요하니까"…매출 3000% 넘게 늘어난 이것 

https://www.mk.co.kr/news/business/10392624 

‘헬시플레저’에 푹 빠진 MZ… CJ올리브영, 홈트레이닝 용품·건강 간식 매출 ‘쑥’ 

[*](https://cjnews.cj.net/%ED%97%AC%EC%8B%9C%ED%94%8C%EB%A0%88%EC%A0%80%EC%97%90-%ED%91%B9-%EB%B9%A0%EC%A7%84-mz-cj%EC%98%AC%EB%A6%AC%EB%B8%8C%EC%98%81-%ED%99%88%ED%8A%B8%EB%A0%88%EC%9D%B4%EB%8B%9D-%EC%9A%A9/)[https://cjnews.cj.net/헬시플레저에-푹-빠진-mz-cj올리브영-홈트레이닝-용/*](https://cjnews.cj.net/%ED%97%AC%EC%8B%9C%ED%94%8C%EB%A0%88%EC%A0%80%EC%97%90-%ED%91%B9-%EB%B9%A0%EC%A7%84-mz-cj%EC%98%AC%EB%A6%AC%EB%B8%8C%EC%98%81-%ED%99%88%ED%8A%B8%EB%A0%88%EC%9D%B4%EB%8B%9D-%EC%9A%A9/*) 

집에서 직접 요리해서 먹는 홈쿡 수요 증가에 간편 식재료 관심↑ 

https://www.kfmn.co.kr/news/articleView.html?idxno=30011





### 1.3 시나리오

+DB 구성: MasterDB - SlaveDB
+MasterDB에 문제가 발생할 경우, SlaveDB를 이용하여 MasterDB를 복구함
+이때, 에러에 자동으로 대응할 수 있도록 Web Application 서버와 DB 서버 중간에 KeepAlived를 사용함
+핫 사이트로 구성한 이유: 복구 속도의 이점보다 서버의 부하를 줄이는 것이 더 이득이라고 생각






## 2. 기술 스택 🛠

### 2.1 데이터베이스

1) 운영체제 : Linux 

2) 데이터베이스 : Maria DB