# Decoding

Decoding a [JWT](https://jwt.io) token with this library is the easiest thing you could do in your life. In decoding process, **Jweety** automatically validates (if configured to and are present) `aud`, `exp`, `iat`, `iss` and `nbf` claims.

To decode just create an instance of `Jweety\EncoderInterface` as follows and decode a token string:

```php
<?php

$encoder = new Jweety\Encoder('secret');

$jwt = $encoder->decode('eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ');

// After JWT is decoded successfully, now you can retrieve claims
$name = $jwt->getClaim('name'); // Equals 'John Doe'
$sub = $jwt->getClaim('sub'); // Equals 1234567890

/*
 * @desc Passing a second argument to Jweety\JwtInterface::getClaim(...) will be used as a
 *    default value to return if claim is not present in token.
 */
$admin = $jwt->getClaim('admin', false); // Equals true
```

# Encoding

To encode, you first need to create a token (an instance of `Jweety\JwtInterface`) and then use `encode(...)` method from `Jweety\EncoderInterface` as shown below:

```php
<?php

$jwt = (new Jweety\Jwt())
    ->withClaim('sub', 1234567890)
    ->withClaim('name', 'John Doe')
    ->withClaim('admin', true)
    ->withExpirationTime(new DateInterval('P7D')) // 7 days(s)
    ->withIssuer('http://api.domain.tld')
    ->withIssuanceTime(time())
    ->withNotBeforeTime(time() + 3600) // Only after 1 hour from now
    ->withAudience('http://domain.tld');

$encoder = new Jweety\Encoder('secret');

echo $encoder->encode($jwt);
```