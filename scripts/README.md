# Local workflow

Frontend demo: from frontend/, run python -m http.server 5500 and open http://localhost:5500. To seed DynamoDB, install backend dependencies (npm install), set AWS CLI credentials securely via an AWS profile, set MOVIES_TABLE to deployed table name, then npm run seed. Do not commit .env files.