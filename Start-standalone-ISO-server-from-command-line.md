Starting v0.7 (release/2020.04), you can start standalone ISO servers by just using the server definition file created from the UI  -

<pre>
cd isosim\cmd\isoserver
λ .\run

REM "---- Running ISO Server .. ----"

go run isoserver.go -specs-dir ..\..\specs  --def-file ..\..\testdata\46\IsoTest_1.srvdef.json
time="2020-04-12T00:17:26+05:30" level=info msg="debug level logging is enabled."
time="2020-04-12T00:17:26+05:30" level=error msg="Invalid/Unspecified data encoding for field Bitmap\n "
time="2020-04-12T00:17:26+05:30" level=error msg="Invalid/Unspecified data encoding for field Bitmap\n "
time="2020-04-12T00:17:26+05:30" level=info msg="Starting ISO Server @ Port =  6162" 
</pre>