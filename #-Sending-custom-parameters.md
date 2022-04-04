# Maybe you don't want a static Ping/Pong...

In the `server.py` File, add this, right before the return:

```py
if request.headers.get("REQUEST-PARAMS").get("some_param_key_here") == "Something...":
  return "Something"
else:
  return "Something else"
```

and in the Client file, change your `.request` to this:

```py
something = nacl.request("endpoint",some_param_key_here="Something...")
print(something.text)
```