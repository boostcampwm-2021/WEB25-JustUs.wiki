![](https://user-images.githubusercontent.com/34854154/139679414-a1dedba7-74b0-46db-acdf-524c07cf30b4.png)
# ERD 수정 내역
## 2021.11.01
- post_title: (기존)10자 -> (수정 후)50자로 수정
- 삭제는 다 논리 삭제 하기로 해서 언제 activate되었는지 확인하기 위해 (activated_at) 추가
- POST테이블의 contents는 255자로 부족할 수 있으니 TEXT 타입으로 수정
- FK에 존재하는 auto_increment 설명 삭제
- updated_at이 초기에는 비워져있기 때문에 (기존)NOT NULL -> (수정 후)NULL로 변경
- activate 컬럼 default 값 True로 변경
## 2021.10.31 
- pk type을 INT -> BIGINT로 수정 (row가 많아질 것을 대비) 
- 로깅용 created_at, updated_at 컬럼 추가