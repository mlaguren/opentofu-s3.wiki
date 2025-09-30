# Getting Started

## Setting Up Github & AWS (OIDC)

### AWS
1. Log into your AWS account
1. Navigate to IAM -> Identity Providers
1. Click on Add Provider
1. Select OpenID Connect 
1. Provide the following information:<br>
**Provider type**: OpenID Connect<br>
**Provider URL**: https://token.actions.githubusercontent.com/<br>
**Audience**: sts.amazonaws.com
1. 


