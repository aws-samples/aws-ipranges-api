## Amazon CloudFront (aws-ipranges-cloudfront)


## Deployment via CloudFormation console
Download [`aws-ipranges-cloudfront.yaml`](aws-ipranges-cloudfront.yaml) file and login to AWS [CloudFormation console](https://console.aws.amazon.com/cloudformation/home#/stacks/create/template). Choose **Create Stack**, **Upload a template file**, **Choose File**, select `aws-ipranges-cloudfront.yaml` and choose **Next**.

### CloudFormation Parameters
Specify a **Stack name** and adjust parameters values as desired. Parameters options include

CloudFront API
- `awsServices`: names of AWS service to return by root URL separated by commas. Default is `CLOUDFRONT_ORIGIN_FACING`

Lambda
- `pythonRuntime`: Python [runtime version](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html). Default is `python3.15`
- `cpuArchitecture`: [instruction set architecture](https://docs.aws.amazon.com/lambda/latest/dg/foundation-arch.html), either `x86_64` or `arm64`. Default is `arm64`

CloudFront
- `enableIPv6`: enable or disable IPv6. Default is `yes`
- `viewerProtocolPolicy`: configure viewer access policy for HTTP and HTTPS requests. Default is `redirect-to-https`
- `cachePolicy`: [managed cache policy](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html). Default is `CachingDisabled`
- `responseHeaderPolicy`: [managed response headers policy](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-response-headers-policies.html). Default is `SecurityHeadersPolicy`

Custom Certificate (Optional)
- `certificateArn`: [ARN](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference-arns.html) of [ACM certificate](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html) in us-east-1 Region to associate with CloudFront distribution. You can [request](https://docs.aws.amazon.com/acm/latest/userguide/acm-public-certificates.html) a public certificate from [AWS Certificate Manager](https://aws.amazon.com/certificate-manager/) at [no additional charge](https://aws.amazon.com/certificate-manager/pricing/)
- `minimumProtocolVersion`: viewer connection [security policy](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/secure-connections-supported-viewer-protocols-ciphers.html). Default is `TLSv1.3_2025`. Requires certificate association
- `aliases`: [alternate domain name](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/CNAMEs.html) (also known as a CNAME). Requires certificate association

Continue **Next** with [Configure stack options](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-add-tags.html), [Review](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-using-console-create-stack-review.html) settings, and click **Create Stack** to launch your stack. 

After stack has been successfully created, its status changes to **CREATE_COMPLETE**. 

### CloudFormation Outputs
The following are available in `Outputs` section 
- `cloudFrontURL`: CloudFront distribution domain name
- `cloudFrontConsole`: CloudFront console URL
- `lambdaFunctionLog`: CLoudWatch log URL for Lambda function

## CloudFront Customisation
Refer to [Amazon CloudFront documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) for customisation options. Some examples include
- [Use custom URLs by adding alternate domain names (CNAMEs)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/CNAMEs.html)
- [Routing traffic to an Amazon CloudFront distribution by using your domain name](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-cloudfront-distribution.html)
- [Use AWS WAF protections](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-awswaf.html)
- [Restricting the geographic distribution of your content](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/georestrictions.html)
- [CloudFront and edge function logging](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/logging.html)


## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.

## License

This library is licensed under the MIT-0 License. See the LICENSE file.

