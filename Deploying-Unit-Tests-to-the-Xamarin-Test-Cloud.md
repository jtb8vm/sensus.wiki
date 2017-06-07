# Deploying Unit Tests to the Xamarin Test Cloud

The [Xamarin Test Cloud](https://developer.xamarin.com/testcloud/) allows us to upload test to a vast collection of devices in order to cover the largest feasible set of combinations of hardware and software, namely phones and operating systems.  In order to use this valuable tool with Sensus, or any similar Xamarin mobile application, one must first have access to a Xamarin Test Cloud account.  Once you have an account an the required privileges, you can use Xamarin Studio to deploy to XTC.

- Select `View`->`Test` to view the testing options for the Solution.  You can also select `View`->`Pads`->`Unit Tests` to directly view the possible Unit tests for the Solution.  

- Make sure `Sensus.Test.Cloud` is set as the Startup Project, you can do this by Right-clicking the project and selecting 'Set as Startup Project'

**NOTE**: As of now, if you would like to use NUnit unit tests with the Xamarin XTC tools, you must use the recommended version 2.6.4 within the `Sensus.Test.Cloud` project. We still use version 3 and higher in the `Sensus.iOS.Tests`, but the actual Test Cloud project must reference the previous version.  If you are having trouble deploying to XTC, ensure that your NUnit version is correct.  If you still run into errors, try updating the `Xamarin.Forms` Nuget package, cleaning the solution, and redeploying.  

- To test iOS, ensure that the Build Configuration is set to Debug | iPhone for the `Sensus.Tests.Cloud` project
- To test Android, ensure that the Build Configuration is set to Release | Android for the `Sensus.Tests.Cloud` project

- In the Unit Tests pad (see above) drill down through `Sensus` -> `Tests` -> `Cloud` -> `Tests` -> `TestApp` using the dropdown menu. Right Click `Test App` -> `Run in Test Cloud`

This will initiate the process of deploying the unit tests to XTC.  

- To run iOS unit tests, select `Sensus.iOS.Tests` as the targeted project.  By default, all tests (~100) are run.

If all is in order with your privileges, you will be redirected to a webpage where you can choose the target devices for the test run.  From here, you can monitor the progress and results of your test within the XTC dashboard online.
