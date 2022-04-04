
# Base Classes

`.server`  
*  `:class .Server(secret_key:bytes,hash_key:bytes|None=None,host:str|None="127.0.0.1",port:int|None=2839):`  
>     `.web` An instance of Flask(), being the base of the API  
>     `.authorize(request:flask.Request)` Checks, if the Request's Secret Key matches, when being decrypted using the hash_key   
>     `.start()` Alternative to `.web.run(self.host,self.port)`  

`.client`  
*  `:class .Method:`  
>     `.GET` String Literal for GET Requests  
>     `.POST` String Literal for POST Requests  
>     `.PUT` String Literal for PUT Requests  
>     `.PATCH` String Literal for PATCH Requests  

*  `:class .Client(secret_key:bytes,hash_key:bytes|None=None,host:str|None="127.0.0.1",port:int|None=2839):`  
>    `.request(endpoint:str, method:str["GET","POST","PUT","PATCH"], **context)` Perform a Request to the specified endpoint, sending the context in the 
              JSON Body 

`.crypto`  
*  `:function encrypt(token, key:bytes)` Encrypt a Bytelike-Token using a Key  
*  `:function decrypt(token, key:bytes)` Decrypt a Bytelike-Token using a Key  
*  `:function make_key()` Create a new Key  
*  `:function load_key(fp:str)` Load a Key from a File  