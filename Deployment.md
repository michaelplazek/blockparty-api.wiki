# Deployment
This explains how to deploy the Blockparty API. It will be served on an AWS Elastic Beanstalk EC2 instance with a Node.JS environment. The database is a MongoDB instance running in Atlas MongoDB.

Environment URL
```
blockparty-prod.us-east-1.elasticbeanstalk.com
```
API URL 
```
https://infinity.blockparty-prod.com
```

## Prepare and deploy 
1. Zip the entire contents of `/cash-for-crypto-api` and name the file the version name, ie. `1.0.1`
2. Move that file into `/cash-for-crypto-api-bundles`
3. Upload that zip file to the blockparty-env Elastic Beanstalk instance

## Configuration
Set the following environment variables in that instance:
- `WEB_PUSH_CONTACT`
- `PRIVATE_PUSH_KEY` 
- `PUBLIC_PUSH_KEY`
- `DB_URL`
- `GOOGLE_MAPS_KEY`
- `SESSION_SECRET`
Go to `AWS Console` > `Select environment` > `Configuration` > `Software Settings` > `Add environment variables`