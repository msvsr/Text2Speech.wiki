# Text2Speech API
## AWS Resources used in this project:
* Lambda
* SQS
* API Gateway
* S3
* Amazon Polly
* SES
* IAM Roles and Policies

## Architecture Diagram:
![arch image](https://github.com/msvsr/Text2Speech/blob/master/github_images/text2speech.jpg)

## Steps involved in converting text to speech.
1. Verify email.
2. Convert your text.

These steps will be explained in more detail below:
I am using postman to do API calls.

### 1. Verify email.
**API Endpoint:** https://fzdjaw6620.execute-api.us-east-1.amazonaws.com/test/verifyemail

Http method: POST

**Request in body:**
`{
    "email": "msvsrmedapati@gmail.com"
}`

You will get a mail with link to verify your email. Click on it and your mail get verified.

Screenshot of Postmaster request and response:
![verify email request and response postmaster](https://github.com/msvsr/Text2Speech/blob/master/github_images/verifyemailrequestandresponse.jpg)

Verification email looks like this:
![verification email](https://github.com/msvsr/Text2Speech/blob/master/github_images/verification_email.jpeg)


### 2. Convert your text.

**API Endpoint:** https://fzdjaw6620.execute-api.us-east-1.amazonaws.com/test/texttospeech

Http method: POST

**Request in body:**
`{
    "email": "msvsrmedapati@gmail.com",
    "text":" Some sample text"
}`

You will get a link to your email. You can access your audio by clicking on that link and even you can download that as mp3.
_**It will get expired after 24 hours**_.

Screenshot of request and response:
![text to speech request and response](https://github.com/msvsr/Text2Speech/blob/master/github_images/text2speechrequestandresponse.jpg)

Audio email looks like this:
![audio link email](https://github.com/msvsr/Text2Speech/blob/master/github_images/audio_link.jpeg)

Audio image:
![audio image](https://github.com/msvsr/Text2Speech/blob/master/github_images/audio.jpeg)

Audio with download option image:
![audio with download image](https://github.com/msvsr/Text2Speech/blob/master/github_images/audio_with_downloadoption.jpeg)
