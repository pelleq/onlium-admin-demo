# ONLIUM | 온리움 기업행정 MVP 0.9

[기업 상담실 열기](https://pelleq.github.io/onlium-admin-demo/) · [53초 발표 시연](https://pelleq.github.io/onlium-admin-demo/#show)

가상 기업을 선택하고 사업 목적과 사업장, 인력, 일정을 바꿔 보세요. 상담 준비 목록이 달라집니다. 검토가 끝난 자료를 교체하면 해당 자료의 확인과 최종 검토 기록이 해제됩니다. 이전 버전은 변경 이력에서 확인합니다.

1. **기업 상담**에서 연구팀, 벤처 확인, 식품 제조, 조달, 사업장 이전, 통지서 대응, 외국인 고용, 비영리법인 설립 또는 지원사업을 고릅니다.
2. **내 준비 현황**에서 예시 자료를 준비합니다. 연구실 도면은 면적이 다른 경우도 시험할 수 있습니다.
3. **행정사 업무실**에서 증빙별 검토, 보완 요청, 담당자, 상담 일정, 근거 및 업무 범위를 확인합니다.
4. **준비 안내서**에서 기업이 볼 내용만 인쇄하거나 내려받습니다. 업무대장은 CSV로 저장할 수 있습니다.

## Live walkthrough

[Open the isolated demo](https://pelleq.github.io/onlium-admin-demo/#show) and press the right arrow four times. A fictional manufacturer supplies a missing floor plan. A reviewer checks its dimensions and records the review. Replacing it with a smaller plan reopens review. Use the left arrow to revisit a step. The walkthrough uses temporary data and leaves your saved cases unchanged.

The bilingual **공고 검토 / Notice review** exercise covers a public startup announcement. Check the three observations and choose **View result** to see which detail still requires a specific call. The optional prompt is an example. No model or API is called.

## Scope and verification

Run by opening index.html. The app uses only synthetic examples in local browser storage. It has no account system, server-side access control, actual filing, legal determination, document upload or message delivery. Never enter client data. The two views demonstrate a workflow on one device. Internal target dates are separate from legal deadlines.

The research department example uses [Article 4 of the relevant Korean enforcement rules](https://www.law.go.kr/lsLinkCommonInfo.do?lspttninfSeq=198235). The preparation items are illustrative and depend on the entity, sector, current rules and agency guidance. The checklist does not determine eligibility.

[Previous Admin OS and notice review source (v0.6)](https://github.com/pelleq/onlium-admin-demo/blob/443c6c1724d1cc54293b9a248b299de360563e90/index.html)
