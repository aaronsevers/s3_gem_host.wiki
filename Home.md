## Securing Your S3 Bucket / Private Gem Host

You can easily expose your S3 gem server via a CloudFront distribution. You
can secure your bucket via http basic auth, which Bundler supports, using Lambda@Edge.

1. Create a Lambda Function such as below in the US-East-1 (N. Virginia) region to handle authentication
(Lambda@Edge requires the Lambda Function to be in US-East-1 for Lambda@Edge).
* This example will check for HTTP basic auth using the username / password constants hard coded in the function. You could extend this to perform authentication with some other internal system, if desired.

```javascript 1.8
'use strict';
exports.handler = (e, _context, callback) => {
    // Set your desired username and password here
    const httpAuthUserName = 'gems';
    const httpAuthPassword = 'somethingsecure';
    
    const request = e.Records[0].cf.request;
    const headers = request.headers;
    const httpAuthHeaderValue = 'Basic ' + new Buffer(
        httpAuthUserName + ':' + httpAuthPassword
    ).toString('base64');
    const unauthorizedResponse = {
        body: 'Unauthorized',
        headers: {
            'www-authenticate': [{key: 'WWW-Authenticate', value:'Basic'}]
        },
        status: '401',
        statusDescription: 'Unauthorized'
    };

    // If an authorization header is present and matches the expected value
    // proceed with the request
    if (headers.authorization && headers.authorization[0].value == httpAuthHeaderValue) {
        callback(null, request);
    } else {
        // Otherwise, return the unauthorized response
        callback(null, unauthorizedResponse);
    }
};
```

2. Publish the Lambda Function to a version - Actions / Publish New Version. Copy the ARN - you will need it for
CloudFront configuration.

3. Edit the execution role of the aforementioned Lambda Function, you can get to it from the Permissions tab while
editing the function.

4. You will need to add the following Trust Relationship to the IAMRole

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": [
          "lambda.amazonaws.com",
          "edgelambda.amazonaws.com"
        ]
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

5. Create your CloudFront distribution
    1. The distribution origin should be your S3 bucket
    2. You can set Viewer Protocol to https only.
    3. Set minimum and maximum TTL to 0 to ensure your files are always retrieved from the S3 bucket
    4. Under Lambda Function Associations, choose `Viewer Request` and paste in the Lambda Function ARN
    (with the version number at the end i.e. `the:full:arn:1`)

6. Copy your distribution domain and create a URL for your Gemfile as follows:
* `https://yourfunctionuser:yourfunctionpassword@yourcfsubdomain.cloudfront.net/your_gem_name`
* Use it in your Gemfile like
`gem 'your_gem_name', source: 'https://yourfunctionuser:yourfunctionpassword@yourcfsubdomain.cloudfront.net/your_gem_name'`

7. To test your Lambda Function authentication is working, you can just paste in the URL above into a browser window
without the username/password. I.e. https://yourcfsubdomain.cloudfront.net/your_gem_name
* If you see an http auth popup, it is working. Note that after typing in the username/password you will still see
an error unless you reference a file in the bucket.