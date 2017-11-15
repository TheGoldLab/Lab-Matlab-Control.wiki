# dotsClientEnsemble

dotsClientEnsemble (client) is used for communicating tasks between multiple machines and is paired with dotsEnsembleServer (server). Both of these objects mimic the topsEnsemble (LINK TO DOCS). To instantiate one of these objects, you need IP addresses and ports of both the machine this object runs on and the machine server runs on. The example below shows how this is done using the `localhost` IP address and some arbitrary ports. It is important to note that the server object must be running **BEFORE** you instantiate the client. 

```
myClientEnsemble = dotsClientEnsemble('any_name','127.0.0.1',30000,'127.0.0.1',30001);
```

To make sure that you are connected to a server, type the following in your console

```
myClientEnsemble.isconnected
```
which should give you an output like this
```
ans =
     1
```
If you the output is `0`, then that means the client failed to successfully connect to the server. Make sure that both objects were instantiated with identical IPs and Ports (the ordering of the arguments is the same for both objects). If that still does not fix the issue, try restarting Matlab on both machines.