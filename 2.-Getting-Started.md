This process will walk you through getting the core detonation lab automatically configured and additional processes for setting up each item

## Prerequisites

- Setup and enable AWS logging sources: 
  - enable guardDuty 
    - https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_settingup.html
  - enable Macie
    - https://docs.aws.amazon.com/macie/latest/userguide/macie-setting-up.html
  - enable IAM 
    - on by default. just needs cloudwatch event rule to forward them.
  - enable Inspector
    - https://docs.aws.amazon.com/inspector/latest/userguide/inspector_settingup.html 
  - enable vpcflow
    - https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html