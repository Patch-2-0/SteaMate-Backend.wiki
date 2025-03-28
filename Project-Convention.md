# API 명세 및 문서화

- FastAPI 또는 Django REST Framework를 사용할 경우 자동 문서화 활용
- Postman 또는 Swagger를 사용하여 API 명세 관리
- API 엔드포인트 네이밍 규칙:
    - **GET /resources/**: 리스트 조회
    - **POST /resources/**: 생성
    - **GET /resources/{id}/**: 특정 리소스 조회
    - **PUT/PATCH /resources/{id}/**: 수정
    - **DELETE /resources/{id}/**: 삭제

# 배포 및 운영

- **로컬 개발 환경**: Docker 활용 (개발 환경 일관성 유지)
- **서버 운영 환경**:
    - AWS 또는 로컬 서버 활용
    - Nginx + Gunicorn 조합 사용
- **배포 프로세스**:
    1. main 브랜치에 merge 후 CI/CD 실행
    2. Docker 컨테이너 빌드 및 실행
    3. 서비스 배포

# 환경 변수 및 보안 관리

- `.env` 파일을 사용하여 환경 변수 관리 (gitignore에 추가)
- DB, API 키 등 민감한 정보는 절대 코드에 포함하지 않음

# 협업 도구

- **버전 관리**: GitHub
- **문서 관리**: Notion
- **이슈 트래킹**: GitHub Issues
- **커뮤니케이션**: Slack, Zep, Kakao Talk