## Below is an example of setting up isosim to work on a linux system

Create a base directory structure to download (clone) the isosim project.
Here my, base dir is ~/home/isosim

Further create src/github.com/rkbalgi within the isosim directory and set the GOPATH env variable
to the isosim directory 

Here's how this should look like -

<pre>
rkbalgi@xenial:~/work/isosim/src$ mkdir -p github.com/rkbalgi
rkbalgi@xenial:~/work/isosim/src$ cd github.com/rkbalgi/
rkbalgi@xenial:~/work/isosim/src/github.com/rkbalgi$ git clone https://github.com/rkbalgi/isosim.git
Cloning into 'isosim'...
remote: Counting objects: 473, done.
remote: Total 473 (delta 0), reused 0 (delta 0), pack-reused 473
Receiving objects: 100% (473/473), 1.24 MiB | 403.00 KiB/s, done.
Resolving deltas: 100% (243/243), done.
Checking connectivity... done.
rkbalgi@xenial:~/work/isosim/src/github.com/rkbalgi$ export GOPATH=/home/rkbalgi/work/isosim
</pre>
Now, to download the other dependencies of this project, do a "go get" as shown below

<pre>rkbalgi@xenial:~/work/isosim/src/github.com/rkbalgi/isosim$ go get</pre>

You should now see a go directory under rkbalgi like below -
<pre>
rkbalgi@xenial:~/work/isosim/src/github.com/rkbalgi/isosim$ dir ../
go  isosim
</pre>
Now, you should be able to run the project
<pre>
rkbalgi@xenial:~/work/isosim/src/github.com/rkbalgi/isosim$ go run isosim.go -httpPort 8080 -specDefFile specs/isoSpecs.spec -htmlDir ./html --dataDir .
2018/03/16 12:45:27 [15] lmk keys loaded.
2018/03/16 12:45:27 [4] pin block formats registered.
2018/03/16 12:45:27 Debug has been enabled.
2018/03/16 12:45:27 
Spec = Iso8583-MiniSpec
Spec Message = 1100
>  Field : Message Type                             - Id: 18 - Length: 04; Encoding: ASCII
>  Field : Bitmap                                   - Id: 19 - Encoding: BINARY
-->  Field : PAN                                      - Id: 20 - Length Indicator Size : 02; Length Indicator Encoding: EBCDIC; Encoding: EBCDIC
-->  Field : Processing Code                          - Id: 21 - Length: 06; Encoding: EBCDIC
-->  Field : Amount                                   - Id: 22 - Length: 12; Encoding: ASCII
-->  Field : STAN                                     - Id: 23 - Length: 06; Encoding: ASCII
-->  Field : Approval Code                            - Id: 24 - Length: 06; Encoding: EBCDIC
-->  Field : Action Code                              - Id: 25 - Length: 03; Encoding: ASCII
</pre>


The page [http://localhost:8080/iso/home](http://localhost:8080/iso/home) should be accessible via browser

My environment is as below -
<pre>
rkbalgi@xenial:~/work/isosim/src/github.com/rkbalgi/isosim$ uname -a Linux xenial 4.13.0-36-generic #40~16.04.1-Ubuntu SMP Fri Feb 16 23:25:58 UTC 2018 x86_64 x86_64 x86_64 GNU/Linux`
rkbalgi@xenial:~/work/isosim/src/github.com/rkbalgi/isosim$ go version`
go version go1.6.2 linux/amd64`
</pre>








