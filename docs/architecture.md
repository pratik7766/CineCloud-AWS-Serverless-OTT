# Architecture

Browser → CloudFront → private S3 (static site). The browser calls API Gateway → Lambda → DynamoDB. Playback API returns a short-lived S3 presigned GetObject URL for a media object. Later phases: Cognito authentication, CloudFront signed URLs, per-user watchlist, custom domain, CloudWatch alarms.

**Current status:** CloudFront and Cognito are not provisioned by the starter SAM template. The demo playback endpoint is public and must not be used with confidential or paid content.