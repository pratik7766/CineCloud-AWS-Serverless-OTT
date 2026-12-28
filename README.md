# CineCloud — AWS Serverless OTT Platform

Educational Netflix-style streaming project built with **Amazon S3, DynamoDB, Lambda, API Gateway**, and (planned) CloudFront + Cognito.

**Status:** Starter code and demo only; not yet deployed on AWS. Uses fictional movie titles and licensed/self-created demo assets only.

## Folder structure

- `frontend/` — browser UI (HTML, CSS, JavaScript)
- `backend/src/handlers/` — AWS Lambda APIs for listing and playing movies
- `backend/src/lib/` — shared AWS SDK clients
- `backend/scripts/` — DynamoDB data seeding
- `data/` — sample movie metadata with S3 object keys
- `docs/` — AWS Console deployment roadmap and architecture
- `template.yaml` — optional AWS SAM infrastructure

## Deployment plan

1. Private media S3 bucket: upload your own demo MP4s and posters.
2. DynamoDB `CineCloudMovies` table (partition key `movieId`, String).
3. Lambda + API Gateway for `GET /movies` and `GET /movies/{id}/play`.
4. S3 + CloudFront website delivery with origin access control.
5. Cognito login and restricted signed playback (not in the initial demo).

**Security:** Keep all S3 buckets private, never commit AWS credentials, and set billing alerts before deploying.
