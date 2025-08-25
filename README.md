# PromptLab — Vercel 완성 패키지

이 폴더는 **그대로 Vercel에 업로드**하면 작동합니다.

## 포함 파일
- `index.html` — 프록시 엔드포인트가 **/api/openai**로 이미 설정됨
- `api/openai.js` — Vercel Node Serverless Function (OpenAI Responses API 프록시)

## 배포 방법 (3단계)
1) Vercel 프로젝트 생성 → 이 폴더를 그대로 Import/Deploy  
2) **Environment Variables**에 `OPENAI_API_KEY` 추가 (Value = 본인 OpenAI API 키)  
3) 배포 완료 후 `{배포도메인}/` 접속 → 바로 사용

> 프론트는 같은 도메인에서 `/api/openai`로 호출하므로 CORS 이슈 없이 동작합니다.  
> iframe에 넣어도 동작하며, 다른 도메인에서 불러올 경우에도 함수에서 `Access-Control-Allow-Origin: *`로 허용되어 있습니다(운영 시 오리진을 제한하세요).

## 문제 해결
- 401/403: 키 누락 또는 계정/지역 제한. 키를 재확인하고 필요 시 OpenAI 콘솔에서 상태 확인.
- 4xx schema: `model`, `input`, `response_format` 구조 확인. (본 프론트는 Responses API 규격 사용)
- 장기적으로는 CORS 오리진을 특정 도메인으로 제한하는 것을 권장합니다.
