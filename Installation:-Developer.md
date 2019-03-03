These are the instructions for setting up a Voice developer environment.

### Prerequisites



* Ubuntu 16.04.5 (Xenial Xerus), or a Linux a distribution with a Ubuntu 16.04 codebase (to verify Ubuntu version: lsb_release -a)
* Amazon Web Services account for AWS Polly useo
* `git` version 2.7.4 or later

### Install source
Clone the [github repository for Voice](https://github.com/sc-voice/sc-voice). 
The HTTPS way is easiest. 
The SSH way is simpler in the long term because it requires less typing of credentials.

Example:
```bash
git clone git@github.com:sc-aminah/sc-voice.git
cd sc-voice
npm install
./scripts/init.sh
```

### Configure AWS Command-Line Interface (CLI)
The `init.sh` script you ran with the initial installation installed the 
[AWS SDK for Javascript](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/welcome.html).
To use it, you will need to 
[configure your AWS SDK](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/configuring-the-jssdk.html):

* [Setting Credentials](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-credentials.html) from your AWS account is critical. 
* In particular, you will need to read [Setting Credentials in Node.js](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-credentials-node.html)

Once you have set up your Node.js credentials for AWS, 
you should be able to do the following
to list your AWS EC2 server instances. 
Even if you have no EC2 instances, the command should not fail due to authentication.

```bash
aws ec2 describe-instances
```

### Test source
One the software is completely installed and configured, 
the unit tests should not fail.

```bash
npm test
```
