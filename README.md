# 이봉민

**인프라 · 백엔드**  
삼성청년SW·AI아카데미(SSAFY)에서 팀 프로젝트의 배포와 운영을 맡으며, 여러 기능이 한 서비스로 연결되는 과정에 관심을 갖게 됐습니다. Linux 서버에서 배포를 자동화하고, 장애가 생기면 로그와 지표로 원인을 좁힌 뒤 복구 절차를 직접 확인합니다.

**[↗ 포트폴리오](https://makahiti.github.io/portfolio/)**　·　[기술 블로그](https://makahiti.github.io/blog/)　·　[이메일](mailto:bmlee3661@gmail.com)

**직접 맡은 코드 보기**

- **DDUBI** · [HDFS 원본 재처리](https://github.com/makahiti/ddubi/blob/master/archiver/src/replay.py) · [서버 운영 점검](https://github.com/makahiti/ddubi/blob/master/infra/scripts/daily-brief.py)
- **MELLY** · [Egress 서버 녹화](https://github.com/makahiti/Melly/blob/master/backend/src/main/java/com/ssafy/backend/recording/egress/RecordingEgressRunner.java) · [녹화 배포·롤백](https://github.com/makahiti/Melly/blob/master/infra/prod/scripts/egress-ops.sh)
- **PHONE BOOTH** · [괴물 AI 상태 머신](https://github.com/makahiti/phonebooth/blob/master/Assets/_Project/Scripts/Monster/MonsterBrain.cs) · [순찰 강화학습 에이전트](https://github.com/makahiti/phonebooth/blob/master/Assets/_Project/Scripts/Monster/Learning/MonsterAgent.cs) (코드 열람 권한 필요) · [공개 AI 구현 설명](https://makahiti.github.io/portfolio/projects/phone-booth/)
- **Flex Log** · [AI 추천과 실제 가입 옵션 연결](https://github.com/j-moo/Flex_Log/blob/00fc74510ab3a80185d14e71f79f5e55917dac20/Backend/finance/recommendation_utils.py#L298-L338) · [Django 추천 이력 모델](https://github.com/j-moo/Flex_Log/blob/00fc74510ab3a80185d14e71f79f5e55917dac20/Backend/finance/models.py#L106-L150)

## 대표 프로젝트

<table>
  <thead>
    <tr>
      <th scope="col">프로젝트</th>
      <th scope="col">직접 맡은 일과 검증 결과</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://makahiti.github.io/portfolio/projects/ddubi/"><img src="https://makahiti.github.io/content-media/ddubi/service-flow.png" width="88" alt=""><br><strong>DDUBI</strong></a></td>
      <td><strong>복구 훈련 6종에서 데이터 유실 0건</strong><br>대중교통 출발 시각 안내 앱에서 최신 교통 데이터 처리와 원본 재처리 경로를 분리했습니다.</td>
    </tr>
    <tr>
      <td><a href="https://makahiti.github.io/portfolio/projects/melly/"><img src="https://makahiti.github.io/content-media/melly/archive/melly-fan-dashboard-desktop.png" width="88" alt=""><br><strong>MELLY</strong></a></td>
      <td><strong>녹화 시작 실패 시에도 통화 유지 확인</strong><br>팬과 인플루언서의 1:1 팬미팅에서 입장 API와 배포를 맡고, LiveKit 통화와 Egress 녹화를 분리했습니다.</td>
    </tr>
    <tr>
      <td><a href="https://makahiti.github.io/portfolio/projects/phone-booth/"><img src="https://makahiti.github.io/content-media/phonebooth/phonebooth-startup-logo.png" width="88" alt=""><br><strong>PHONE BOOTH</strong></a></td>
      <td><strong>PPO와 무작위 기준을 비교해 규칙 기반 순찰 유지</strong><br>협동 공포 게임에서 소리와 시야에 반응하는 괴물 AI를 서버에 구현했습니다.</td>
    </tr>
    <tr>
      <td><a href="https://makahiti.github.io/portfolio/projects/flex-log/"><img src="https://makahiti.github.io/content-media/flex-log/preview.png" width="88" alt=""><br><strong>Flex Log</strong></a></td>
      <td><strong>추천 이유와 당시 가입 기간·금리를 함께 저장</strong><br>소비 기록 SNS의 Django 백엔드를 설계하고 AI 소비 분석을 실제 예·적금 후보에 연결했습니다.</td>
    </tr>
  </tbody>
</table>

## 프로젝트에서 내린 결정

### DDUBI · 처리 부하와 장애 복구를 분리했습니다

- **두 서버의 역할을 분리했습니다.** 한쪽에서는 Kafka·Spark로 교통 데이터를 처리하고, 다른 쪽에서는 Spring Boot가 Redis의 최신값을 읽어 앱에 응답하게 구성했습니다.
- **장애 구간을 다시 처리할 수 있게 했습니다.** 원본은 HDFS에 남기고 필요한 구간만 Kafka로 다시 보내도록 구성했습니다. Spark 중단, Kafka 재시작, 배포 롤백 등을 포함한 훈련에서 복구 전후의 처리 위치와 건수를 대조했습니다. [복구 훈련 6종 보기](https://makahiti.github.io/portfolio/projects/ddubi/#recovery-drill)
- **운영 중에는 저장 공간도 조정했습니다.** MySQL binlog가 54GB까지 쌓인 상태에서 보존 기간을 줄여 오래된 로그 **19.9GB**를 즉시 회수했습니다. [디스크 정리 기록](https://makahiti.github.io/portfolio/projects/ddubi/#mysql-binlog)

### MELLY · 통화와 녹화의 실패 범위를 나눴습니다

- **입장·영상 중계·녹화의 책임을 나눴습니다.** AWS Lightsail 한 대에서 Spring Boot는 입장 권한을 확인하고 토큰을 발급하며, LiveKit은 영상·음성을 중계하고 Egress는 서버에서 두 사람의 영상을 MP4로 합성하도록 구성했습니다.
- **파일이 저장되고 통화가 이어지는지 확인했습니다.** 단일 세션의 **720p·30fps MP4**를 재생하고 구간 탐색을 확인했습니다. 녹화 시작 요청을 거부하는 시나리오에서는 녹화 상태만 실패로 처리하고 통화는 유지했습니다. [구현과 검증 보기](https://makahiti.github.io/portfolio/projects/melly/)

### PHONE BOOTH · 학습 모델을 비교해 순찰 기준을 정했습니다

- **괴물 판정을 Unity 서버에 뒀습니다.** 소리·시야 감지와 조사·추격은 상태 머신으로 만들고, 다음 순찰 방 선택만 PPO 학습 대상으로 분리했습니다. 학습한 모델은 ONNX로 내보내 서버에서 실행해 봤습니다.
- **비교 결과를 배포 결정에 반영했습니다.** 학습 후반 평균 보상 **10.98**이 무작위 기대값 **약 10.9**와 비슷했고, 방 선택 이후의 추격·공격 결과도 보상에 섞였습니다. 실제 게임의 기본 순찰은 규칙 기반으로 유지했습니다. [AI 설계와 실험 보기](https://makahiti.github.io/portfolio/projects/phone-booth/)

### Flex Log · AI 추천을 실제 가입 조건에 연결했습니다

- **사진 소비 기록에서 분석·추천까지 연결했습니다.** Django에서 월별 지출을 집계해 AI 분석에 쓰고, 추천 요청에는 분석 결과와 FinLife에서 가져온 예·적금 후보를 함께 전달했습니다.
- **추천 당시 조건을 다시 조회할 수 있게 했습니다.** 응답의 상품 ID를 같은 상품의 실제 가입 옵션과 대조해 추천 이유·기간·금리를 이력에 남겼습니다. AI 응답을 쓸 수 없는 경우에는 서버 규칙으로 분석·추천을 이어갔습니다. [추천 흐름과 예외 처리 보기](https://makahiti.github.io/portfolio/projects/flex-log/)

## 사용한 기술

- **배포·운영**　Linux · Docker Compose · Nginx · GitLab CI/CD · Jenkins
- **데이터·백엔드**　Python · Kafka · Spark · HDFS · Redis · Spring Boot · Django REST Framework
- **모니터링**　Prometheus · Grafana
- **실시간 미디어·게임 AI**　LiveKit · Egress · Unity · ML-Agents · ONNX
