Via **composer** is the recommended installation method for **Jweety**. You can install it by running below command in either **Command Prompt** or **Terminal**:

```bash
composer require vaibhapandeyvpz/jweety
```

On [PHP](http://php.net/) versions prior to **5.6**, you will also need to install polyfill for missing `hash_equals` function used by this library. To do so, run below command in your project directory:

```bash
composer require symfony/polyfill-php56
```