## How does NaClPy work?

NaClPy is a combination of [Flask](https://flask.palletsproject.org) (For the `.Server`) and [Requests](https://2.python-requests.org/en/latest/) for the Client.  
They interact using Secret Keys. Each time, a *Request* (Get, Post, Patch, Put) is performed, an encrypted form of a Secret Key,  
that should be shared between the clients and the server, is exchanged. If it matches on both sides, the Request will complete, otherwise  
it will return `None` or `False`.

<img alt="How it works" src="https://share.sketchpad.app/22/f1a-4835-34ab7d.png" width="512px" height="auto">

On the next page, you'll see your first bits of code, so get Ready