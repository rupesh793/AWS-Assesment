aws cloudformation create-stack \
  --stack-name MyInfraStack \
  --template-body file://main.yaml \
  --capabilities CAPABILITY_IAM
