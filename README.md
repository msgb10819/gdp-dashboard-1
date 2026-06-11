# 1. 도서 데이터 (도서명: 위치)
library_data = {
    "파이썬 코딩 바이블": "A구역 3번 서가",
    "이것이 자바다": "A구역 5번 서가",
    "해리포터와 마법사의 돌": "B구역 1번 서가",
    "어린왕자": "C구역 2번 서가"
}

# [명령문] 책을 검색하는 함수(명령문 집합) 정의
def find_my_book():
    # [명령문] 내장 함수인 input()으로 사용자 입력 받기
    search_title = input("찾으시는 책의 제목을 입력하세요: ")
    
    # 책을 찾았는지 확인하기 위한 기준 변수
    is_found = False
    
    # [반복문] for문을 사용하여 도서 데이터의 책 제목들을 하나씩 꺼내어 확인
    for book_name in library_data:
        
        # [조건문] 입력한 검색어가 책 제목에 포함되어 있는지 확인 (글자 일부만 맞아도 검색 가능)
        if search_title in book_name:
            # [명령문] 내장 함수인 print()로 결과 출력
            print(f"📖 검색하신 책: {book_name}")
            print(f"📍 도서 위치: {library_data[book_name]}")
            is_found = True
            break # 책을 찾았으므로 반복문 종료 [명령문]
            
    # [조건문] 반복문이 끝날 때까지 책을 찾지 못했다면 실행
    if is_found == False:
        print("❌ 죄송합니다. 해당 도서는 본 도서관에 없습니다.")

# [명령문] 작성한 함수 실행하기
find_my_book()
