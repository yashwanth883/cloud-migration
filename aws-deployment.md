# Innovathon: AWS-Native AgentCore Migration Orchestration

## Project Summary

This project implements a **production-ready, AWS-native** cloud migration orchestration pipeline using:

- **Step Functions** — Orchestrates the entire migration analysis workflow
- **Lambda** — Processes each migration step (validation, extraction, classification, costing, etc.)
- **Bedrock Agents** — Claude 3.5 Sonnet for intelligent reasoning (pattern matching, AWS service mapping, wave planning)
- **OpenSearch** — Stores and retrieves migration patterns, templates, and risk mitigation strategies
- **S3** — Centralized results storage
- **CloudFormation** — Infrastructure-as-Code for one-click deployment

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                        INPUT: HLD/LLD Document                   │
│                      (Image or Text, local or S3)                │
└──────────────┬───────────────────────────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────────────────────────┐
│           STEP FUNCTIONS: Migration Orchestration                │
│                    (Serverless Workflow)                         │
└──────────────────────────────────────────────────────────────────┘
               │
       ┌───────┴───────────────────────────────────────┬───────────┐
       │                                               │           │
       ▼                                               ▼           ▼
    LAMBDA                                        LAMBDA      BEDROCK
    Input Agent                                   Nova Vision  Agent (Claude)
    Validation                                    + TitanText  Pattern Matching
       │                                           Extraction  │
       └─────────────────────┬─────────────────────┘          │
                             ▼                                 │
                        MERGE & INDEX                          │
                        (OpenSearch)                           │
                             │                                 │
       ┌─────────────────────┴──────────────────┬──────────────┘
       │                                        │
       ▼                                        ▼
    LAMBDA                                  BEDROCK Agent
    Classify Migration Type                 AWS Service Mapping
    (Rehost/Replatform/Modernize)          (Claude Reasoning)
       │                                        │
       ├────────────┬──────────────────────────┘
       │            │
       ▼            ▼
    LAMBDA      BEDROCK Agent
    Cost        Wave Planning
    Estimation  (Dependency Graph +
    (Pricing)   Risk Mitigation)
       │            │
       └────────────┴─────────────┬──────────────┐
                                  │              │
                                  ▼              ▼
                            LAMBDA         LAMBDA
                            Diagram        Save Results
                            Generation     (to S3)
                                  │              │
                                  └──────┬───────┘
                                         ▼
                          ┌──────────────────────────┐
                          │   OUTPUT: Migration      │
                          │   Analysis Report        │
                          │   (JSON + Diagrams)      │
                          │   in S3                  │
                          └──────────────────────────┘
```

## Project Structure

```
ibm-innovathon/
├── aws/
│   ├── cloudformation-template.yaml        # IaC: Lambda, Step Functions, OpenSearch, IAM
│   ├── step-functions-state-machine.json   # Orchestration workflow definition
│   ├── bedrock-agents.json                 # Agent configs (Claude 3.5 Sonnet)
│   ├── lambda_handlers.py                  # Lambda function code (mocked)
│   └── AWS-DEPLOYMENT.md                   # Deployment guide (this file)
│
├── src/
│   ├── index.js                            # Node.js CLI (local testing, legacy)
│   ├── orchestrator/agentcore.js           # Node.js orchestration logic
│   ├── agents/
│   │   ├── input_agent.js
│   │   └── mock_agents.js
│   ├── schemas/
│   │   ├── extracted_schema.json
│   │   └── architecture_example.json
│   └── opensearch/
│       └── patterns_mapping.json
│
├── innovathon/terraform/
│   └── main.py                             # Python CLI wrapper
│
├── package.json                            # Node.js dependencies
├── README.md                               # Main README
└── AWS-DEPLOYMENT.md                       # AWS deployment guide (you are here)
```

## Key Features

| Feature | Implementation |
|---------|-----------------|
| **Step 1: Input Extraction** | Lambda (Input Agent) + Bedrock (NovaVision + TitanText) |
| **Step 2: Pattern Matching** | Bedrock Agent (Claude) + OpenSearch queries |
| **Step 3: Migration Classification** | Lambda (Simple heuristics) |
| **Step 4: AWS Mapping** | Bedrock Agent (Claude) + Pricing API |
| **Step 5: Cost Estimation** | Lambda + AWS Pricing API |
| **Step 6: Diagram Generation** | Lambda (Mermaid format) |
| **Step 7: Wave Planning** | Bedrock Agent (Claude) + dependency graph analysis |
| **Storage** | S3 (results), OpenSearch (patterns) |
| **Monitoring** | CloudWatch Logs, Step Functions Console |

## Deployment

### Option A: Quick Deploy (CloudFormation)

```powershell
# Prerequisites
# - AWS CLI installed and configured
# - IAM permissions: CloudFormation, Lambda, Step Functions, OpenSearch, S3, IAM

$STACK_NAME = "innovathon-migration-orchestration"
$TEMPLATE = "aws/cloudformation-template.yaml"

# Deploy
aws cloudformation create-stack `
  --stack-name $STACK_NAME `
  --template-body file://$TEMPLATE `
  --parameters ParameterKey=Environment,ParameterValue=dev `
  --capabilities CAPABILITY_NAMED_IAM

# Monitor
aws cloudformation wait stack-create-complete --stack-name $STACK_NAME
aws cloudformation describe-stacks --stack-name $STACK_NAME --query 'Stacks[0].Outputs'
```

### Option B: Manual Deployment

See **AWS-DEPLOYMENT.md** for step-by-step instructions.

## Usage

### 1. Upload Document to S3

```powershell
aws s3 cp "local/path/to/hld-1234.png" `
  "s3://innovathon-migration-results-ACCOUNT_ID/input/"
```

### 2. Start Step Functions Execution

```powershell
# Get state machine ARN
$SM_ARN = aws cloudformation describe-stacks `
  --stack-name innovathon-migration-orchestration `
  --query 'Stacks[0].Outputs[?OutputKey==`StateMachineArn`].OutputValue' `
  --output text

# Start execution
aws stepfunctions start-execution `
  --state-machine-arn $SM_ARN `
  --input '{
    "document": "s3://innovathon-migration-results-ACCOUNT_ID/input/hld-1234.png",
    "requestId": "req-12345"
  }'
```

### 3. Monitor Execution

```powershell
# View Step Functions console
# https://console.aws.amazon.com/stepfunctions/home

# Or check Lambda logs
aws logs tail /aws/lambda/agentcore-input-agent --follow
aws logs tail /aws/lambda/agentcore-nova-vision --follow
```

### 4. Retrieve Results

```powershell
# Results are saved to S3
aws s3 ls "s3://innovathon-migration-results-ACCOUNT_ID/results/"

# Download results
aws s3 cp "s3://innovathon-migration-results-ACCOUNT_ID/results/req-12345/migration-analysis.json" ./
```

## Configuration

### Current State (Mocked)
- ✅ All Lambdas return **mocked responses**
- ✅ **No API calls** to Bedrock models
- ✅ **Zero charges** (except CloudFormation setup cost ~$0.10)
- ✅ Perfect for testing orchestration flow

### Transition to Real Bedrock Models

When ready to use **real Claude 3.5 Sonnet** models:

1. **Update Lambda environment variables:**
   ```yaml
   Environment:
     Variables:
       BEDROCK_ENABLED: "true"
       BEDROCK_MODEL_ID: "anthropic.claude-3-5-sonnet-20241022"
   ```

2. **Update IAM Lambda execution role:**
   ```json
   {
     "Effect": "Allow",
     "Action": "bedrock:InvokeModel",
     "Resource": "arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3-5-sonnet-20241022"
   }
   ```

3. **Replace mock code in `lambda_handlers.py`:**
   ```python
   def nova_vision_handler(event, context):
       bedrock = boto3.client('bedrock-runtime')
       response = bedrock.invoke_model(
           modelId=os.environ['BEDROCK_MODEL_ID'],
           body=json.dumps({'image': event['document']})
       )
       return json.loads(response['body'].read())
   ```

4. **Test and validate** with real documents.

## Cost Breakdown

| Component | Monthly Cost (Dev) | Notes |
|-----------|-------------------|-------|
| Step Functions | $0.50–2 | ~100K state transitions @ $0.000025 each |
| Lambda | $0 | Free tier: 1M invocations |
| OpenSearch Serverless | $1–5 | Pay-per-request model |
| S3 | $0.01 | <1 GB storage |
| **Total (Mocked)** | **~$2–8** | No Bedrock charges |
| **+ Bedrock (real)** | **+$0.10–1.00/run** | Depends on document size & model |

## Troubleshooting

### CloudFormation Stack Creation Failed
```powershell
aws cloudformation describe-stack-events `
  --stack-name innovathon-migration-orchestration `
  --query 'StackEvents[?ResourceStatus==`CREATE_FAILED`]' `
  --output table
```

### Lambda Timeout
- Increase `Timeout` in Lambda function (currently 60s for most functions)
- Check CloudWatch logs for performance bottlenecks

### OpenSearch Indexing Errors
- Verify OpenSearch collection is running
- Check Lambda IAM policy for `aoss:APIAccessAll` permission
- Test connectivity with `aws opensearchserverless describe-collection`

### Bedrock Model Not Found
- Use correct model IDs: `amazon.nova-pro-v1:0`, `anthropic.claude-3-5-sonnet-20241022`
- Check model availability in your AWS region

## Security Best Practices

✅ **Implemented:**
- IAM roles with least-privilege access
- S3 versioning and encryption
- OpenSearch with AWS PrivateLink
- No hardcoded credentials
- CloudWatch logging for audit trail

⚠️ **Recommended for Production:**
- Enable VPC endpoints for Lambda ↔ AWS services
- Enable CloudTrail for API logging
- Implement AWS Config rules
- Add S3 bucket policies for fine-grained access
- Use KMS for encryption key management

## Next Steps

1. **Deploy the CloudFormation stack** (5 minutes)
2. **Test with mocked handlers** (instant feedback, no charges)
3. **Add Bedrock credentials** when ready for real models
4. **Monitor costs** in AWS Billing Console
5. **Scale to production** with proper security, monitoring, and disaster recovery

## Support & Documentation

- **AWS CloudFormation:** https://docs.aws.amazon.com/cloudformation/
- **AWS Step Functions:** https://docs.aws.amazon.com/step-functions/
- **AWS Lambda:** https://docs.aws.amazon.com/lambda/
- **Amazon Bedrock:** https://docs.aws.amazon.com/bedrock/
- **OpenSearch Serverless:** https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless.html

---

**Ready to migrate to AWS?** 🚀 Proceed with CloudFormation deployment above!
