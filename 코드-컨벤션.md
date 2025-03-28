# 코드 스타일(Code Style)

- **Python**: PEP 8 준수
    - https://peps.python.org/pep-0008/
- **JavaScript**: Airbnb Style Guide 준수
    - https://github.com/tipjs/javascript-style-guide
- **HTML/CSS**: BEM(Block Element Modifier) 네이밍 컨벤션 사용
    - https://getbem.com/
- **Django**: Django 스타일 가이드 준수
    - https://docs.djangoproject.com/en/5.1/internals/contributing/writing-code/coding-style/
    

# Python

- 변수 및 함수명: `snake_case` 사용
- 클래스명: `PascalCase` 사용
- 상수: `UPPER_CASE` 사용
- 타입 힌트 사용 권장
- docstring을 활용한 함수 설명 추가
- 예시
    
    ```python
    class GameRecommender:
        def __init__(self, genre: str):
            self.genre = genre
        
        def recommend_games(self) -> list:
            """해당 장르의 게임을 추천"""
            return ["게임1", "게임2", "게임3"]
    ```
    

# Django

- Model: `PascalCase` 사용
- View 함수: `snake_case` 사용
- Template: `{% %}`, `{{ }}` 컨벤션 준수
- URL 패턴: `path('<resource>/')` 형식 사용
- 예시
    
    ```python
    from django.db import models
    
    class Game(models.Model):
        title = models.CharField(max_length=100)
        genre = models.CharField(max_length=50)
    ```
    

# **JavaScript**

- 변수 및 함수명: `camelCase` 사용
- 클래스명: `PascalCase` 사용
- 상수: `UPPER_CASE` 사용
- 세미콜론(;) 사용 필수
- 화살표 함수 활용 권장
- 예시
    
    ```jsx
    class GameRecommender {
        constructor(genre) {
            this.genre = genre;
        }
    
        recommendGames() {
            return ["게임1", "게임2", "게임3"];
        }
    }
    ```
    

# **HTML & CSS**

## **HTML**

- 태그와 속성명은 소문자 사용
- 들여쓰기 2칸 또는 4칸 유지 (팀 규칙에 맞춤)
- 시맨틱 태그 (`<header>`, `<article>`, `<footer>` 등) 사용 권장
- 예시
    
    ```html
    <section class="game-recommendation">
        <h1>추천 게임 목록</h1>
        <p>당신이 좋아할 게임을 찾아보세요!</p>
    </section>
    ```
    

## **CSS**

- BEM(Block Element Modifier) 네이밍 컨벤션 준수
- 클래스명은 `kebab-case` 사용 (`.`으로 연결)
- CSS 변수 활용 권장 (`-primary-color` 등)
- 예시

    ```css
    .game-recommendation {
        background-color: #f8f9fa;
        padding: 20px;
    }

    .game-recommendation__title {
        font-size: 24px;
        color: #333;
    }
    ```
