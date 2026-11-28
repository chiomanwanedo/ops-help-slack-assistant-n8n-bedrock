# #ops-help Slack Assistant (n8n + Amazon Bedrock)

An engineer pastes an AWS error into the #ops-help Slack channel and mentions @ops-help-bot. Within seconds, the bot replies in the thread with what the error means, the likely cause, and what to check next. The answer stays in the channel, so the whole team learns from it.

Built as part of Cloudboosta's *AI-Native Cloud* programme (Week 3).

## How it works

1. **Slack app (ops-help-bot):** four bot scopes (read mentions, post messages, read channel names, read user names) and one event subscription, app_mention, so it only hears messages that mention it
2. **Slack Events API:** sends each mention to the n8n workflow's production URL. Every request is signed, and n8n checks the signature before trusting it
3. **n8n workflow (ops-help-assistant), six nodes:**
   - **Slack Trigger:** receives the mention
   - **Code:** strips the @mention and extra spaces from the question, and keeps the channel and thread so the reply lands in the right place
   - **Basic LLM Chain:** sends the question to the model with a system prompt that fixes a short, three-part answer
   - **Amazon Nova Lite:** the model attached to the chain
   - **Code:** converts the model's Markdown into Slack formatting and keeps the reply under Slack's message length limit
   - **Send a message:** posts the answer as a reply in the thread
4. **Amazon Nova Lite on Bedrock** runs in eu-west-2 (London), so questions and answers stay in that Region
5. **IAM user n8n-ops-help-bot:** allowed only to invoke Nova Lite in London, so a leaked key could do almost nothing else

## Tested with real AWS errors

| Error | Service |
|---|---|
| AccessDenied on GetObject | Amazon S3 |
| ExpiredToken on ListBuckets | AWS STS |
| ThrottlingException on InvokeModel | Amazon Bedrock |
| Task timed out after 3.00 seconds | AWS Lambda |
| CannotPullContainerError (image not found) | Amazon ECS pulling from Amazon ECR |

Every answer followed the three-part format: what it means, likely cause, check next.

**An honest caveat:** the system prompt includes a short list of known error signatures, and four of these five errors (ExpiredToken, ThrottlingException, the Lambda timeout and CannotPullContainerError) are on it, so the model was given a hint for them. S3 AccessDenied is the only one of the five that the prompt does not mention, so it is the best evidence the model can explain an error on its own. A fairer test would use errors the prompt doesn't mention.

## Screenshots

**The six-node n8n workflow and its executions**

![n8n workflow](screenshots/n8n-workflow.png)

**Explaining an S3 AccessDenied error in the thread**

![S3 AccessDenied](screenshots/s3-access-denied.png)

**Explaining an expired STS token**

![ExpiredToken](screenshots/expired-token.png)


## Design decisions

- **Least privilege:** one IAM user, permission to invoke one model in one Region, nothing else
- **Secrets in credentials, not in the workflow:** the AWS key and Slack token live in n8n's credential store
- **Signed requests:** n8n verifies Slack's signature, so nobody else can trigger the workflow
- **Thread replies:** keep the channel readable and the answer next to the question
- **The prompt forbids asking for secrets:** the bot never asks for passwords, access keys or account IDs
- **Formatting in code, not left to the model:** a Code step converts the reply to Slack's format and caps its length

## What I'd change for production

- **Cost:** n8n Cloud is a subscription that bills even when no one asks a question. At low volume, an AWS Lambda (pay per use, nothing while idle) would be cheaper
- **No long-lived keys:** an IAM user's access key never expires on its own. Running the workflow inside AWS with an IAM role would use short-lived credentials instead
- **Fairer testing:** a test set of errors the prompt doesn't name, scored against an answer key
- **Infrastructure as code:** the workflow lives in n8n, outside Terraform; an export kept in Git would make it reproducible

## Note

The n8n workflow, Slack app and IAM user were deleted at the end of the lab, before the workflow was exported, so this repo documents the build with a description and screenshots.

## Skills

n8n · Amazon Bedrock · Amazon Nova Lite · Slack Events API · Slack apps · IAM least privilege · Prompt design
