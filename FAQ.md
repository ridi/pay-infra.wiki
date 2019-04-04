# Network Load Balancer를 왜 설정했나요?
- api docker container마다 fluentd logging driver를 이용하기 위해, 일종의 sidecar container 역할을 하는 fluentd docker container가 필요합니다. 이 때 NLB backend로 fluentd docker container들을 설정하고 각 api docker container에서 fluentd logging driver로 NLB end-point를 지정하면 fluentd에 대한 가용성을 확보하는 효과를 얻을 수 있습니다.

# api ECS service를 위한 EC2 instance와 fluentd ECS service를 위한 EC2 instance를 분리한 이유
- https://docs.aws.amazon.com/ko_kr/elasticloadbalancing/latest/network/load-balancer-troubleshooting.html
  - NLB를 사용해서 통신하는 두 ECS service가 같은 EC2 인스턴스에서 위치하면, 위 링크에서 소개하는 `대상에서 로드 밸런서로의 요청에서 연결 시간이 초과됨` 오류를 겪게 됩니다. 따라서 위 문서에서 제시하는 해결책 중 `통신해야 하는 컨테이너가 다른 컨테이너 인스턴스에 있는지 확인합니다.`를 참고해 서로 다른 EC2 instance에 위치하도록 설정했습니다.
