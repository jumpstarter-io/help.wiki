Testing the portal authentication mechanism for languages that aren't supported on the Jumpstarter platform can be a bit of a hassle and this small guide aims to make the process a bit more clear.

## Auth token specification

The auth token is comprised of the following parts:

_Note that the numbers are indeed in bits, not bytes._

    x* = randomly generated session id for instance (256b)
    y = randomly generated salt for cookie (256b)
    e = big endian encoded unix epoch expire time in seconds (64b)

The last steps in the auth token creation is concatenating the values e, y and x and then using sha256 to produce the token _z_.

    z = sha256(e || y || x) (576b)

_*The session id, x, is a shared secret that is readable in [/app/env.json]_


##Steps for testing

* SSH into the assembly

* Copy the value in /app/env.json at path: _ident.container.session_key_

This will give you the session key for the assembly container (_x_ in the token specification)

While at the assembly page open up the developer console in your browser and issue the following command:

```javascript
    jsapi("/assembly/create-auth-token").call({asm_id: "<asm_id>"}, function(rsp) { console.log(rsp.result); });
```
Replace &lt;asm_id&gt; with the assembly id. (can be found in the url bar)

The result of this call will look something like this:

    0000000054806bc7f60b3fe8bcbc1052a34cda8027987b61439699b9b133f359944948e0618247597ef271423e3bda45694591843ee1af6ee144019e57687e69e42e775b7f16ed2a

which is the auth token _z_.

_Note that this token only will be valid for 20 seconds, so keep in mind that when testing the expiry time check might have to be disabled._

At this point you will have _x_ (from /app/env.json) and _z_ and should be able to at use them to test your auth mechanism.

##Reference implementation in PHP

Instead of writing this code yourself, you can check out the `js-php-env` repo over at [github](https://github.com/jumpstarter-io/js-php-env).

```php
function js_auth_verify($x, $z) {
    // Sanity check input.
    if (!is_string($z) || !is_string($x))
        return false;
    if (strlen($z) != 144 || strlen($x) != 64)
        return false;
    if (!ctype_xdigit($z) || !ctype_xdigit($x))
        return false;
    // Decode all cookie parameters.
    $z_raw = hex2bin($z);
    $e_raw = substr($z_raw, 0, 8);
    $e = implode(unpack("N", substr($e_raw, 4, 4))); // expire time
    $y = substr($z_raw, 8, 32); // random salt
    $h = substr($z_raw, 40); // sha256 hash signature
    // Cookie must not have expired.
    if ($e < time())
        return false;
    // Calculate the signature we expect.
    $h_challenge = hash("sha256", ($e_raw . $y . hex2bin($x)), true);
    // Sanity check before comparing.
    if (!is_string($h) || strlen($h) != 32)
        return false;
    if (!is_string($h_challenge) || strlen($h_challenge) != 32)
        return false;
    // Final authorization.
    return ($h === $h_challenge);
}

function js_get_env() {
    static $env = null;
    if ($env === null) {
        $env = json_decode(file_get_contents("/app/env.json"), true);
        if (!is_array($env))
            throw new Exception("failed to read js env");
    }
    return $env;
}

function js_auth_get_x() {
    $json = js_get_env();
    return $json["ident"]["container"]["session_key"];
}

function do_portal_auth() {
    // make sure that we received a token
    if (!isset($_POST["jumpstarter-auth-token"]))
        return;
    // fetch the token
    $z = $_POST["jumpstarter-auth-token"];
    // fetch the session key
    $x = js_auth_get_x();
    if (!js_auth_verify($x, $z))
        die("Could not authenticate");
    // if we got here we have authenticated the user
    // TODO: setup session
}
```
