# First Codes
### Now you've seen a bit of theory, let's get working!

First, we have to create a Fernet Key, that will be used by both sides to encrypt and decrypt the responses.

```py
from naclpy.crypto import make_key

with open("keyfile.key","wb") as keyfile:
  keyfile.write(make_key())

```

Let's now make a basic Server:

```py
from naclpy.server import Server, request
from naclpy.crypto import load_key

nacl = Server(b"Put a secret Key here",hash_key=load_key("keyfile.key"),host="127.0.0.1") # You can specify host and Port, I'll just use localhost

@nacl.web.route("/hello")
def whoami():
  if nacl.authorize(request):
    return "Hello World!"
  return "I don't know who you are..."

nacl.start()
```

And a client as well:
```py
from naclpy.client import Client, request
from naclpy.crypto import load_key

nacl = Client(b"Put a secret Key here",hash_key=load_key("keyfile.key"),host="127.0.0.1") # Make sure host and port match!

helloworld = nacl.request("hello")
print(helloworld.text)
```

If you did everything correct, the Client output should say "Hello World!"  

And Congrats, you have just made your first Server!
