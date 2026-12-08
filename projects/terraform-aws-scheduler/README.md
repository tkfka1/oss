# terraform-aws-scheduler

- 저장소: [tkfka1/terraform-aws-scheduler](https://github.com/tkfka1/terraform-aws-scheduler)
- 만든 날: 2026-01-12
- 언어: Python (Lambda), HCL (Terraform)
- 라이선스: MIT

EC2, RDS, Auto Scaling Group을 정해진 시간에 켜고 끄는 Terraform 모듈입니다. EventBridge가 Lambda를 주기적으로 부르고, Lambda가 리소스 태그에 적힌 시간대를 보고 시작, 중지, ASG 용량 복원을 합니다.

```text
Schedule = True
Schedule_Windows = Mon 09:00 Mon 18:00
```

- 시간대는 기본 `Asia/Seoul`이고 바꿀 수 있습니다.
- `AssumeRole`로 다른 계정의 리소스도 다룹니다.
- 이미 원하는 상태인 리소스는 건드리지 않습니다.
- Teams, Slack, Telegram 알림과 DynamoDB 지연 확인을 선택해 쓸 수 있습니다.
