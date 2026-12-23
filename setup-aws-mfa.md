
# 1. Clear any old temporary session credentials
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN

# 2. Get MFA session token (replace 123456 with your current 6-digit MFA code)
CREDS=$(aws sts get-session-token \
  --serial-number arn:aws:iam::541253215789:mfa/tungdt103 \
  --token-code 035436 \
  --duration-seconds 3600)

# 3. Export the temporary credentials in this shell
export AWS_ACCESS_KEY_ID=$(echo "$CREDS" | jq -r '.Credentials.AccessKeyId')
export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS" | jq -r '.Credentials.SecretAccessKey')
export AWS_SESSION_TOKEN=$(echo "$CREDS" | jq -r '.Credentials.SessionToken')
export AWS_DEFAULT_REGION=us-east-1

# 4. Verify
aws sts get-caller-identity
