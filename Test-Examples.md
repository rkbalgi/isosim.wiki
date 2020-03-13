Some demo data for the spec _TestSpec_ has now been included under the testdata folder (the same folder is set as dataDir when running with docker)

## Start server
I have also bundled a couple of test servers for the TestSpec, so let's start one of them. Hit the URL - http://192.168.99.100:8080/iso/v0/server (Change the IP to localhost if you're running locally or off docker)

Select the spec as TestSpec, then hit "Fetch All" and select _IsoTestSpec_Server_02_ from the drop down. Now hit "Load Definition" 

![](https://github.com/rkbalgi/isosim/blob/master/docs/images/WikiExample_StartServer.png)



Now hit "Start"

![](https://github.com/rkbalgi/isosim/blob/master/docs/images/WikiExample_StartServer2.png)

## Send Messages to Server
Now, head to http://192.168.99.100:8080/iso/home from where we will send a couple of messages to the server that we just started.
Select the TestSpec from the "Specs" dropdown and hit "Load Message" 

![](https://github.com/rkbalgi/isosim/blob/master/docs/images/WikiExample_LoadMessage1.png)

and then select SubFieldsTest_1 from the available messages.

![](https://github.com/rkbalgi/isosim/blob/master/docs/images/WikiExample_LoadMessage2.png)

Now hit "Send Message" and you should now see a response from server like this -

![](https://github.com/rkbalgi/isosim/blob/master/docs/images/WikiExample_ServerResponse.png)

Try changing the value of field "Fixed2_ASCII" to a different number like 123,124,130 etc and see a different value in bit 56 of the response.


