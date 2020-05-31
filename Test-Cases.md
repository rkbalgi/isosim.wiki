# Test Cases (Experimental)

Starting v0.12.0, you can save a request and a response as a Test case (TC), using the saved response as a reference to compare future responses.

## Create Test Case
You can create a test case after running a message. You now have the option to include the response as a reference by including it as a test case while saving the message 

 ![](./tc_create_1.png)

### Modify Test Conditions
You can edit the TC by selecting different "compare operators" (which will default to Equals)

 ![](./tc_create_2.png)

## Evaluate Test Cases
Once you load a message containing a reference response, you can evaluate it against a new response as shown below

 ![](./tc_eval.png)