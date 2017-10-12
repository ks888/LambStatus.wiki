If the newer version of LambStatus is available, you can easily update the existing CloudFormation stack. Here are  the step-by-step instructions:

1. Open the CloudFormation page of the AWS console, and select the target stack.

    <img src="https://raw.githubusercontent.com/wiki/ks888/LambStatus/images/UpdateStack1.png" width="600">

2. Choose `Update Stack` action.

    <img src="https://raw.githubusercontent.com/wiki/ks888/LambStatus/images/UpdateStack2.png" width="600">

3. Select `Specify an Amazon S3 template URL` and enter the template url. Then, click the `Next` button.

    The latest template url is `https://s3-ap-northeast-1.amazonaws.com/lambstatus/cf-template/0.4.1/lamb-status.yml`

    ![CloudFormationWizard1](https://raw.githubusercontent.com/wiki/ks888/LambStatus/images/UpdateStack3.png)

4. Click the `Next` button 2 times, then click the `Update` button.
