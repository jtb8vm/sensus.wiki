### Integrating Jenkins and Github on EC2

This will serve to document the process of connecting a running Amazon EC2 Jenkins instance to a Git repository.  The end result should be a convenient and automated CI workflow.  These notes are based on this [guide](https://developer.xamarin.com/guides/cross-platform/ci/jenkins_walkthrough/).  Some background can be found [here](https://developer.xamarin.com/guides/cross-platform/ci/intro_to_ci/).

This is our desired workflow, with the private build server being hosted in AWS EC2.

![](https://developer.xamarin.com/guides/cross-platform/ci/intro_to_ci/Images/intro05-small.png)

First, make sure that the Github Plugin is installed in the Jenkins application.  