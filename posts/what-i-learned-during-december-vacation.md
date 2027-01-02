---
title: 12월 휴가 중 알게 된 사실
date: 2027-01-01T14:00+09:00
description: 12월 휴가 중 쏟아진 대표 보안 침해 사고와, 회사 프로젝트를 다시 열어 보며 체감한 AI 코딩의 이면을 돌아본다.
tags:
  - 회고
  - 보안
  - 침해사고
  - AI
---

# {{ $frontmatter.title }}

12월 5일 결혼식을 마치고 신혼여행을 다녀왔다. 그리고 밀린 연차를 소진하기 위해 12월 내내 휴가였다. 그사이 LG CNS와 같은 대기업부터 다양한 클라우드 서비스까지 침해를 받았다. 오랫동안 쉬었으니 복귀 전 업무 감각과 AI 활용에 익숙해지려고 회사 프로젝트를 열어 봤으나, AI 에이전트에 의존하면서 프로젝트 내용이나 코드에 대한 감각이 낮아진 것 같다.

![2026년 11월 말~12월 대표 보안 침해 타임라인](/images/posts/what-i-learned-during-december-vacation/001.svg)

## 12월에도 지속되는 보안 침해

클라우드와 위탁 인프라에서 연쇄 피해가 잇따랐다. [NHN클라우드 광주 데이터센터](https://www.yna.co.kr/view/AKR20261207016800017) 침입은 [NHN페이코](https://www.yna.co.kr/view/AKR20261208112051017)와 [연계 고객사](https://www.boannews.com/news/articleView.html?idxno=147991)로 번졌고, [네이버클라우드 공공 NKS](https://www.youtube.com/watch?v=GrRnql5_qrU)와 [구글 모델 테스트 환경](https://news.hada.io/topic?id=39947), [이수시스템](https://www.sedaily.com/article/20125307)·[한국결제네트웍스](https://n.news.naver.com/mnews/article/422/0000939595) 같은 위탁·결제 업체도 뚫렸다. 서비스 영역에서는 [롯데온](https://www.joongang.co.kr/article/25486471)과 [웅진씽크빅](https://www.joongang.co.kr/article/25489135)이 대규모 유출을 겪은 반면 멤버십을 분리해 둔 [CU 고객센터](https://www.yna.co.kr/view/AKR20261211127100030)는 피해가 497건에 그쳤다.

[LG에너지솔루션](https://www.yna.co.kr/view/AKR20261207056351003)은 LG CNS가 2024년 [RED·BLUE 팀(PURPLE LAB)을 세웠음에도](https://www.lgcns.com/kr/moa/insight/detail.44) 국내외 15개 공장을 [87시간 동안 셧다운](https://www.yna.co.kr/view/AKR20261209061551003)했고 직후 [LG CNS 계열사 VDI 해킹 정황](https://www.boannews.com/news/articleView.html?idxno=147815)도 나왔다. [셧다운 직전 두 차례 선행 공격이 있었다는 보도](https://www.youtube.com/watch?v=4q_EoVFlWKg)는 [별도 글](/posts/ai-attack-detection-and-realtime-blocking-limits)에서 정리한 사전 탐색 패턴과 같다. 공공·금융권에서도 [관세청 세관신고](https://www.youtube.com/watch?v=s6bohT72qhU)의 AI 활용 해킹 정황과 [식약처](https://www.yna.co.kr/view/AKR20261212028400017)·[현대카드](https://privacynews.kr/20261225-%ED%98%84%EB%8C%80%EC%B9%B4%EB%93%9C-84%EB%A7%8C-%EA%B1%B4-%EC%9C%A0%EC%B6%9C-%EC%9B%90%EC%9D%B8%EC%9D%80-10%EB%85%84-%EC%A0%84-%EC%99%B8%EC%A3%BC-api-%EA%B0%9C%EB%B0%9C-%EC%98%A4%EB%A5%98f12%EB%A1%9C-%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4-%EC%9D%91%EB%8B%B5-%EB%85%B8)의 장기 방치 API 결함이 잇따랐고, 해외에서는 [호주 정부가 연말연시 주요 온라인 서비스를 일시 중단](https://n.news.naver.com/mnews/article/001/0016520476)했다. 11월 24일 중단된 뒤 아직도 재개되지 않은 한국전력공사 [파워플래너](https://pp.kepco.co.kr/html/target.html)처럼 말이다.

## 휴가 중 회사 프로젝트를 열어보니

공격 쪽에서는 이미 AI가 쓰이고 있는데, 정작 시스템을 지켜야 할 개발 현장에서는 반대 문제가 나타나고 있다. 새해 첫날 GeekNews에서 [AI에 코딩을 맡긴 개발자들의 실력이 녹슬고 있다](https://news.hada.io/topic?id=40025)는 글을 읽으며 휴가 중에 겪었던 일이 겹쳐 보였다.

쉬는 기간이었지만 AI와 도구의 발전을 따라가려면 휴가 중에도 무언가를 해 볼 수밖에 없었다. 신규 프로젝트 아이디어는 떠오르지 않았고 기존 프로젝트에 대한 기억도 잘 나지 않았다. 결국 회사에서 유지보수가 일시적으로 중단된 상태로 보이는 프로젝트의 코드를 분석해 결함을 찾고 동료 리뷰 없이 바로 반영했다. 동료들도 연말이라 휴가 중이어서 따로 묻지 않았고, 예전에 이 프로젝트에 참여했던 주요 인력들에게 물었을 때도 스펙을 잘 모른다는 답만 돌아왔던 터라 GitHub와 Google Chat 히스토리만으로 생성형 AI가 맥락을 추정해 분석해 준 내용을 참고했다.

에이전트가 코드에서 어떤 사실을 지적해 줘도 그게 실제로 어떤 문제를 보이는지, 사용자에게 어떤 결과를 제시해야 하는지 스스로 결정하기가 어려웠다. 에이전트가 문제를 지적하고 수정한 뒤 검증 결과까지 내놓아도 그 결과를 제대로 살펴보지 못했다. 아니, 이해하지 못한 채 넘긴 경우가 대부분이었다. PR을 올린 뒤 내가 문제를 지적하면 에이전트는 그게 사실이 아니라며 코드를 되돌리려는 행동을 자주 보였다. 12월에 모델이 발전했음에도 생성형 에이전트 특유의 한계에서 벗어나지 못하는 점은 같았다.

## AI 도구의 정보 수집과 과도한 제한

앤트로픽은 Claude Desktop에서 [사용자 고지 없이 하드웨어 일련번호와 보안 설정, VPN 여부 같은 기기 정보를 수집하던 검사 코드가 발견](https://news.hada.io/topic?id=39920)돼 논란 끝에 코드를 제거했고, 이어 [채팅·프로젝트 제목과 일부 모바일 위치 정보가 부정 사용 방지 업체(Sift)로 장기간 전송된 사실](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider)까지 알려졌다. [정상적인 코드 보안 점검이나 일반 업무 요청까지 안전장치에 걸려 거부·차단되는 사례](https://news.hada.io/topic?id=39961)도 늘고 있다. 실제로 과도한 제한 탓에 회사 테스트 환경임에도 에이전트가 스스로 로그인하지 못했고, 데이터를 변경하는 테스트마저 거부했다.

구현을 에이전트에 맡길 수는 있어도 서비스 맥락과 판단까지 넘길 수는 없다. 우리가 운영하는 환경에 공유 인프라나 외주 연동, 분리되지 않은 내부 API가 열려 있지는 않은지 점검하는 일도 결국 코드를 이해하고 판단할 수 있어야 제대로 할 수 있다. Gemini 구독은 2027년 1월 9일에 종료되지만 개인적으로는 Codex를, 회사 제품 개발은 Claude를 계속 사용할 예정이다. 도구를 계속 쓰더라도 코드를 직접 읽고 판단하는 감각부터 다시 끌어올려 봐야겠다. 아무래도 2027년에도 프로젝트와 서비스의 보안부터 조치해야 하는 한 해가 되지 않을까 싶다.
