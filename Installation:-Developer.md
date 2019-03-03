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
