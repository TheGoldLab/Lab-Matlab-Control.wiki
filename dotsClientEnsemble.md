# dotsClientEnsemble

dotsClientEnsemble is used for communicating tasks between multiple machines and is paired with dotsEnsembleServer. Both of these objects mimic the topsEnsemble (LINK TO DOCS). To instantiate one of these objects, you need IP addresses and ports of both the machine this object runs on and the machine dotsEnsembleServer runs on. The example below shows how this is done using the `localhost` IP address and some arbitrary ports. It is important to note that the dotsEnsembleServer object must be running **BEFORE** you instantiate the dotsClientEnsemble. 

```
myClientEnsemble = dotsClientEnsemble('a_useful_name','127.0.0.1',30000,'127.0.0.1',30001);
```

To make sure that you are connected to a dotsEnsembleServer, type the following in your console

```
myClientEnsemble.isconnected
```
which should give you an output like this
```
ans =
     0
```