# AWS Console roadmap

1. Set an AWS Budget alert before creating resources.
2. Create an S3 general purpose **media** bucket in your chosen region. Keep Block all public access ON, ACLs disabled, SSE-S3 encryption. Upload only authorized MP4s to videos/ and original posters to posters/.
3. Create a DynamoDB table with partition key movieId (String) and on-demand capacity. Add data from data/movies.json via console or seed script.
4. Create two Node.js Lambda functions using backend handlers with AWS SDK dependencies, setting MOVIES_TABLE and MEDIA_BUCKET, and grant only needed DynamoDB read and S3 GetObject permissions.
5. Create API Gateway HTTP API routes GET /movies and GET /movies/{id}/play pointing to the corresponding Lambda functions. Configure CORS for your frontend origin (wildcard in demo only).
6. Deploy frontend files to a second private S3 bucket and attach a CloudFront distribution with Origin Access Control and a bucket policy permitting the distribution to read objects. Ensure index.html is the default root object.
7. Set frontend/config.js apiBaseUrl to the API invoke URL and upload again. Verify movie listing and video playback.
8. For authentication, integrate Cognito JWT authorizers and authorized playback before using any private or paid media. Review CloudWatch logs and clean up paid resources after the exercise.