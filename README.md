# Wavlngth

A cross-platform AI-native social app. Built solo, October to November 2025.

The idea: a social network where your profile isn't something you fill in once, but something the system builds from how you actually talk. Conversations produce reflections, reflections update the profile, and the profile shapes what you see next.

## Stack

| Layer | What I used |
|---|---|
| Client | Expo / React Native, cross-platform iOS and Android |
| Auth | AWS Cognito with MFA, persistent sessions; SES for transactional mail |
| API | AWS Lambda behind API Gateway |
| Network | Private VPC subnets with NAT gateways; Secrets Manager for credentials |
| Data | SQL-backed RDS |
| Models | AWS Bedrock, Claude Sonnet 4.5 |

## What was actually hard

**Keeping the model's view of a user coherent over time.** A single conversation is easy to summarize. The problem is merging the tenth conversation into a profile built from the previous nine without the profile drifting into mush or overfitting to whatever the user said most recently.

**Serverless and long model calls don't love each other.** Bedrock calls run long enough to make Lambda timeouts and cold starts a real design constraint rather than a footnote, which pushed work out of the request path.

**Auth inside a private VPC.** Cognito, Lambda in private subnets and NAT gateways is more networking than a social app needs on day one. I built it that way because I wanted to understand it, and it cost me a weekend of debugging routing before anything worked end to end.

## Running it

```
npm install
npx expo start
```

Requires AWS credentials with access to Bedrock, Cognito and the RDS instance.
