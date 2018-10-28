## `ChatClient(**kwargs) -> ChatClient`
Initialize a new ChatClient. Valid kwargs are:

 - `default_server` (str): one of `stackexchange.com`, `meta.stackexchange.com`, or `stackoverflow.com`. If you don't specify servers on login, the default server will be used instead.
 - `log_location` (logging.Handler): a handler to be passed to `logger.addHandler` to allow you to specify where logs should be sent. This could be a stream, such as `sys.stdout`, or a file.
 - `log_level` (int): a level that will be passed to `logger.setLevel`. You should probably use one of the `logging` constants, i.e. `logging.DEBUG`, `logging.INFO`, etc.

```python
client = stackl.ChatClient(default_server='stackexchange.com', log_location=logging.StreamHandler(sys.stdout),
                           log_level=logging.INFO)
```

### `login(email: str, password: str, **kwargs) -> Union[requests.Session, None]`
Log the client instance in to Stack Exchange. Valid kwargs:

 - `cookie_file` (str): a path to a pickle file containing a cookie jar to apply to the client's session.
 - `servers` (List[str]): a list of chat servers to log in to. 

If `cookie_file` is specified, cookies will take precedence over using credentials to log in, falling back only if the cookie-based login cannot be verified.

If successful, this method will return the `requests.Session` that the client is using, to allow you to extract and save cookies. **Cookie saving will not be done automatically.**

```python
# Log in to only the default server (specified in the call to ChatClient; defaults
# to stackexchange.com if not), and only use credentials - don't try to log in
# with cached cookies.
client.login('me@example.com', 'secure-password123')
```

```python
# Log in to two of the three servers, and use cookies if they're available.
session = client.login('me@example.com', secure-password123',
                       servers=['stackexchange.com', 'stackoverflow.com'],
                       cookie_file='cookies.p')
with open('cookies.p', 'wb') as f:
    pickle.dump(session.cookies, f)
```

```python
# Log in as before, and catch errors if login fails.
try:
    client.login('me@example.com', secure-password123',
                 servers=['stackexchange.com', 'stackoverflow.com'],
                 cookie_file='cookies.p')
except stackl.errors.LoginError:
    print("Oh no!")
```